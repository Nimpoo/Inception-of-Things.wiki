# Introduction

*Argo CD is a declarative, GitOps continuous delivery tool for Kubernetes.*

Argo CD is an indispensable tool for modern DevOps practices, enabling teams to manage and deploy applications in a Kubernetes environment efficiently. By leveraging the **<ins>GitOps model</ins>**, Argo CD allows developers to define the **<ins>desired state</ins>** of their applications in **Git repositories**, which serves as the single **<ins>source of truth</ins>**. This approach not only enhances collaboration but also ensures that deployments are consistent and reproducible. With Argo CD, teams can automate the deployment process, monitor application health, and roll back changes seamlessly, making it a powerful tool for **<ins>continuous integration and continuous delivery (CI/CD)</ins>** in Kubernetes ecosystems.

[**Official Documentation of Argo CD**](https://argo-cd.readthedocs.io/en/stable/)

# 1 - K3d

First at all, before knowing Argo CD, we need to have a Kubernetes cluster. For this time, we will use K3d, a lightweight wrapper to run K3s (Rancher Lab's minimal Kubernetes distribution) in Docker.

## 1.1 - What is K3d?

According to the [official documentation of K3d](https://k3d.io/stable/): *k3d is a lightweight wrapper to run k3s (Rancher Lab’s minimal Kubernetes distribution) in docker*.

But, what it's mean, a "**lightweight wrapper to run k3s in docker**"?

K3d is a tool that simplifies the process of setting up and managing a k3s cluster by providing an easy-to-use command-line interface. "wrapper" here means that k3d acts as an intermediary layer that abstracts away the complexities of directly managing k3s and Docker, K3d contains **K3s** inside Docker containers, making it easier to deploy and manage Kubernetes clusters.

## 1.2 - Using K3d

For creating a cluster with K3d, you can use the following command:

```bash
$ sudo k3d cluster create --agent 1 test
INFO[0000] Prep: Network                                
INFO[0000] Created network 'k3d-test'                   
INFO[0000] Created image volume k3d-test-images         
INFO[0000] Starting new tools node...                   
INFO[0000] Starting node 'k3d-test-tools'               
INFO[0001] Creating node 'k3d-test-server-0'            
INFO[0001] Creating node 'k3d-test-agent-0'             
INFO[0001] Creating LoadBalancer 'k3d-test-serverlb'    
INFO[0001] Using the k3d-tools node to gather environment information 
INFO[0002] HostIP: using network gateway 172.18.0.1 address 
INFO[0002] Starting cluster 'test'                      
INFO[0002] Starting servers...                          
INFO[0002] Starting node 'k3d-test-server-0'            
INFO[0005] Starting agents...                           
INFO[0005] Starting node 'k3d-test-agent-0'             
INFO[0008] Starting helpers...                          
INFO[0008] Starting node 'k3d-test-serverlb'            
INFO[0014] Injecting records for hostAliases (incl. host.k3d.internal) and for 3 network members into CoreDNS configmap... 
INFO[0016] Cluster 'test' created successfully!         
INFO[0016] You can now use it like this:                
kubectl cluster-info
$ 
```

We can execute the following command to check if our cluster is running:

```bash
$ sudo kubectl cluster-info
Kubernetes control plane is running at https://0.0.0.0:36955
CoreDNS is running at https://0.0.0.0:36955/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
Metrics-server is running at https://0.0.0.0:36955/api/v1/namespaces/kube-system/services/https:metrics-server:https/proxy
$ 
```

**A cluster is running!**

- `Kubernetes control plane`: This line indicates the URL where the Kubernetes control plane (API server) is accessible. The control plane is responsible for managing the overall state of the cluster, including scheduling workloads, maintaining desired states, and handling API requests. [Official Definition of `control plane`](https://kubernetes.io/docs/reference/glossary/?all=true#term-control-plane) (This Glossary is really useful to understand Kubernetes concepts.)
- `CoreDNS`: This line indicates the URL where the CoreDNS service is running within the cluster. CoreDNS is a DNS server that provides name resolution services for the cluster, allowing pods and services to communicate with each other using DNS names. [Official Documentation of Kubernetes about CoreDNS](https://kubernetes.io/docs/tasks/administer-cluster/coredns/)
- `Metrics-server`: This line indicates the URL where the Metrics Server is running within the cluster. The Metrics Server is a cluster-wide aggregator of resource usage data, such as CPU and memory usage, for pods and nodes. It collects metrics from the kubelet on each node and makes them available through the Kubernetes API. [Official Documentation of Kubernetes about Metrics Server](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/#metrics-server)

These 3 lines indicate that the Kubernetes cluster is up and running, and the control plane, CoreDNS, and Metrics Server are all operational.

We can even check if a cluster is running with K3d:

```bash
$ sudo k3d cluster ls
NAME   SERVERS   AGENTS   LOADBALANCER
test   1/1       1/1      true
$ 
```

We can also check the Docker containers that K3d has created for our cluster:

```bash
$ sudo docker ps
CONTAINER ID   IMAGE                            COMMAND                  CREATED          STATUS          PORTS                             NAMES
3136c8275d52   ghcr.io/k3d-io/k3d-proxy:5.8.3   "/bin/sh -c nginx-pr…"   11 minutes ago   Up 11 minutes   80/tcp, 0.0.0.0:36955->6443/tcp   k3d-test-serverlb
fe16623afc1c   rancher/k3s:v1.31.5-k3s1         "/bin/k3d-entrypoint…"   11 minutes ago   Up 11 minutes                                     k3d-test-agent-0
2eb4607881a6   rancher/k3s:v1.31.5-k3s1         "/bin/k3d-entrypoint…"   11 minutes ago   Up 11 minutes                                     k3d-test-server-0
$ 
```

*Hey ! We have 3 containers running?!*

Yes, K3d has created 3 containers for our cluster:
- `k3d-test-serverlb`: This container is the load balancer for the Kubernetes API server. It listens on port 6443 and forwards requests to the server nodes in the cluster. The load balancer ensures high availability and distributes incoming traffic across multiple server nodes.
- `k3d-test-server-0`: This container is the first server node in the Kubernetes cluster. It runs the control plane components, including the API server, scheduler, and controller manager. The server node is responsible for managing the overall state of the cluster and handling API requests.
- `k3d-test-agent-0`: This container is the first agent node in the Kubernetes cluster. It runs the kubelet and kube-proxy components, which are responsible for managing the lifecycle of pods and services on the node. The agent node is where the actual workloads (pods) are scheduled and run.

You can see the number of nodes in the cluster:

```bash
$ sudo k3d node ls
NAME                ROLE           CLUSTER   STATUS
k3d-test-agent-0    agent          test      running
k3d-test-server-0   server         test      running
k3d-test-serverlb   loadbalancer   test      running
$ 
```

If you only want the server node, you can create a cluster with the following command:

```bash
$ sudo k3d cluster create --no-lb --agents 0 test
```

**<ins>So K3d create a cluster, and create containers for each Node in the cluster: 1 container = 1 Node. Each container runs a lightweight version of Kubernetes (k3s) and is isolated from the host system and other containers.</ins>**
K3d is used for create a local Kubernetes cluster for development and testing purposes, and using K3s. It's perfect for learning and experimenting with Kubernetes without the overhead of setting up a full-fledged cluster.

# 2 - Argo CD

*Application definitions, configurations, and environments should be declarative and version controlled. Application deployment and lifecycle management should be automated, auditable, and easy to understand.*

This is the main idea of **GitOps**. Before seeing Argo CD, we need to understand the GitOps model and the CI/CD concept.

## 2.1 - GitOps Model

**GitOps**, for "Git Operations", is a modern approach to managing and deploying applications and infrastructure using Git as the **"<ins>SINGLE SOURCE OF TRUTH</ins>"**. It combines the principles of DevOps with the power of Git version control to streamline the deployment process, enhance collaboration, and improve the overall reliability of software delivery.

It consists of an infrastructure defined as code and operational processes that **<ins>rely on Git as the version control system</ins>**. Git is the main mecanism for managing and tracking changes to the infrastructure and application configurations.

GitOps ensures that a system's cloud infrastructure is **immediately reproducible** from the state of a Git repository. **<ins>Pull requests</ins>** modify that state; once approved and merged, they **automatically reconfigure and synchronize the live infrastructure to align with the repository. <ins>This real-time pull-request–driven reconciliation loop is the essence of GitOps</ins>**.

The main difference between the GitOps model and the old way of managing infrastructure is that in GitOps, the desired state of the system is stored in a Git repository, it's **DECLARATIVE**, and any changes to the system are made by modifying the repository. This means that all changes are **<ins>tracked, versioned, and auditable</ins>**, providing a clear history of who made what changes and when. Before the GitOps model, infrastructure was often managed manually or through **IMPERATIVE** scripts, which could lead to inconsistencies, errors and non-reproducible environments.

A corrected GitOps model instance has the following characteristics:
- **Declarative Descriptions**: The desired state of the system is described declaratively using configuration files stored in a Git repository. This includes infrastructure definitions, application configurations, and deployment manifests. *For example, using YAML or JSON files to define Kubernetes resources.*

- **Version Control**: All configuration files are stored in a **Git** repository, providing version control and a history of changes. This allows teams to track modifications, revert to previous states, and collaborate effectively. **BitBucket**, **GitHub**, and **GitLab** are popular platforms for hosting Git repositories.

- **Pull Requests**: Changes to the desired state are made through pull requests (or merge requests). Team members can propose changes, review them, and discuss them before merging them into the main branch. This process ensures that changes are reviewed and approved before being applied to the live system. The pull request is really important in the GitOps model, because it's the main mecanism for making changes to the system, and it's the way to ensure that changes are reviewed and approved before being applied to the live system, for *Agile* teams.

- **Automated Reconciliation**: A GitOps operator or controller continuously monitors the Git repository for changes and automatically reconciles the live system to match the desired state defined in the repository. This ensures that the live system is always in sync with the declared configuration. Tools like **Argo CD**, **Flux**, and **Jenkins X** are popular choices for implementing GitOps.

- **Observability and Monitoring**: GitOps emphasizes the importance of observability and monitoring to ensure that the system is functioning as expected. This includes monitoring the health of applications, infrastructure, and the GitOps processes themselves. Tools like **Prometheus**, **Grafana**, and **ELK Stack** are commonly used for monitoring and logging.

*Example of GitOps Workflow*:

1. A developer wants to **make a change to the infrastructure or application configuration**.
2. They create a new branch in the Git repository and make the necessary changes to the configuration files (the conf file can be a **Helm Chart** for example, we will see that later).
3. They **create a pull request** to propose the changes and request a review from their team.
4. Team members review the changes, provide feedback, and **approve the pull request**. It can result in **creating a new container image if necessary and pushing it to a container registry**, for example.
5. Once approved, the **pull request is merged into the main branch of the repository**.
6. The **GitOps operator detects the changes in the repository and automatically applies them to the live system, ensuring that the desired state is achieved**. For example, the operator redeploys the application with the new image pushed in the registry, and updates the Kubernetes resources if necessary.
7. The system is continuously monitored to ensure that it is functioning as expected, and any issues are addressed promptly.

![GitOps Workflow](assets/gitops.png)

To conclude with the GitOps model, it provides a modern and efficient way to manage and deploy applications and infrastructure by leveraging **<ins>Git as the single source of truth</ins>**. By adopting GitOps practices, teams can improve collaboration, enhance reliability, and streamline the software delivery process. **<ins>Continuous integration and continuous delivery (CI/CD) tools</ins>** like Argo CD play a crucial role in implementing GitOps by automating the deployment and reconciliation processes.

Links used for this section:
- https://www.gitops.tech/
- https://www.atlassian.com/fr/git/tutorials/gitops
- https://www.redhat.com/fr/topics/devops/what-is-gitops
- https://about.gitlab.com/fr-fr/topics/gitops/

It's time to see what is CI/CD.

## 2.2 - CI/CD Concept


