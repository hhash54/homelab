# Preparing two Ubuntu hosts for K3s

**14 December 2026** · Both hosts passed the SSH and basic connectivity checks. K3s has yet to be installed.

## What I checked

Before creating the VM, I reviewed memory, guest allocations, available storage and network bridges in Proxmox. I then checked the VM configuration and, after boot, compared the resources visible inside Ubuntu with the allocation. The host inventory predates the VM, so I’ll check available capacity again before adding guests.

I used SSH key authentication from a Mac to reach both machines. The hardware model helped confirm which machine was the physical worker because its original hostname suggested a control-plane role.

| Check | Planned control plane | Planned worker |
| --- | --- | --- |
| Environment | Proxmox VM | Bare-metal Dell OptiPlex 7070 |
| Operating system | Ubuntu Server 24.04 LTS | Ubuntu Server 24.04 LTS |
| Root filesystem space available | 21 GiB | 87 GiB |
| Failed systemd units | 0 | 0 |
| Ping to the other host | 4/4 replies | 4/4 replies |

The root filesystem figures measure usable space on the mounted filesystem. The virtual disk and the physical SSD both have more total capacity. The ping results show that each host could reach the other during this short test. Kubernetes API access and pod networking still need separate tests.

## Repeat the checks

On each Ubuntu host, confirm identity, resources, service health and routing. Keep the raw output local.

```sh
hostname
cat /sys/class/dmi/id/product_name
grep PRETTY_NAME /etc/os-release
lscpu
free -h
swapon --show
lsblk -d -e 7 -o NAME,TYPE,SIZE,MODEL
df -h /
systemctl is-system-running
systemctl --failed --no-pager
ip -br addr show scope global
ip route show default
```

Run this once in each direction, supplying the other host’s current address.

```sh
read -r -p "Peer address: " peer
ping -c 4 -W 2 "$peer"
```

## Before installation

- Choose a stable address or resolvable name for the control plane. Both machines currently use DHCP.
- Align the node names with their roles and review the swap configuration on each machine.
- After installation, check that both nodes report `Ready`, then deploy the first HTTP service and test its health endpoint.

## Hostnames

After assigning names that match the planned roles, I verified each host with `hostnamectl --static`, `hostname -f` and `getent hosts 127.0.1.1`. The control-plane VM reported `k8s-cp-01` and the worker reported `k8s-worker-01`. Local hostname resolution matched on both machines. K3s has not yet been installed.
