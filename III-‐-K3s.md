# Introduction

**_Lightweight Kubernetes. Easy to install, half the memory, all in a binary of less than 100 MB._**

K3s is a lightweight, certified Kubernetes distribution designed for resource-constrained environments and edge computing. It simplifies the deployment and management of Kubernetes clusters by reducing the complexity and resource requirements typically associated with standard Kubernetes installations. K3s is particularly well-suited for IoT devices, edge locations, and development environments where a full-fledged Kubernetes cluster may be overkill.

K3s was originally developed by Rancher Labs and has since become a popular choice for users looking to leverage Kubernetes in a more lightweight and efficient manner.

In summary, K3s is a lightweight and efficient Kubernetes distribution that simplifies the deployment and management of Kubernetes clusters, making it an ideal choice for resource-constrained environments and edge computing use cases.

# 1 - Installation

You have several methods to install K3s, you can run the script provides by K3s here : https://get.k3s.io/. You can pass arguments with environment variables.

But here, we are interested in **TWO** specific methods of installation.

## 1.1 - Controller Mode (Single-Node - `The Master Node`)

As we have seen before, on the [documentation of **Kubernetes**](https://github.com/Nimpoo/Inception-of-Things.wiki/II-‐-Containers-Orchestration:-Kubernetes), we need a `cluster`. By installing K3s in controller mode, we can create a single-node cluster that acts as both the control plane and the worker node.

We can simply run this simple command for installing K3s in controller mode:

```bash
curl -sfL https://get.k3s.io | sh -
```

After running this command:

1. The K3s service will be configured to automatically restart after node reboots or if the process crashes or is killed
2. Additional utilities will be installed, including `kubectl`, `crictl`, `ctr`, `k3s-killall.sh`, and `k3s-uninstall.sh`
3. A `kubeconfig` file will be written to `/etc/rancher/k3s/k3s.yaml` and the `kubectl` installed by K3s will automatically use it

**A single-node server installation is a fully-functional Kubernetes cluster**, including all the datastore, control-plane, kubelet, and container runtime components necessary to host workload pods.

## 1.2 - Agent Mode (additional Agent Node - `The Worker Node`)

In a multi-node K3s cluster, you can add additional agent nodes to the existing controller node. These agent nodes will join the cluster and be managed by the control plane running on the controller node.

To install K3s in agent mode, you need to run the installation script on the additional node(s) with the `K3S_URL` and `K3S_TOKEN` environment variables set to point to the controller node. This allows the agent node to join the existing cluster.

```bash
curl -sfL https://get.k3s.io | K3S_URL=https://<controller-node-ip>:6443 K3S_TOKEN=<node-token> sh -
```

> K3s uses the `6443` port for the API server, [**Official documentation of K3s - Requirements: Networking**](https://docs.k3s.io/installation/requirements#networking)

Replace `<controller-node-ip>` with the IP address of the controller node and `<node-token>` with the token obtained from the controller node (usually found in `/var/lib/rancher/k3s/server/node-token`).

After running this command, the agent node will join the cluster and be ready to run workloads.

## 1.3 - How to make communicate these 2 VM for copy the `node-token`

Vagrant can creates a **`synced_folder` from HOST to GUESTS**. With that, the controller can copy the `node-token` on this `synced_folder`, and the agent waits until the file is available to read it, and read it

For making a `synced_folder`, you need to add the following configuration to your `Vagrantfile`:

```ruby
Vagrant.configure("2") do |config|
  config.vm.synced_folder "./shared", "/vagrant/shared"
end
```

You can specify the `file system` type and the version of it

```ruby
Vagrant.configure("2") do |config|
  config.vm.synced_folder "./shared", "/vagrant/shared", type: "nfs", nfs_version: 4
end
```
[**Official documentation of Vagrant - Synced Folders**](https://developer.hashicorp.com/vagrant/docs/synced-folders/basic_usage)

> If you have followed the wiki until now, you should have finished the part 1 `p1` 🎉 !


