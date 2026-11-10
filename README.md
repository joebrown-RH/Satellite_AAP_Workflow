# Satellite Content Lifecycle Automation for AAP

This repository defines a Red Hat Satellite content lifecycle automation bundle for Ansible Automation Platform (AAP). The bundle is driven by config-as-code under [aap_config/](aap_config/), with the actual AAP objects created by [playbooks/configure_aap.yml](playbooks/configure_aap.yml).

It is designed to create and manage the Satellite content-view promotion, patching, emergency publish, and errata-processing workflows in a repeatable way from a single source of truth.

The Satellite configuration these playbooks assume is documented in
[`docs/satellite/`](docs/satellite/README.md). Read that first if you are
setting up Satellite from scratch.

---

## What this repo contains

The project is organized around a few core areas:

- [aap_config/](aap_config/) — default settings and the AAP objects to be created
- [playbooks/](playbooks/) — the job playbooks that actually perform the Satellite logic
- [docs/satellite/](docs/satellite/) — Satellite setup and lifecycle design guidance
- [execution-environment/](execution-environment/) — the custom execution environment used by the jobs
- [inventories/](inventories/) — inventory definitions used by the bundle
- [roles/](roles/) — helper roles used by the playbooks
- [vars/](vars/) — example local variable files for workstation-driven execution

The main entry point is [playbooks/configure_aap.yml](playbooks/configure_aap.yml). It reads the default settings, creates the project, credentials, execution environment, job templates, and workflows, and then applies them to the target AAP instance.

---

## Current workflow set

The current repo defines five workflow job templates. The names follow the default `Satellite - ` prefix declared in [aap_config/defaults.yml](aap_config/defaults.yml):

1. `Satellite - Publish Content Views Workflow`
2. `Satellite - Patch Cycle Step Workflow`
3. `Satellite - Update Systems Workflow`
4. `Satellite - Emergency Publish Workflow`
5. `Satellite - Process Errata Workflow`

The workflow logic is defined in [aap_config/workflow_job_templates.yml](aap_config/workflow_job_templates.yml), and the workflow summary is documented in [Workflows.md](Workflows.md).

### Job templates included

The bundle creates eight job templates, one per playbook:

| Template | Playbook | Inventory |
| --- | --- | --- |
| `Satellite - Ensure Sync Plan Complete` | [playbooks/check_syncplan_complete.yml](playbooks/check_syncplan_complete.yml) | Control |
| `Satellite - Clean Emergency Content View` | [playbooks/clean_emergency.yml](playbooks/clean_emergency.yml) | Control |
| `Satellite - Emergency Publish` | [playbooks/emergency_publish.yml](playbooks/emergency_publish.yml) | Control |
| `Satellite - Filter Available Errata` | [playbooks/filter_errata.yml](playbooks/filter_errata.yml) | Clients |
| `Satellite - Promote Content Views` | [playbooks/promote_content_views.yml](playbooks/promote_content_views.yml) | Control |
| `Satellite - Publish Content Views` | [playbooks/publish_content_views.yml](playbooks/publish_content_views.yml) | Control |
| `Satellite - Report Installable Errata` | [playbooks/report_errata.yml](playbooks/report_errata.yml) | Clients |
| `Satellite - Update Systems` | [playbooks/update_systems.yml](playbooks/update_systems.yml) | Clients |

Workflow failures use the configured notification template `Satellite - Workflow Failure`, rather than a workflow failure node. That behavior is defined in [aap_config/notification_templates.yml](aap_config/notification_templates.yml).

---

## Recommended setup flow

### 1. Prerequisites

- Ansible Automation Platform 2.4 or later with permissions to create objects in the target organization
- A Satellite 6.18 instance with content-view and lifecycle permissions
- A container registry you can push an execution environment to

### 2. Build and push the execution environment

