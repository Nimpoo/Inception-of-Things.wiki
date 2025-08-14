# Introduction

The **Container Orchestration** landscape has evolved significantly in recent years, with Kubernetes emerging as the de facto standard for managing containerized applications at scale. This chapter will explore the key concepts and components of Kubernetes, as well as its lightweight counterpart, K3s, and other related technologies.

# 1 - Kubernetes

The word "Kubernetes" originates from Greek, meaning helmsman or pilot. K8s as an abbreviation results from counting the eight letters between the "K" and the "s". Google open-sourced the Kubernetes project in 2014. 

Kubernetes is an open-source container orchestration platform designed to automate the deployment, scaling, and management of containerized applications. It provides a robust framework for managing clusters of hosts running Linux containers, allowing users to easily deploy and manage applications in a highly available and scalable manner. [The `Overview` of the official documentation](https://kubernetes.io/docs/concepts/overview/) describes extremely well the capabilities of Kubernetes.
> "_Containers are a good way to bundle and run your applications. In a production environment, you need to manage the containers that run the applications and ensure that there is no downtime. For example, if a container goes down, another container needs to start. Wouldn't it be easier if this behavior was handled by a system?<br><br> That's how Kubernetes comes to the rescue! Kubernetes provides you with a framework to run distributed systems resiliently. It takes care of scaling and failover for your application, provides deployment patterns, and more. For example: Kubernetes can easily manage a canary deployment for your system._". Go read the official documentation, it's a `S tier` documentation.

## 1.1 - Objects in Kubernetes

Kubernetes objects are persistent entities in the Kubernetes system. Kubernetes uses these entities to represent the state of your cluster. Learn about the Kubernetes object model and how to work with these objects. Again the [**Official Documentation of Kubernetes - Working with objects**](https://kubernetes.io/docs/concepts/overview/working-with-objects/) is very helpful. You provide the information to `kubectl` in a file known as **manifest**. It can be write int YAML or JSON format, exemple of a manifest for an **Object** called `Deployment`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  selector:
    matchLabels:
      app: nginx
  replicas: 2 # tells deployment to run 2 pods matching the template
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
```
<u>**An object in Kubernetes is a persistent entity that represents the desired state and configuration of resources within a cluster, such as deployments, services, or pods.**</u>

## 1.2 - Workloads Resources

A workload is an application running on Kubernetes. Whether your workload is a single component or several that work together, on Kubernetes you run it inside a set of pods. In Kubernetes, a Pod represents a set of running containers on your cluster.<br /><br />Kubernetes pods have a defined lifecycle. For example, once a pod is running in your **cluster** (we defined that later) then a critical fault on the **node** (same we defined that later) where that pod is running means that all the pods on that node fail. Kubernetes treats that level of failure as final: you would need to create a new Pod to recover, even if the node later becomes healthy.<br /><br />However, to make life considerably easier, you don't need to manage each Pod directly. Instead, you can use workload resources that manage a set of pods on your behalf. These resources configure controllers that make sure the right number of the right kind of pod are running, to match the state you specified.<br /><u>**In summary, workload resources in Kubernetes automate the management of pods, ensuring the desired state of your applications is maintained without manual intervention.**</u> [**Official Documentation of Kubernetes - Workloads Resources**](https://kubernetes.io/docs/concepts/workloads/)

![Workloads Resources](assets/workloads_resources.png)

## 1.3 - Controllers

<!-- TODO: Add content about controllers in Kubernetes -->

## 1.4 - Cluster Architecture

A Kubernetes cluster consists of a control plane plus a set of worker machines, called **nodes**, that run containerized applications. Every cluster needs at least one **worker node** in order to run **Pods**. The **worker node(s)** host the **Pods** that are the components of the application workload. <u>**The control plane**</u> manages the **worker nodes** and the **Pods** in the cluster. In production environments, the control plane usually runs across multiple computers and a cluster usually runs multiple **nodes**, providing fault-tolerance and high availability.<br /><u>**A cluster is a set of machines (nodes) running containerized applications, managed by a control plane that orchestrates workloads and resources for high availability and scalability.**</u> [Official Documentation of Kubernetes - Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/)

![cluster architecture](assets/cluster_architecture.png)

## 1.5 - Node / Worker Node

A worker node is a **physical or virtual machine** in a Kubernetes cluster that runs containerized applications. Each worker node hosts one or more **Pods**, and is managed by the **control plane**. Worker nodes communicate with the **control plane** to receive instructions and report on their status. Typically you have several nodes in a cluster; in a learning or resource-limited environment, you might have only one node. The **components** on a node include the kubelet, a container runtime, and the kube-proxy (we see later what is all these components) **_TODO: FINISH THIS PART_**

[Official Documentation of Kubernetes - Nodes](https://kubernetes.io/docs/concepts/architecture/nodes/)

## 1.6 - Node Components

**_TODO: FINISH THIS PART_**

[Official Documentation of Kubernetes - Node Components](https://kubernetes.io/docs/concepts/architecture/#node-components)

## 1.7 - Namespace

**_TODO: FINISH THIS PART_**

[Official Documentation of Kubernetes - Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)

## 1.8 - Pod

A Pod is the smallest deployable unit in Kubernetes, representing a single instance of a running process in your cluster. Pods can contain one or more containers, and they share the same network namespace, allowing them to communicate with each other easily. Pods are designed to run a single application or service, and they can be scaled up or down based on demand. They also provide a way to manage the lifecycle of containers, including starting, stopping, and restarting them as needed.<br /> <u>**_A Pod is similar to a set of containers with shared namespaces and shared filesystem volumes._**</u>

![Pod](assets/pod.svg)

Pods in a Kubernetes cluster are used in two main ways:
  - **Single-container Pods**: The **"one-container-per-Pod"** model is the most common Kubernetes use case. In this case, you can think of a Pod as a wrapper around a single container; Kubernetes manages Pods rather than managing the containers directly.
  - **Multi-container Pods**: A Pod can encapsulate an application composed of multiple co-located containers that are tightly coupled and need to share resources. These co-located containers form a single cohesive unit.
> Grouping multiple co-located and co-managed containers in a single Pod is a relatively advanced use case. You should use this pattern only in specific instances in which your containers are tightly coupled.

Exemple of a single-container Pod manifest which consists of a container running the image `nginx:1.14.2`: [**Official Documentation of Kubernetes - Pod**](https://kubernetes.io/docs/concepts/workloads/pods/)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80
```

[Very useful Documentation about Nodes and Pods: **Viewing Pods and Nodes**](https://kubernetes.io/docs/tutorials/kubernetes-basics/explore/explore-intro/)
