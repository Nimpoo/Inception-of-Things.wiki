# Introduction

**_Lightweight Kubernetes. Easy to install, half the memory, all in a binary of less than 100 MB._**

_Kubernetes is a10-letters word tylized as K8s. So something half as big as Kubernetes would be a 5-letter word stylized as K3s. There is no long form of K3s and no official pronunciation._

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

## 1.4 - Server and Agent

As we have seen, a `node` can be either a server or an agent.

- **Server node**: it's defined as a host running the `k3s server` command, with control-plane and datastore components managed by K3s.
- **Agent node**: it's defined as a host running the `k3s agent` command, without any datastore or control-plane components.

Both the server and the agent nodes run the `kubelet`, container runtime, and CNI.

On the [**Official Documentation of K3s - Architecture**](https://docs.k3s.io/architecture), you can find a beautiful schema illustrating the architecture of K3s:

![K3s Architecture](assets/k3s_architecture.svg)

# 2 - K8s V.S. K3s

It's important to understand the differences between K8s and K3s to choose the right solution for your needs.

## 2.1 - What is K8s ?

Kubernetes is an open-source system for **deploying and operating containers**. Clusters consist of a **centralized control plane** and multiple **worker Nodes**. The **control plane** is responsible for managing your containers and scheduling new instances onto **available Nodes**.

All Kubernetes clusters run a set of **core components** that fulfill these functions, including the **Kubernetes API server**, **controller manager**, and **scheduler**, as well as a database that stores cluster data and a container runtime that actually runs containers on your Nodes. These components can be packaged in different ways or even replaced by alternative options, depending on the use case that a particular distribution targets.

A vanilla distribution is maintained as part of the Kubernetes project, but this can be complex to set up and maintain: [**Kubeadm**](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/).

## 2.2 - What is K3s ?

K3s is a [**Cloud Native Computing Foundation**](https://www.cncf.io/) sandbox project now primarily maintained and supported by SUSE. It is generally considered production-ready and has gained a solid reputation as a production-grade lightweight Kubernetes distribution.

K3s is a certified distribution, meaning it’s verified as fully compatible with all standard Kubernetes features. You can write regular Kubernetes manifest files and deploy them to your cluster using standard tools such as Kubectl and `Helm` ([Official documentation of Helm](https://helm.sh/)). However, there are several differences between K3s and upstream Kubernetes and other distributions.

Unlike a standard Kubernetes install, K3s is packaged as a single binary available for the x86, ARM, and S390X compute architectures and less than 70MB to download. You can start a new cluster by simply running the binary on whichever machine you’re using — no extra dependencies are required. This makes K3s a great fit for resource-constrained IoT and edge computing scenarios, in addition to developer use on local workstations.

## 2.3 - The differences between K8s and K3s

1. **Design**:

K3s is designed to be lightweight and easy to install, making it suitable for resource-constrained environments. It removes some non-essential features from K8s to reduce complexity and resource usage.

2. **Resource requirements**

K3s is optimized for environments with limited resources; it requires less memory and CPU power. Due to its complexity and feature set K8s typically requires substantial resources, including memory, CPU, and storage.

3. **Components**

K8s has many **external dependencies**, such as `etcd` for data storage, and components like `kube-apiserver`, `kube-controller-manager`, and `kube-scheduler`, all running as separate services.

K3s **eliminates many non-essential components and uses a single binary**, making it easier and faster to deploy. It removes additional cloud provider dependencies and replaces `etcd` (the distributed key-value store used by K8s) with an embedded SQLite database by default, though it can be configured to use `etcd` if needed.

4. **Installation and Maintenance**

K3s’s **single-binary approach simplifies upgrades**, making it an attractive option for those looking for **minimal maintenance**. K8s, on the other hand, is known for a **more complex installation process that requires a series of steps and configurations, which can be challenging for beginners**.

Managed Kubernetes services can simplify K8s installation, but without them, the setup requires a deeper understanding of its components.

5. **Use Cases**

K8s is primarily **intended for large**, **enterprise-grade applications in production environments where high scalability**, **robustness**, and other advanced features are critical. K3s is **<ins>ideal</ins> for edge computing**, **development**, and **small deployments**. It’s commonly used in scenarios like running Kubernetes on IoT devices, at the network edge, or in local development.

In testing and local development environments, K3s is also useful for emulating Kubernetes using fewer resources, allowing developers to test Kubernetes functionality without needing a full-scale K8s setup.

6. **Security**

K8s was designed with **multi-tenant and enterprise-grade security requirements in mind**. It includes a wide range of security features such as <ins>Role-Based Access Control (RBAC), Network Policies, and extensive options for managing secrets and encryption</ins>.

Although K3s **supports RBAC and Network Policies**, it **omits some security features by default to minimize resource usage**. Though it supports `helm` charts and other Kubernetes-native security tools if necessary, **it’s generally optimized for single-tenant environments or edge deployments**, where the attack surface may be smaller.

|                  | Kubernetes (K8s)                | K3s                          |
|------------------|---------------------------------|------------------------------|
| Design           | Full-featured, enterprise-grade | Lightweight, edge and IoT-focused |
| Resources        | High resource demands           | Optimized for low-resource environments |
| Components       | Multi-component, uses etcd      | Single binary, SQLite default (etcd optional) |
| Installation     | Complex setup                   | Simple, single-binary installation |
| Use cases        | Large-scale production          | Edge, IoT, local dev, and small clusters |
| Security         | Advanced, multi-tenant          | Basic, single-tenant; manual hardening needed |
| Performance      | High scalability for extensive workloads | Efficient in limited environments, faster setup |
| Community support| Strong, with a vast community and tooling | Growing community, more limited tooling |

**To conclude, K8s and K3s serve different purposes and use cases.**

- K8s is the go-to choice for large-scale, enterprise-grade applications requiring extensive features and scalability.
- K3s is tailored for lightweight, resource-constrained environments, making it ideal for edge computing, IoT, and development scenarios.

Understanding these differences can help organizations choose the right Kubernetes solution for their specific needs.

For more information, you can refer to the source we used for this part: [**Spaceflit - K3s vs K8s**](https://spacelift.io/blog/k3s-vs-k8s).

---

For the next chapter, we will see concretely how to deploy applications on our K3s cluster.
