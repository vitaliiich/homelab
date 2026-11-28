Ansible for my homelab VMs (Proxmox) and VPS instances: bootstrap, CIS-style hardening ([devsec.hardening](https://github.com/dev-sec/ansible-collection-hardening)), automatic security updates and rolling patching. Works on Debian/Ubuntu and RHEL-family.

```
inventory/                  # hosts.yml, group_vars/, host_vars/
playbooks/bootstrap.yml     # create admin user on a fresh root-only server
playbooks/harden.yml        # OS + SSH hardening, automatic updates
playbooks/update.yml        # patch now, reboot one host at a time if needed
roles/auto_updates/         # unattended-upgrades (Debian/Ubuntu), dnf-automatic (RHEL)
```

## Setup
```bash
sudo pacman -S ansible                                # Arch; Ansible >= 2.16
ansible-galaxy collection install -r requirements.yml
```

## Scenarios
### 1. New host: bootstrap the admin user
Fresh server with root access only. Creates the admin user with a password, SSH key, and sudo **with a password** (no `NOPASSWD`).

```bash
# Add the host to inventory/hosts.yml, then log in as root (add --ask-pass for a root password)
ansible-playbook playbooks/bootstrap.yml -l <new_host> -e ansible_user=root --ask-pass

# Check: SSH as the admin user and sudo works
ansible <new_host> -b -K -m command -a whoami            # -> root
```

The password is asked for at the start and stored only as a hash. 

If the user already exists (e.g. created by cloud-init), add `-e admin_password_update=always` to rewrite the "empty" password with the preferred one.

### 2. New host: harden it
```bash
ansible-playbook playbooks/harden.yml -l <new_host> -K --check --diff    # preview
ansible-playbook playbooks/harden.yml -l <new_host> -K                   # apply
```

- Before applying, snapshot the server and keep an SSH session open. After applying, test a **new** session and reboot.
- Root login and SSH password login are disabled; only the admin user can log in, with its key.
- The current SSH port is detected and kept. To change it, set `ssh_server_ports_override: ["2222"]`
  in `host_vars/<new_host>.yml` and update `ansible_port` / `~/.ssh/config`.
- Run one part only: `--tags os_hardening`, `--tags ssh_hardening` or `--tags auto_updates`.
- Not for Proxmox nodes (they need root SSH between each other) or LXC containers.

### 3. Automatic updates: on/off, reboots, reboot time
On by default for every host: security updates only, no automatic reboots. Change it per host (`host_vars/<host>.yml`) or per group (`group_vars/<group>.yml`):
```yaml
auto_updates_enabled: true          # false = switch automatic updates off
auto_updates_security_only: true    # false = all updates from the distro's own repos
auto_updates_reboot: true           # reboot automatically when an update needs it
auto_updates_reboot_time: "03:30"   # Debian/Ubuntu only (RHEL reboots right after updating, 9+ only)
```

```bash
ansible-playbook playbooks/harden.yml -l <host> -K --tags auto_updates

# Check on the host
sudo unattended-upgrade --dry-run --debug       # Debian/Ubuntu
systemctl list-timers 'dnf-automatic*'          # RHEL
```

On Debian/Ubuntu the role keeps exactly **one** config file (`/etc/apt/apt.conf.d/90unattended-upgrades-ansible`) and deletes any other auto-update config, so no leftover file can override it.

### 4. Patch all hosts now
```bash
ansible-playbook playbooks/update.yml -K --check                # preview
ansible-playbook playbooks/update.yml -K                        # one host at a time, reboot if needed
ansible-playbook playbooks/update.yml -K -e allow_reboot=false  # install, don't reboot now
ansible-playbook playbooks/update.yml -K -e auto_updates_reboot=true # install, allow auto-reboots on each auto-update
```

Stays within the current release (no Debian 13 to 14 upgrades).

### 5. Docker, Podman and Kubernetes hosts
The hardening turns IP forwarding off, which breaks container networking. Put the host in the right group:

| Group | What it changes |
|---|---|
| `container_hosts` (Docker/Podman) | IP forwarding on; user namespaces allowed for rootless Podman |
| `k8s_nodes` (kubeadm + Cilium) | IPv4/IPv6 forwarding on; reverse-path filtering off |

- Automatic updates never touch third-party repos (Docker, `pkgs.k8s.io`) on Debian/Ubuntu, so `kubelet` is never upgraded behind your back. On RHEL, keep `exclude=kubelet kubeadm kubectl` in the Kubernetes repo file.
- Leave `auto_updates_reboot` off on k8s nodes. For a gentle restart, drain each node before patching:

  ```bash
  kubectl drain node01 --ignore-daemonsets
  ansible-playbook playbooks/update.yml -l node01 -K
  kubectl uncordon node01
  ```

- After hardening: `kubectl get nodes`, `cilium status`, and `podman ps -a` / `docker ps -a`.

### 6. Hosts with special needs
Set in `host_vars/<host>.yml`:

| Situation | Setting |
|---|---|
| VPS gets IPv6 by SLAAC (`ip -6 addr` shows `dynamic`) | `sysctl_overwrite` with `net.ipv6.conf.all.accept_ra: 1` and `...autoconf: 1` |
| SSH only on a VPN address, or also on IPv6 | `ssh_listen_to: ["100.x.y.z"]` / `["0.0.0.0", "::"]` |
| SSH tunnels or VS Code Remote-SSH | `ssh_allow_tcp_forwarding: "yes"` |
| RHEL host with SELinux disabled | `os_selinux_state: permissive` first (switching straight to enforcing can break logins) |

Defaults for all hosts (UEFI-safe `vfat`, no password expiry for the admin user) are in
`group_vars/all.yml`.
