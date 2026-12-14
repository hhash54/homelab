# Homelab

I’m building a small infrastructure lab to practice Linux administration, networking, virtualization, and Kubernetes. The first deployment target is an HTTP service that reports its health.

## Build log

| Milestone | How I checked it |
| --- | --- |
| Created a RHEL practice VM on Proxmox | Logged in to the VM over SSH. |
| Installed Ubuntu Server 24.04 LTS on a Dell OptiPlex 7070 | Booted the installed OS, applied updates, and confirmed SSH key authentication from a Mac. |
| Prepared an Ubuntu Server VM on Proxmox for the control plane | Reconnected over SSH after updates and a reboot. |
| Checked both machines before cluster installation | Each host returned four ping replies from its peer. Neither reported failed systemd units. |

[14 December 2026 · Node checks, results and commands](docs/2026-12-14-node-checks.md)

## Next milestone · First K3s cluster

Kubernetes is still in the planning stage. I chose K3s to get to the first workload quickly. I’ll revisit cluster setup with kubeadm for a deeper look at how the components fit together.

1. Choose a stable control-plane address and align the hostnames with the planned roles.
2. Review swap settings and recheck connectivity after network changes.
3. Install K3s and join the worker. Check that both nodes report `Ready` with `kubectl get nodes`.
4. Deploy the health service and verify that it responds over HTTP.

I’ll record the checks and results here as each milestone is completed. Later work includes automation, observability, backups, and recovery exercises.
