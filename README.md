# K3s Cluster with Vagrant

This project creates a local Kubernetes cluster using **Vagrant** and **VirtualBox**, and installs **K3s** on it.

The cluster includes:

- `k3s-server` as the control plane node
- `k3s-agent-1` as the first worker node
- `k3s-agent-2` as the second worker node

## Prerequisites

Make sure the following tools are installed on your system before starting:

- [Vagrant](https://developer.hashicorp.com/vagrant)
- [VirtualBox](https://www.virtualbox.org/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/) (optional, for managing the cluster from the host)

## Cluster Configuration

- **Base box:** `ubuntu/jammy64`
- **Memory per VM:** `4096 MB`
- **CPU per VM:** `4 vCPUs`

### Private Network IPs

- `k3s-server` → `192.168.56.10`
- `k3s-agent-1` → `192.168.56.11`
- `k3s-agent-2` → `192.168.56.12`

## Usage

Start the cluster with:
```bash
vagrant up
