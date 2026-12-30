# Ansible Playbook Structure

## Playbook Overview

This repository uses workload-specific top-level playbooks. Each entry point imports one or more shared playbooks from `playbooks/shared/`.

| Entry Point | Purpose | Imports |
|-------------|---------|---------|
| `minimal.yaml` | Minimal Linux baseline only | `playbooks/shared/minimal_base.yaml` |
| `exo-ai.yaml` | Linux baseline + exo/open-webui AI stack | `playbooks/shared/linux_base.yaml`, `playbooks/shared/ai_roles.yaml` |
| `k3s-cluster.yaml` | Linux baseline + full k3s platform stack | `playbooks/shared/linux_base.yaml`, `playbooks/shared/k3s_cluster_roles.yaml` |
| `selenium-grid.yaml` | Linux baseline + selenium-focused k3s stack | `playbooks/shared/linux_base.yaml`, `playbooks/shared/selenium_prereqs.yaml`, `playbooks/shared/selenium_roles.yaml` |
| `gluster-storage.yaml` | Linux baseline + GlusterFS on all nodes, Samba and Cockpit gateway on the leader | `playbooks/shared/linux_base.yaml`, `playbooks/shared/gluster_roles.yaml` |
| `security-updates.yaml` | Install pending Debian security updates now, one node at a time (`serial: 1`), rebooting if required | `security_updates_apply` role (depends on `security_updates_check`) |
| `temps.yaml` | Report node temperatures only | `therm` role |
| `reboot-cluster.yaml` | Rolling reboot, one node at a time (members first, leader last); requires `-e reboot_confirm=true`, optional `-e reboot_pause_seconds=N` (default 30) between members | none (standalone) |

## Removal Playbooks

`removals/remove-*.yaml` reverse a workload so a node can switch profiles (for example K3s to AI) without re-flashing. They never touch the Linux baseline (`linux_base`/`minimal_base`) and never remove shared apt packages. Each imports `removals/shared/confirm.yaml`, which aborts unless `-e remove_confirm=true` is passed (skipped under `--check`). Role defaults are loaded with `vars_files: ../roles/<role>/defaults/main.yaml` so paths and names stay single-sourced.

| Playbook | Reverses | Notes |
|----------|----------|-------|
| `remove-k3s-cluster.yaml` | `k3s-cluster.yaml`, `selenium-grid.yaml` | Members first, then leader; runs the k3s uninstall scripts, removes k3s data dir, helm, htpasswd, workstation kubeconfig |
| `remove-selenium-grid.yaml` | selenium roles only | Leaves k3s, Longhorn and the registry; keeps the media PVC unless purging |
| `remove-exo-ai.yaml` | `exo-ai.yaml` | Stops exo/localai/open-webui; leaves docker.io, nodejs, build packages |
| `remove-gluster-storage.yaml` | `gluster-storage.yaml` | Samba/Cockpit, volume delete, peer detach, then glusterd and packages on all nodes |

`-e remove_purge_data=true` additionally deletes persistent data: Longhorn replicas, exo/LocalAI models and the exo user, the open-webui volume, Gluster bricks, the selenium PVC. Not reversed: apt packages installed by the roles, the multipathd disable, and anything the Linux baseline owns. Reboot after removing k3s if networking looks stale.

```bash
ansible-playbook removals/remove-exo-ai.yaml -e remove_confirm=true
ansible-playbook removals/remove-k3s-cluster.yaml -e remove_confirm=true -e remove_purge_data=true
```

Shared playbooks define two plays that run sequentially:

| Play | Hosts | Roles run |
|------|-------|-----------|
| `Configure stage leader (...)` | `stage_leader` (`kate0` in current inventory) | Role groups depend on imported shared playbook |
| `Configure stage members (...)` | `stage_members` (`kate1`–`kate7` in current inventory) | Role groups depend on imported shared playbook |

Roles within each play run in declaration order regardless of which tags are active. Tag filtering selects which roles execute, but never reorders them.

## Tag Groups

Each tag maps to a named concern. Applying a tag runs only the roles in that group, across both plays unless noted. Role membership below is the current state across the shared playbooks.

