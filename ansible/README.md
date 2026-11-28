# ansible-homelab

Hardens homelab VMs and VPS instances with
[devsec.hardening](https://github.com/dev-sec/ansible-collection-hardening)
(`os_hardening` + `ssh_hardening`).

## Layout

```
ansible.cfg                 # project settings (inventory path, output format, SSH speedups)
requirements.yml            # collections to install
inventory/hosts.yml         # servers and groups
inventory/group_vars/*.yml  # settings per group (all, k8s_nodes, container_hosts, vps)
inventory/host_vars/        # settings for a single host (create when needed)
playbooks/bootstrap.yml     # one-time: create admin user on a fresh root-only VPS
playbooks/harden.yml        # apply hardening
```

## First run

```bash
# 1. Install the collection
ansible-galaxy collection install -r requirements.yml

# 2. Edit inventory/hosts.yml (VPS IPs) and admin_user in group_vars/all.yml

# 3. Check that Ansible can reach everything as your admin user, with sudo
ansible all -m ping
ansible all -b -m command -a whoami        # should print "root" for each host

# 4. New VPS with root-only access? Bootstrap it first
ansible-playbook playbooks/bootstrap.yml -l <host> -e ansible_user=root
```

## Rolling out hardening safely

1. Take a Proxmox snapshot of the test VM (or a provider snapshot for a VPS).
2. Keep a second SSH session open to the host the whole time.
3. Preview: `ansible-playbook playbooks/harden.yml -l podman01 --check --diff`
4. Apply to that one host, then open a **new** SSH session to confirm you can still get in.
5. Reboot it and check again (mount and sysctl changes only fully apply after a reboot).
6. Move on group by group: `-l k8s_nodes`, then `-l vps`.

After hardening the k8s nodes: `kubectl get nodes`, `cilium status`, and test pod-to-pod traffic.

## Do NOT target

- The Proxmox hosts themselves (thor/odin/loki): the cluster uses root SSH between nodes,
  which `ssh_hardening` disables.
- LXC containers: the kernel is shared with the host, so sysctl and mount changes fail.
- OPNsense: FreeBSD, not supported.