```bash
cd execution-environment
ansible-builder build -f execution-environment.yml -t satellite-workflow-ee:1.0.0
podman tag satellite-workflow-ee:1.0.0 quay.io/yourorg/satellite-workflow-ee:1.0.0
podman push quay.io/yourorg/satellite-workflow-ee:1.0.0
```

This bakes in `redhat.satellite`, `community.general` and the `jmespath`
library the `json_query` filters depend on.

This is the image referenced by `sat_ee_image` in [aap_config/defaults.yml](aap_config/defaults.yml).

### 3. Edit the default configuration

The central place for environment-specific values is [aap_config/defaults.yml](aap_config/defaults.yml). This includes:

- AAP and Satellite connection settings
- Satellite organization and lifecycle path
- content-view names and repository filters
- patch groups and host-group definitions
- project and execution environment references
- alert recipients and approval behavior

### 4. Create a local variables file for workstation runs

The repo ships with [vars/install.example.yml](vars/install.example.yml). Copy it to `vars/install.local.yml` and fill in your real values:

```bash
cp vars/install.example.yml vars/install.local.yml
```

Then run the bundle with:

```bash
ansible-galaxy collection install -r collections/requirements.yml
ansible-playbook playbooks/configure_aap.yml -e @aap_config/defaults.yml -e @vars/install.local.yml
```

Add `--check` to preview the changes without applying them.

### 5. Complete any manual credentials

The bundle creates the credentials it can infer, but some values are intentionally left for manual completion in AAP:

- `Satellite - Client SSH` — SSH key or user credentials for client patching
- `Satellite - Inventory Source` — Satellite inventory credential if your inventory source requires a dedicated credential
- `Satellite - API` — if the password is not supplied at runtime

The configuration is intentionally idempotent: re-running the playbook applies changes without overwriting manual credential values that are already set.

---

## Variable source model

The bundle follows the same pattern used throughout the repo:

- values from [aap_config/defaults.yml](aap_config/defaults.yml) are static defaults
- values from [vars/install.example.yml](vars/install.example.yml) are used for workstation execution
- runtime credentials are supplied as AAP credentials or environment variables such as `CONTROLLER_HOST`, `CONTROLLER_USERNAME`, `CONTROLLER_PASSWORD`
- survey-driven values are used for workflow job template inputs where enabled

This keeps the project portable while preserving the AAP credential model for secrets.
## Why two inventories

**Satellite - Control** holds a single `localhost` entry. The content view
playbooks drive the Satellite REST API, so they need somewhere to execute, not
SSH access to the Satellite server. Keeping this to one host is what guarantees
each content view is published once — pointing these playbooks at a client
inventory would publish every content view once per client.

**Satellite - Clients** is sourced from Satellite itself, so host groups and
host collections stay authoritative. This is what makes the HA patch-group
pattern in [`docs/satellite/patching.md`](docs/satellite/patching.md) work.

---

## Repository layout

```text
.
├── README.md
├── Workflows.md
├── aap_config/
│   ├── defaults.yml
│   ├── job_templates.yml
│   ├── workflow_job_templates.yml
│   ├── surveys/
│   └── ...
├── collections/
│   └── requirements.yml
├── docs/
│   └── satellite/
├── execution-environment/
├── inventories/
├── playbooks/
├── roles/
├── vars/
│   ├── install.example.yml
│   └── ...
└── ansible.cfg
```

---

## Notes

- The docs under [docs/satellite/](docs/satellite/) are the authoritative reference for the Satellite content-view and lifecycle assumptions the automation relies on.
- The `sat_require_patch_approval` setting in [aap_config/defaults.yml](aap_config/defaults.yml) controls whether the approval gate is inserted before the patching stages.
- The repo includes a process-errata workflow to detect available errata and trigger the emergency publish flow when relevant, in addition to the standard lifecycle patching workflows.

For a deeper look at the workflow graph and lifecycle behavior, see [Workflows.md](Workflows.md).
