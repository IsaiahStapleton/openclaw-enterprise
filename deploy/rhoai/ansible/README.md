# Ansible install and upgrade playbooks

These playbooks automate the install in [README.md](../README.md) and the
upgrade in [UPGRADE.md](../UPGRADE.md) from this directory.

| Playbook        | Purpose                                                         |
| --------------- | --------------------------------------------------------------- |
| `install.yml`   | Full install in tagged stages, optionally with a first Agent.   |
| `teardown.yml`  | Removes what `install.yml` created.                             |
| `preflight.yml` | Prepares and checks an upgrade without an outage.               |
| `upgrade.yml`   | Runs the upgrade in a maintenance window.                       |
| `resume.yml`    | Continues an upgrade paused for a separate database migration.  |
| `redeploy.yml`  | Redeploys the Agents `upgrade.yml` stopped.                     |

## Quick start

Write a vars file outside the repository (`/secure/oce-vars.yml` here):

```yaml
occ_input_directory: /secure/occ
oce_release_checkout: /secure/src/openclaw-enterprise-release
occ_admin_email: admin@example.com
occ_expected_rev: "<reviewed full 40-character OCE commit>"
```

Log in to the target cluster with `oc` as a cluster administrator, then:

```bash
cd deploy/rhoai/ansible
ansible-playbook install.yml -e @/secure/oce-vars.yml
```