| Tag | Roles | Plays |
|-----|-------|-------|
| `linux` | `board_detect`, `sudoers`, `ssh_hostkeys`, `set_hostname`, `bashrc`, `mdns`, `swapoff`, `date`, `mem_count`, `print_boot_cmdline_txt`, `cgroup` (except `minimal_base` members), `fstab`, `sysctl_sdcard`, `sysctl_k3s` (linux base only), `kernel_modules` (linux base only), `log_ramdisk`, `network_tmpfs`, `apt_hardening`, `services_headless`, `fake_hwclock`, `boot_opts`, `apt_get` | both |
| `k3s` | `k3s_leader` / `k3s_member` | both |
| `storage` | `longhorn_prereqs`, `longhorn` | both — but `longhorn` only runs on `stage_leader`; members get `longhorn_prereqs` only |
| `registry` | `docker_registry` | `stage_leader` only |
| `monitoring` | `prometheus` | `stage_leader` only |
| `selenium` | `selenium_media`, `selenium_grid` | `stage_leader` only |
| `ai` | `exo`, `open_webui` (leader only for `open_webui`) | both for `exo`, leader only for `open_webui` |
| `tools` | `iperf3` | both (`linux_base` only) |
| `security` | `security_updates_check` | both — daily systemd timer that reports pending security updates and emails when the set changes; installs only when `security_updates_check_auto_apply: true` (default `false`) |
| `therm` | `therm` | both (also runs under `linux` in `minimal_base`; standalone in `temps.yaml` and `ai_roles`) |
| `gluster` | `glusterfs` | both — all nodes run glusterd; the leader runs the one-time peer probe and volume creation (`glusterfs_primary`) |
| `samba` | `samba` | `stage_leader` only — shares the Gluster volume; password comes from `-e samba_user_password=...` and the task is skipped while empty |
| `cockpit` | `cockpit` | `stage_leader` only — installs Cockpit and the 45Drives file-sharing package |
| `ssh` | `ssh_hostkeys` | both |
| `sudoers` | `sudoers` | both |
| `mdns` | `mdns` | both |
| `mem` | `mem_count` | both |
| `tmpfs` | `log_ramdisk`, `network_tmpfs` | both |
| `headless` | `services_headless` | both |

## Common Invocations

```bash
# Minimal baseline on all nodes
ansible-playbook minimal.yaml -i hosts.inv

# AI profile (exo + open-webui)
ansible-playbook exo-ai.yaml -i hosts.inv

# Full k3s profile (storage, k3s, registry, monitoring, selenium)
ansible-playbook k3s-cluster.yaml -i hosts.inv

# Selenium profile (linux + k3s prereqs + selenium)
ansible-playbook selenium-grid.yaml -i hosts.inv

# Only Selenium roles
ansible-playbook k3s-cluster.yaml -i hosts.inv --tags selenium

# Only leader-side Kubernetes services (registry, monitoring, selenium)
ansible-playbook k3s-cluster.yaml -i hosts.inv --tags "registry,monitoring,selenium"

# Linux config only — useful after OS reinstall before k3s bootstrap
ansible-playbook k3s-cluster.yaml -i hosts.inv --tags linux

# Skip linux layer — useful when cluster is already configured
ansible-playbook k3s-cluster.yaml -i hosts.inv --skip-tags linux

# Storage layer only (Longhorn prereqs + install)
ansible-playbook k3s-cluster.yaml -i hosts.inv --tags storage

# GlusterFS + Samba + Cockpit
ansible-playbook gluster-storage.yaml -i hosts.inv -e samba_user_password=...

# Security updates now, one node at a time (may reboot)
ansible-playbook security-updates.yaml -i hosts.inv

# Temperatures
ansible-playbook temps.yaml -i hosts.inv
```

## Role Ordering Within a Play

Tags filter which roles run; they do not change role order. The declaration order inside each shared playbook is always preserved.

**`board_detect` must be first** in both plays — it sets the `board_platform` fact that all gated roles depend on. It is tagged `linux` and runs whenever the linux tag group runs.

**Example**: `--tags selenium` still executes `selenium_media` before `selenium_grid` because that is their order in `playbooks/shared/k3s_cluster_roles.yaml` (and in `playbooks/shared/selenium_roles.yaml` for the selenium profile).

This also means inter-tag dependencies are implicit. `longhorn` (tagged `storage`) runs after `k3s_leader` (tagged `k3s`) on the leader because of relative role order in the shared playbook, not because of an explicit dependency declaration.
