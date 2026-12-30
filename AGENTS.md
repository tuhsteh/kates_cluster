# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this repo is

Ansible automation for an 8-node ARM single-board-computer cluster (FriendlyElec NanoPC-T4; Raspberry Pi is also supported via `board_detect`). Nodes are `kate0`–`kate7`: `kate0` is the leader (`stage_leader`), `kate1`–`kate7` are members (`stage_members`). Everything is configured over SSH from a workstation; there is no CI and no automated test suite. `ansible-lint` is the gate.

## Layout

| Path | Purpose |
|------|---------|
| `*.yaml` (repo root) | Workload entry points; each only imports shared playbooks |
| `playbooks/shared/*.yaml` | Leader/member role lists, in execution order |
| `removals/remove-*.yaml` | Reverse a workload's changes (never the Linux baseline); `removals/shared/confirm.yaml` is the confirmation gate |
| `roles/<snake_case>/` | One role per concern (`defaults/`, `tasks/`, `handlers/`, `templates/`) |
| `ansible.cfg`, `hosts.inv`, `ssh.cfg` | Runtime defaults, inventory groups, SSH options |
| `collections/requirements.yml` | Required collections |
| `*.sh` (repo root) | Ad-hoc network/SSH/benchmark helpers run from the workstation |
| `.context/` | Committed project knowledge (see below) |

Entry points:

| Playbook | Imports |
|----------|---------|
| `minimal.yaml` | `minimal_base` |
| `exo-ai.yaml` | `linux_base`, `ai_roles` (exo or localai backend, open-webui) |
| `k3s-cluster.yaml` | `linux_base`, `k3s_cluster_roles` |
| `selenium-grid.yaml` | `linux_base`, `selenium_prereqs`, `selenium_roles` |
| `gluster-storage.yaml` | `linux_base`, `gluster_roles` (GlusterFS, Samba, Cockpit) |
| `security-updates.yaml` | Standalone; applies updates with `serial: 1` |
| `temps.yaml` | Standalone; reports temperatures |
| `reboot-cluster.yaml` | Standalone; rolling reboot, members first then leader, `serial: 1`. Needs `-e reboot_confirm=true` |
| `removals/remove-{k3s-cluster,exo-ai,selenium-grid,gluster-storage}.yaml` | Undo the matching entry point's workload. Need `-e remove_confirm=true`; `-e remove_purge_data=true` also deletes persistent data. Keep them in step with the roles they reverse |

## Commands

```bash
ansible-galaxy collection install -r collections/requirements.yml   # once, and when requirements change
ansible-lint                                                        # required before finishing
ansible-playbook <entry>.yaml --syntax-check                        # no cluster access needed
ansible-playbook <entry>.yaml --check --diff [--tags <tag>] [--limit kate1.local]
```

- Inventory, user, become and SSH settings come from `ansible.cfg`; don't repeat `-i hosts.inv`.
- Treat real runs (no `--check`) against the cluster as the user's decision. Do not run them unprompted; `--check` against live nodes is acceptable if the user has said the cluster is reachable. Never run `security-updates.yaml` or anything that reboots without being asked.
- Secrets (for example `samba_user_password`) are passed with `-e` at run time. Never commit them or invent defaults for them.

## Conventions

- FQCN for every module (`ansible.builtin.*`, `ansible.posix.*`, `community.general.*`, `community.gluster.*`).
- Prefer modules over `command`/`shell`. When a command is unavoidable, set `changed_when` and `failed_when` (and `check_mode` where it is safe to run read-only commands).
- Use structured module arguments, explicit `true`/`false`, and quoted file modes (`"0644"`).
- Tasks must be idempotent; a second run reports no changes.
- Task names are clear, capitalised, and imperative. Tunables go in `defaults/main.yaml` with a role-name prefix (`samba_*`, `exo_*`).
- Add or rename a role by editing the directory under `roles/` **and** every `playbooks/shared/*.yaml` that references it, in both the leader and member plays where applicable.
- Role order and tags matter: tags only select roles, they never reorder them. Keep existing tag groups (`linux`, `k3s`, `storage`, `registry`, `monitoring`, `selenium`, `ai`, `gluster`, `samba`, `cockpit`, `security`, `tools`, ...) intact. Roles that must always run carry `always`.
- Gather-based IP lookups should use `ansible_default_ipv4.address` with a fallback, not `ansible_host` (see `.context/standards/ansible-gotchas.md`).
- Hardware assumptions are small: 4 GB RAM per node, NVMe root, CPU-only inference. Check board differences before adding memory-heavy or Pi-/T4-specific behaviour.

## Where to look first

1. `README.md`: hardware, flashing, software and goals.
2. `.context/domains/ansible-playbook.md`: playbook structure, tag groups and invocations.
3. `.context/standards/ansible-gotchas.md`: pitfalls already hit; read before writing templates or cross-host logic.
4. `.context/domains/*hardware*.md`: board constraints.
5. `.context/standards/ai-tooling-strategy.md` and `AI_MODEL_ALLOWLIST.md`: AI workload choices and approved models.
6. `.context/tasks/<name>/plan.md` and `.context/retrospectives.md`: history and rationale for past changes.

## Keeping docs true

- When a change alters entry points, tags, role order or conventions, update `.context/domains/ansible-playbook.md` and this file in the same change.
- Record newly learned pitfalls in `.context/standards/ansible-gotchas.md`.
- Only add a `.context/tasks/<name>/plan.md` for substantial, multi-step work.

## Before you finish

- [ ] `ansible-lint` passes.
- [ ] `--syntax-check` passes for each affected entry point.
- [ ] Role names in `playbooks/shared/*.yaml` match `roles/` directories.
- [ ] No secrets, host-specific one-offs or generated files committed.
- [ ] Relevant `.context/` docs updated.