This installs OCE with the published images. The Console is at
`https://occ.<cluster apps domain>/console/login`; the administrator password
is in `/secure/occ/initial-admin-password`. Setting `occ_agent_name` also
creates a first Agent (see [First Agent](#first-agent)).

## Prerequisites

- ansible-core 2.18 on the machine that holds the inputs, plus the tools
  `tasks/guard.yml` checks for: `jq`, `yq`, `oc`, `go`, `git`, `curl`,
  `openssl`, `kubectl`, `helm`, `python3`, `node`, `pnpm`, `envsubst`,
  `sha256sum`.
- Cluster administrator access; `install.yml` checks it with
  `oc auth can-i '*' '*' --all-namespaces`.
- OpenShift 4.22 or later, with at least two ready, schedulable `amd64`
  workers.
- A separate clean release checkout or `git worktree` of this repository.
  The playbooks check out the image revision there; keep this tooling
  checkout at its current revision.
- A private input directory outside both checkouts. `install.yml` creates
  it (mode `0700`); the upgrade playbooks need the one the install filled.
- A maintenance window for `upgrade.yml`.

**OpenShell pin, upstream v0.1.11.** With the v0.1.10 images the sandbox
network broker panicked on every outbound connect on RHEL 9 kernels, so Agent
deployments failed the startup model check (ai-openshell/openshell#6069) —
observed on OpenShift 4.21 (RHEL CoreOS 9.6) and on 4.22.22 (RHEL CoreOS
9.8). The fix resolves clock ticks without rustix auxv init (openshell#6076)
and is only in the upstream 0.1.11 line: every v0.1.10 rhaiv build, including
rhaiv.5, still panics — verified against rhaiv.5 on 4.22.22. These playbooks
therefore install the upstream 0.1.11 chart and images, and can move back to
the rhaiv line once it carries the fix.

## Variables file

Copy [vars.example.yml](vars.example.yml) to a private file outside both
checkouts and outside the input directory (teardown archives everything it
does not recognise in the input directory), and pass it with `-e @file` on
every run. All defaults are in
[group_vars/all/main.yml](group_vars/all/main.yml).

Required on every playbook:

- `occ_input_directory`: the private input directory (absolute path).
- `oce_release_checkout`: the release checkout (absolute path, the work tree
  root).
- `occ_expected_rev`: the reviewed 40-character OCE commit the published
  images must resolve to; see [Images](#images).

`install.yml` also needs `occ_admin_email`, the bootstrap administrator
account.

`occ_console_host` is optional. Empty, `install.yml` uses
`occ.<cluster apps domain>`, and the other playbooks read the host from
`console-route.yaml` in the input directory.

## Install

`install.yml` runs these stages in order. `guard` and the input checks run on
every invocation: they save the current `oc` context to
`<input directory>/kubeconfig` on the first run, and every later run of any
playbook targets that saved cluster, whatever the shell's current context is.

| Tag             | What it does                                                                                                           |
| --------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `cluster`       | Labels two workers `oce-role=control` and `oce-role=agent`, installs the cert-manager Operator and the admission stage. |
| `images`        | Pins the published images (see [Images](#images)), checks out that revision in the release checkout, builds `occ`.     |
| `openshell`     | Installs the pinned Agent Sandbox controller and the OpenShell gateway.                                                |
| `postgres`      | Installs the PostgreSQL Operator and cluster, generates the database passwords, bootstraps a fresh database.           |
| `control-plane` | Prepares `values.yaml` and `installation.yaml`, creates the system Secrets, installs the OCE chart and Console Route.   |
| `tenant`        | Grants the control plane access to the bootstrap tenant namespace and waits for the OCC Namespace to be ready.         |
| `routing`       | Installs Envoy Gateway and turns on private Gateway routing in the values and the Installation.                        |
| `model-provider` | Applies a custom model endpoint to the Installation (see [First Agent](#first-agent)).                                  |
| `agent`         | Creates the first Agent and its credential source.                                                                     |
| `agent-deploy`  | Deploys the first Agent and waits for it.                                                                               |

`occ_control_node` and `occ_agent_node` choose the nodes; empty picks the
first two ready `amd64` workers by name.

The bootstrap OCC Namespace (`default`) can fail to provision when OCC
queries OpenShell before OpenShell has admitted the tenant namespace. A
failed Namespace cannot be retried and its name stays reserved, so the
`tenant` stage replaces it once with a Namespace named
`occ_namespace_retry_name` (default `default-2`) and the first Agent is
created there. Change the name when it is already taken.

### Re-running

Stages are written to be re-run, and a stage can be run on its own once the
stages before it have completed:

```bash
ansible-playbook install.yml -e @/secure/oce-vars.yml --tags routing
```

Generated credentials (database passwords, auth secret, administrator
password and service key, private routing key) are created once and reused.
The system Secrets are created only when missing and never replaced, and
`values.yaml` is prepared only when it does not exist yet. Delete nothing in
the input directory between runs; use [Teardown](#teardown) to start over.

`agent-deploy` depends on facts the `agent` stage sets, so run
`--tags agent` (which includes it) rather than `--tags agent-deploy` alone.

## Images

The `images` stage pins the images Red Hat publishes (`occ_controller_tag`,
`occ_runtime_tag`, both `latest`) and refuses them unless they resolve to
`occ_expected_rev`. On a mismatch the previous `images.env` and
`published-images.json` are restored.

## OpenShell

The `openshell` stage installs the Agent Sandbox controller and the OpenShell
gateway at the versions pinned in
[group_vars/all/main.yml](group_vars/all/main.yml), which follow
[README.md step 2](../README.md#2-install-openshell). The gateway chart is
packaged from the pinned midstream commit (`occ_openshell_chart_commit`) and
installed with `manifests/openshift/openshell-gateway-values.yaml`.

## First Agent

The `agent` stage creates one Agent with a credential source, a model egress
policy addition and the namespace grants it needs; `agent-deploy` then deploys
it and waits for the deployment to succeed (up to about 22 minutes). Add these
to the vars file:

```yaml
occ_agent_name: first-agent
occ_model_api_key: "{{ lookup('ansible.builtin.file', '~/.config/oce/model-key') }}"
```

Keep the key in a file outside the repository (mode `0600`) and read it at
run time with a lookup as above; never write the key itself into the vars
file or the repository.

| Variable             | Default            | Effect                                                                |
| -------------------- | ------------------ | --------------------------------------------------------------------- |
| `occ_agent_name`     | `""`               | Agent name. Required by the `agent` stage.                            |
| `occ_model_api_key`  | `""`               | Model API key. Required by the `agent` stage.                         |
| `occ_agent_model`    | `gpt-6-luna`       | Model, used as `codex/<model>`.                                        |
| `occ_model_base_url` | `""`               | Empty keeps the default OpenAI endpoint (`api.openai.com`).           |
| `occ_model_protocol` | `openai-responses` | Protocol of a custom endpoint.                                        |

With an empty `occ_model_base_url` the credential source uses the `openai`
provider preset. A custom OpenAI-compatible endpoint makes the playbook:

1. set the Installation's model provider (protocol and base URL) and add a
   `codex-custom-model-egress` network policy ceiling entry for its host on
   port 443 (`model-provider` stage, which restarts the API and worker when
   the Installation changed);
2. create a Static Connection Template named `<agent> model endpoint` through
   the HTTP API, for `POST <base URL path>/responses` on port 443;
3. create the credential source from that template.

The stage is idempotent by name: it reuses an existing Agent named
`occ_agent_name`, credential source `<agent>-model` and template, and does not
update them. Changing the key or endpoint of an existing Agent is a manual
change. Every run of `agent-deploy` deploys the Agent again; skip it with
`--skip-tags agent-deploy`.

## Teardown

Destructive: Agents, their workspaces and the OCE database are deleted.
`teardown.yml` refuses to run without `occ_confirm_teardown=true`:

```bash
ansible-playbook teardown.yml -e @/secure/oce-vars.yml -e occ_confirm_teardown=true
```

It targets the cluster in the saved `<input directory>/kubeconfig` and prints
it first. It removes the tenant namespaces, the OCE release and Console
Route, Envoy Gateway, PostgreSQL (with the PostgreSQL Operator, whose
namespace it deletes), OpenShell, the Agent Sandbox controller and the node
labels.

| Variable                   | Default | Effect                                                                                                       |
| -------------------------- | ------- | ------------------------------------------------------------------------------------------------------------ |
| `occ_teardown_operators`   | `true`  | Removes the cert-manager Operator and the cert-manager and PostgreSQL Operator CRDs.                         |

Generated inputs are archived, not deleted: they move to
`<input directory>/archive-<UTC timestamp>/`. The kubeconfig and downloaded
charts stay in place; a reinstall generates new credentials.

## Upgrade

```bash
cd deploy/rhoai/ansible
ansible-playbook preflight.yml -e @/secure/oce-vars.yml
ansible-playbook upgrade.yml   -e @/secure/oce-vars.yml
# re-save each Agent's model-egress policy addition (manual, see below)
ansible-playbook redeploy.yml  -e @/secure/oce-vars.yml
```

The input directory must contain `kubeconfig`, `values.yaml`,
`installation.yaml` and `initial-admin-service-key.json`, and must not be
group- or world-writable.

Upgrade options:

| Variable                    | Default | Effect                                                                                                            |
| --------------------------- | ------- | ----------------------------------------------------------------------------------------------------------------- |
| `occ_apply_extra_args`      | `[]`    | Expert options passed after `--` to `apply`, `migration apply` and `resume`. Keep them identical across the run. |
| `occ_confirm_outage`        | `false` | `true` skips the interactive outage prompt in `upgrade.yml`.                                                      |
| `occ_auto_resume_migration` | `true`  | Continue through a separate database migration pause (exit 3) inside `upgrade.yml`.                              |
| `occ_auto_redeploy`         | `false` | Redeploy the stopped Agents at the end of `upgrade.yml`. Leave it off when the runtime image changes.            |
| `occ_upgrade_openshell`     | `false` | Upgrade the Agent Sandbox controller and the OpenShell gateway in the window (see [Upgrade OpenShell](#upgrade-openshell)). |
| `occ_stop_retries`          | `60`    | Inventory polls while waiting for Agents to stop.                                                                 |
| `occ_stop_delay`            | `10`    | Seconds between those polls.                                                                                      |
| `occ_run_dir`               | `""`    | Evidence directory for `resume.yml` when the run marker does not record one.                                      |
| `occ_ca_bundle`             | `""`    | CA bundle for the Console and OCC API when their certificate is not publicly trusted (all playbooks).            |

## Run order and cluster effects

1. **`preflight.yml`**, any time before the window. No outage: Agents, the
   API and the worker keep serving. It resolves the images,
   checks out that revision in the release checkout, builds `occ`, renders
   `upgrade-profile.json`, binds the Installation Secret's
   `openclaw.dev/installation-id` annotation if it is missing, and runs
   `plan`, `migration check` (one temporary Job) and `preflight` (temporary
   resources, cleaned up before it reports).
2. **`upgrade.yml`**, in the window. It repeats everything in
   `preflight.yml`, asks you to type `yes` (or takes
   `-e occ_confirm_outage=true`), then:
   - records every running Agent as `namespace agent activeRevision` in
     `stopped-agents.txt` (mode `0600`), stops them, and waits until none is
     running, stopping, or deploying;
   - with `occ_upgrade_openshell=true`, upgrades OpenShell (see
     [Upgrade OpenShell](#upgrade-openshell));
   - writes the run marker and runs
     `occ installation upgrade apply --auto-approve`, which stops the API
     and worker and deploys the new release. The playbook shows apply's
     output, including its `Evidence:` directory, when apply returns.
   - On a separate database migration pause (exit 3) it runs
     `migration apply` and then `resume -- --migration-history-checked`,
     unless `occ_auto_resume_migration` is `false`.
   - The Agents stay stopped. It prints the next step.
3. **Re-save the model-egress policy addition** on every recorded Agent
   (manual, see below).
4. **`redeploy.yml`** deploys each Agent in `stopped-agents.txt` with
   `occ agent deploy --retain-harness-overrides <revision>`. It refuses the
   whole file if any line lacks a `rev_...` revision (the CLI would
   otherwise deploy without the recorded Harness overrides), skips Agents
   the inventory already shows running or deploying, and renames the file
   to `stopped-agents.txt.<UTC timestamp>` once every Agent is deployed or
   running. A partial failure keeps the file, so re-running is safe. Then
   verify a model turn on each Agent
   ([Deploy and verify](../manifests/agents/README.md#deploy-and-verify)).

The phases carry tags (`preflight`, `stop`, `openshell`, `apply`, `redeploy`) so
`--list-tags` and `--list-tasks` show them. Skipping or selecting phases of
`upgrade.yml` with `--tags` or `--skip-tags` is not supported: each phase
depends on facts and files the earlier ones produce.

`stopped-agents.txt` is only ever extended. If `upgrade.yml` fails while
stopping Agents, run it again: Agents already stopped keep their recorded
revisions and newly running Agents are appended.

## Upgrade OpenShell

`preflight.yml` and `upgrade.yml` always print the installed gateway chart
version next to the pinned one. Nothing changes unless
`occ_upgrade_openshell` is `true`. Then:

- **Preflight** refuses a pinned version older than the installed one, and
  refuses when the gateway's live Helm values differ from the values the
  upgrade would apply (`openshell-gateway-values.yaml`, image pins aside).
  It names the differing
  keys. The upgrade replaces the release's values, so a gateway that carries
  values the playbook did not install (dashboard OIDC, the mTLS overlay and
  its post-renderer) is not upgraded here: upgrade it by hand
  ([UPGRADE.md](../UPGRADE.md#upgrade-openshell)) and leave the option off.
- **`upgrade.yml`** runs the `openshell` install stage again after the Agents
  have stopped and before `apply`: it applies the pinned Agent Sandbox
  controller, fetches and verifies the pinned chart, and runs
  `helm upgrade` on the gateway. If this fails, `apply` has not started: the
  OCC API still serves on the old release and the Agents are stopped.
  Fix the cause and run `upgrade.yml` again, or redeploy the Agents with
  `redeploy.yml`.

The redeployed Agents start new sandboxes from the upgraded images.

## Recovery

`upgrade.yml` writes `ansible-upgrade-run.json` (mode `0600`) in the input
directory just before `apply` starts and records the evidence directory in it
when apply returns. The marker is removed only when the run completes. While
it exists, `preflight.yml` and `upgrade.yml` refuse to run, because
re-rendering `upgrade-profile.json` over an interrupted run makes it
impossible to resume (see [UPGRADE.md](../UPGRADE.md)). If apply fails before
printing an evidence directory, no run started and the marker is removed.

To continue a run that paused for a separate database migration:

```bash
ansible-playbook resume.yml -e @/secure/oce-vars.yml
```

It never re-renders the profile. It takes the run from the marker, or from
`-e occ_run_dir=PATH` when the marker has none (for example after Ansible
itself was interrupted during apply; by default the run is the newest
`occ-apply-*/evidence` directory beside `upgrade-profile.json`). It shows
`occ installation upgrade status`, runs `migration apply` and, only if that
succeeds, `resume -- --migration-history-checked`, then removes the marker.
Re-running it after a failed resume is safe while the run has not reached
Helm submission: `migration apply` skips stages it already verified.

`resume.yml` refuses, and leaves the marker, when the run:

- has no `database-migration-handoff.json` (it was interrupted for another
  reason), or
- records `helm-started` (Helm submission began).

Those cases need an operator to reconcile processes, Helm and migration state
and choose any recovery attestations. Follow
[Recover a partial production upgrade](../../../docs/guides/deploy/production-upgrade-recovery.md)
and [Recover an interrupted run](../../../docs/guides/deploy/production-upgrade-command.md#recover-an-interrupted-run),
run `occ installation upgrade resume RUN --profile ...` by hand from the
release checkout with the same expert options, and delete the marker once the
run reports completion.

## Manual steps

These are not automated:

- **Raise the model-egress ceiling** before a runtime image bump, through the
  separate Installation change, and keep `installation.yaml` in sync with the
  live Installation. See [UPGRADE.md](../UPGRADE.md) and
  [Change the Installation](../../../docs/guides/deploy/production-installation-changes.md).
- **Immutable Installation Secret**: stage the successor Secret yourself
  ([Upgrade with an immutable Installation Secret](../../../docs/guides/deploy/immutable-installation-upgrade.md))
  and pass it through
  `occ_apply_extra_args: ["--candidate-values", "/secure/occ/candidate-values.yaml"]`.
- **Re-save each Agent's model-egress policy addition** with the new Codex
  binary path after a runtime image bump, before `redeploy.yml`. See
  [Allow the model endpoint for the Agent](../manifests/agents/README.md#allow-the-model-endpoint-for-the-agent).
  This is why `occ_auto_redeploy` defaults to `false`.
- **Agents that never completed a first deployment**: the inventory cannot
  see their queued stop work, so the wait in `upgrade.yml` cannot either.
  Such an Agent is recorded with revision `null`, and `upgrade.yml` stops
  before apply after requesting its stop. Confirm its runtime has shut down
  and run `upgrade.yml` again; it continues because the Agent is no longer
  running. After the upgrade, deploy it by hand and remove its line before
  running `redeploy.yml`.
