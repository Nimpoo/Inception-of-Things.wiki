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

We can also check if any namespace is created in our cluster:

```bash
$ sudo kubectl get namespaces
NAME              STATUS   AGE
default           Active   4m26s
kube-node-lease   Active   4m26s
kube-public       Active   4m26s
kube-system       Active   4m26s
$ 
```

We can see that 4 **initial namespaces** are created by default in our cluster:
- `default`: This is the default namespace in Kubernetes. If you don't specify a namespace when creating resources, they will be created in the default namespace, you can't delete this namespace for this reason.
- `kube-node-lease`: This namespace is used for the lease objects associated with each node in the cluster. It helps with node management and availability. You can delete this namespace, but it's not recommended as it is used by the Kubernetes control plane to manage node leases.
- `kube-public`: This namespace is used for resources that should be accessible to all users in the cluster. It is typically used for public resources like ConfigMaps or Secrets that need to be shared across namespaces. The public aspect of this namespace is only a convention, not an explicit rule.
- `kube-system`: This namespace is used for system components and resources that are managed by Kubernetes itself. It includes components like the `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, and other essential services required for the cluster to function properly. It runs several pods and services that are critical for the operation of the Kubernetes cluster:

```bash
$ sudo kubectl get pods -n kube-system -o wide
NAME                                      READY   STATUS      RESTARTS   AGE   IP          NODE                NOMINATED NODE   READINESS GATES
coredns-ccb96694c-hlwlk                   1/1     Running     0          10m   10.42.0.4   k3d-test-server-0   <none>           <none>
helm-install-traefik-crd-prp2b            0/1     Completed   0          10m   10.42.0.2   k3d-test-server-0   <none>           <none>
helm-install-traefik-jvkvz                0/1     Completed   1          10m   10.42.0.3   k3d-test-server-0   <none>           <none>
local-path-provisioner-5cf85fd84d-6zssp   1/1     Running     0          10m   10.42.0.5   k3d-test-server-0   <none>           <none>
metrics-server-5985cbc9d7-w4lmf           1/1     Running     0          10m   10.42.0.6   k3d-test-server-0   <none>           <none>
svclb-traefik-3055e73d-g2b85              2/2     Running     0          10m   10.42.0.7   k3d-test-server-0   <none>           <none>
traefik-5d45fc8cc9-99vvh                  1/1     Running     0          10m   10.42.0.8   k3d-test-server-0   <none>           <none>
$ 
```

> For more information about these namespaces, you can refer to the [**Official Documentation of Kubernetes about Namespaces**](https://kubernetes.io/fr/docs/concepts/overview/working-with-objects/namespaces/#namespaces-initiaux).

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

**CI/CD**, for "Continuous Integration and Continuous Delivery/Deployment", is a set of practices and principles that aim to automate and streamline the software development and delivery process. CI/CD is a crucial aspect of modern DevOps practices, enabling teams to deliver high-quality software quickly and reliably.

**CI/CD** is a way to develop and deliver software and applications more efficiently and reliably by automating the build, test, and deployment processes, it's possible to deliver new updates at any time as required, and not wait some months for a new release, and answer quickly to market demands or user feedback.

When someone talks about CI/CD, they often refer to the entire process of software development and delivery, which includes both **Continuous Integration (CI)**, **Continuous Delivery (CD)** AND **Continuous Deployment (CD)**. _(Yes, there are two meanings for CD)_

Let's break down this concept into several key components:

### 2.2.1 - Pipeline CI/CD

What we call a **Pipeline** CI/CD is a <ins>series of automated steps that take code from development to production</ins>. A typical CI/CD pipeline consists of several stages, including:

1. **Source Code Management**: The pipeline starts with a version control system (like Git) where developers commit their code changes. This serves as the single source of truth for the codebase.
2. **Build**: In this stage, the code is compiled, dependencies are resolved, and the application is built into an executable format. This may involve creating container images if the application is containerized.
3. **Test**: Automated tests are executed to validate the functionality, performance, and security of the application. This can include unit tests, integration tests, and end-to-end tests.
4. **Artifact Management**: The built artifacts (e.g., binaries, container images) are stored in an artifact repository for later use in the deployment stage.
5. **Deployment**: The application is deployed to various environments, such as staging and production. This stage may involve rolling updates, blue-green deployments, or canary releases to minimize downtime and ensure a smooth transition.
6. **Monitoring and Feedback**: Once the application is deployed, monitoring tools are used to track its performance and health. Feedback from users and monitoring systems is collected to identify any issues or areas for improvement.

This is the famous schema of a CI/CD pipeline that you can find in many articles about CI/CD.

![CI/CD Pipeline](assets/CICD_pipeline.png)

**The CI/CD pipeline is a processus with a series of automated steps that take code from development to production, ensuring that software is built, tested, and deployed in a consistent and reliable manner, this is the core of CI/CD.**

Links:
- https://www.fortinet.com/fr/resources/cyberglossary/ci-cd-pipeline
- https://www.civo.com/blog/the-role-of-the-ci-cd-pipeline-in-cloud-computing
- https://www.redhat.com/fr/topics/devops/what-is-ci-cd
- https://www.redhat.com/fr/topics/devops/what-cicd-pipeline

### 2.2.2 - Continuous Integration (CI)

**Continuous Integration (CI)** is a software development practice where developers frequently integrate their code changes into a shared repository, typically multiple times a day. Each integration is automatically verified by running automated tests and builds to detect errors and issues early in the development process.

The "CI" is an **automation process for developers that facilitates more frequent merging of code changes back to a shared branch, or “trunk”**. As these updates are made, automated testing steps are triggered to ensure the reliability of merged code changes. 

In modern application development, the goal is to have multiple developers working simultaneously on different features of the same app. However, if an organization is set up to merge all branching source code together on one day (known as “merge day”), the resulting work can be tedious, manual, and time-intensive.

that once a developer’s changes to an application are merged, those changes are validated by automatically building the application and running different levels of automated testing, typically unit and integration tests, to ensure the changes haven’t broken the app. This means testing everything from classes and function to the different modules that comprise the entire app. One of the benefits of CI is that if automated testing discovers a conflict between new and existing code, it is easier to fix those bugs quickly and often.

![Continuous Integration Workflow](assets/CI.png)

Links:
- https://www.redhat.com/en/topics/devops/what-is-ci-cd
- https://www.atlassian.com/fr/continuous-delivery/continuous-integration
- https://www.tierpoint.com/blog/benefits-of-continuous-integration/

### 2.2.3 - Continuous Delivery (CD)

**Continuous delivery** automates the release of validated code to a repository following the automation of builds and unit and integration testing in CI. So, in order to have an effective continuous delivery process, it’s important that CI is already built into your development pipeline.

In continuous delivery, **every stage—from the merger of code changes to the delivery of production-ready builds—involves test automation and code release automation**. At the end of that process, the operations team is able to swiftly deploy an app to production.

Continuous delivery usually means a developer’s changes to an application are automatically bug tested and uploaded to a repository (like GitHub or a container registry), where they can then be deployed to a live production environment by the operations team. <ins>It’s an answer to the problem of poor visibility and communication between dev and business teams</ins>. To that end, the purpose of continuous delivery is to **have a codebase that is always ready for deployment to a production environment, and ensure that it takes minimal effort to deploy new code**.

![Continuous Delivery Workflow](assets/CD.png)

Links:
- https://www.redhat.com/en/topics/devops/what-is-ci-cd
- - https://www.altexsoft.com/blog/continuous-delivery-and-integration-rapid-updates-by-automating-quality-assurance/

### 2.2.4 - Continuous Deployment (CD)

The final stage of a mature CI/CD pipeline is **continuous deployment**. <ins>Continuous deployment is an extension of continuous delivery</ins>, and can refer to automating the release of a developer’s changes from the repository to production, where it is usable by customers.

In practice, continuous deployment means that **a developer’s change to a cloud application could go live within minutes of writing it** (assuming it passes automated testing). This makes it <ins>much easier to continuously receive and incorporate user feedback</ins>. **Taken together, all of these connected CI/CD practices make the deployment process less risky, whereby it’s easier to release changes to apps in small pieces, rather than all at once**.

![Continuous Deployment Workflow](assets/CD_deployment.png)

Links:
- https://www.redhat.com/en/topics/devops/what-is-ci-cd
- https://www.redhat.com/en/topics/devops/what-is-continuous-delivery

### 2.2.5 - Differences between Continuous Delivery and Continuous Deployment

**Continuous Delivery** and **Continuous Deployment** are two related but distinct practices in the software development lifecycle that focus on automating the release process. While they share similarities, there are key differences between the two:
| Aspect                     | Continuous Delivery (CD)                                      | Continuous Deployment (CD)                                   |
|----------------------------|---------------------------------------------------------------|--------------------------------------------------------------|
| Definition                 | Continuous Delivery is the practice of automatically preparing code changes for release to a production environment. | Continuous Deployment is the practice of automatically deploying code changes to a production environment without manual intervention. |
| Deployment to Production   | In Continuous Delivery, code changes are automatically tested and prepared for deployment, but the actual deployment to production is a manual step that requires approval. | In Continuous Deployment, code changes that pass automated tests are automatically deployed to production without any manual approval. |
| Frequency                   | Code changes are prepared for release frequently, but the actual deployment to production may happen less frequently, depending on business needs and release schedules. | Code changes are deployed to production as soon as they pass automated tests, often multiple times a day. |
| Risk Management            | Continuous Delivery allows for more control over the deployment process, as manual approval is required before changes are released to production. This can help mitigate risks associated with deploying new code. | Continuous Deployment involves a higher level of automation, which can lead to faster releases but may also increase the risk of introducing bugs or issues into production if not properly managed. |
| Use Cases                  | Continuous Delivery is often used in environments where regulatory compliance or business requirements necessitate manual approval before deploying changes to production. | Continuous Deployment is commonly used in agile development environments where rapid iteration and frequent releases are prioritized. |

Links:
- https://www.redhat.com/en/topics/devops/what-is-continuous-delivery
- https://aws.amazon.com/devops/continuous-delivery/
- https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment

## 2.3 - Argo CD Overview

Here we are: **<ins>WHAT IS ARGO CD?</ins>**

Argo CD is a **declarative**, **GitOps continuous delivery tool** for Kubernetes. <ins>It allows you to manage your Kubernetes resources **USING GIT AS THE SINGLE SOURCE OF TRUTH**</ins>. With Argo CD, you can **define your application’s desired state in a Git repository**, and Argo CD will automatically ensure that your Kubernetes cluster matches that state.

Key features of Argo CD include:

- **Declarative GitOps**: Define your application’s desired state in Git, and let Argo CD handle the deployment and synchronization.
- **Automated Syncing**: Argo CD continuously monitors your Git repository and automatically syncs changes to your Kubernetes cluster.
- **Rollbacks and History**: Easily roll back to previous application versions and view the history of changes.
- **Multi-Cluster Support**: Manage applications across multiple Kubernetes clusters from a single Argo CD instance.

In summary, Argo CD simplifies the continuous delivery process for Kubernetes applications by leveraging GitOps principles, making it easier to manage and deploy applications in a declarative manner.

![Argo CD Architecture](assets/ArgoCD_architecture.png)

- **Argo CD is implemented as a Kubernetes controller that continuously monitors running applications and compares their current, live state against the desired target state (as specified in the Git repository).** If the live state deviates from the target state, Argo CD can automatically or manually apply the necessary changes to bring the live state back in line with the target state.

- A deployed application whose live state deviates from the target state is considered **`OutOfSync`**. An application whose live state matches the target state is considered **`Synced`**.

Here's the [**list of all features of Argo CD**](https://argo-cd.readthedocs.io/en/stable/#features).

## 2.4 - Using Argo CD

Argo CD can be a pretty ambiguous tool to use, because it has many ways to be used, but we will see the main ways to use it.

### 2.4.1 - Install Argo CD in your Kubernetes Cluster

FIRST, you need to install Argo CD in your Kubernetes cluster.

_What is that means?_

Argo CD is a Kubernetes-native application, which means it runs inside a Kubernetes cluster. To use Argo CD, you need to deploy it to your cluster first, [the cluster we deployed with K3d](https://github.com/Nimpoo/Inception-of-Things/wiki/V-%E2%80%90-ArgoCD,-CI-CD,-GitOps-Model#12---using-k3d).

All the following steps can be found in the [**Official Documentation of Argo CD - Getting Started**](https://argo-cd.readthedocs.io/en/stable/getting_started/#4-login-using-the-cli).

First, you need to create a namespace for Argo CD:

```bash
$ sudo kubectl create namespace argocd
namespace/argocd created
$ 
```

After that, `apply` the Argo CD installation manifests:

```bash
sudo kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

SECOND, install the Argo CD CLI `argocd` on your local machine. You can find the installation instructions for your operating system in the [**Official Documentation of Argo CD - Install the CLI**](https://argo-cd.readthedocs.io/en/stable/cli_installation/).

For me, I will install it on a Linux machine with the following command:

```bash
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64
```

**Argo CD CLI and Argo CD Server are two different things. The CLI is a command-line tool that you can use to interact with the Argo CD server, which is the main component of Argo CD that runs inside your Kubernetes cluster.**

### 2.4.2 - Access the Argo CD API Server and Argo CD CLI

Now, you have your Argo CD server running in your Kubernetes cluster, but you need to access it. You have several ways to access the Argo CD API server that you can find in the [**Official Documentation of Argo CD - Accessing the API Server**](https://argo-cd.readthedocs.io/en/stable/getting_started/#3-access-the-argo-cd-api-server). We will port-forward the Argo CD API server to access it.

```bash
sudo kubectl port-forward svc/argocd-server -n argocd 8080:443
```

> You need to wait a few seconds until the pod that runs the Argo CD API server is in the `Running` state. You can check the status of the pods in the `argocd` namespace with the following command:

```bash
$ sudo kubectl get pods -n argocd
NAME                                      READY   STATUS    RESTARTS   AGE
...
argocd-server-78484d9d9d-d2q56                      0/1     ContainerCreating   0          1s
...
$ 
```

And now you can access the Argo CD API server at `https://localhost:8080`. But before accessing it, you need to login with the Argo CD CLI, change the password of the `admin` user, delete the `secret` that store the auto-generated password and then access the Argo CD Web UI.

```bash
sudo argocd admin initial-password -n argocd
```

This command retrieves the initial password for the `admin` user in Argo CD. The password is stored in a Kubernetes secret named `argocd-initial-admin-secret` in the `argocd` namespace. The command extracts the password from the secret and displays it in the terminal.

Then, you can login with the Argo CD CLI:

```bash
$ sudo argocd login localhost:8080
WARNING: server certificate had error: tls: failed to verify certificate: x509: certificate signed by unknown authority. Proceed insecurely (y/n)? y
Username: admin
Password: 
'admin:login' logged in successfully
Context 'localhost:8080' updated
$ 
```

You can now change the password of the `admin` user:

```bash
$ sudo argocd account update-password
Current password: 
New password:
Confirm new password:
Password updated
Context 'localhost:8080' updated
$ 
```

And finally, you can delete the `secret` that store the auto-generated password:

```bash
$ sudo kubectl delete secret -n argocd argocd-initial-admin-secret
secret "argocd-initial-admin-secret" deleted from argocd namespace
$ 
```

You can add the context of your cluster to the Argo CD CLI:

```bash
$ sudo argocd cluster add <context-name>
WARNING: This will create a service account `argocd-manager` on the cluster referenced by context `k3d-p3-cluster` with full cluster level privileges. Do you want to continue [y/N]? y
{"level":"info","msg":"ServiceAccount \"argocd-manager\" already exists in namespace \"kube-system\"","time":"2025-10-03T15:22:07+02:00"}
{"level":"info","msg":"ClusterRole \"argocd-manager-role\" updated","time":"2025-10-03T15:22:07+02:00"}
{"level":"info","msg":"ClusterRoleBinding \"argocd-manager-role-binding\" updated","time":"2025-10-03T15:22:07+02:00"}
{"level":"info","msg":"Using existing bearer token secret \"argocd-manager-long-lived-token\" for ServiceAccount \"argocd-manager\"","time":"2025-10-03T15:22:07+02:00"}
Cluster 'https://172.18.0.2:6443' added
$ 
```

_Why do we need to add the context of our cluster to the Argo CD CLI?_

Argo CD needs to communicate with your Kubernetes cluster to deploy and manage applications. By adding the context of your cluster to the Argo CD CLI, you are allowing Argo CD to authenticate and interact with your cluster using the credentials and configuration specified in that context.

### WARNING

If you have an error like this after the 4 `INFO` logs:

```bash
{"level":"fatal","msg":"rpc error: code = Unknown desc = error getting server version: failed to get server version: Get \"https://0.0.0.0:36199/version?timeout=32s\": dial tcp 0.0.0.0:36199: connect: connection refused","time":"2025-10-03T15:20:06+02:00"}
```

It's because, in your `config` file of `kubectl`, the `server` of your cluster has the wrong IP address. You can check the config file with the following command:

```bash
$ sudo kubectl config view
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: DATA+OMITTED
    server: https://0.0.0.0:36199 # <- Here is the problem
  name: k3d-p3-cluster
contexts:
- context:
...
$ 
```

You can edit this file, it's generally located at `~/.kube/config` (but in my case, it was located at `/root/.kube/config` because I used `sudo` for all the commands). You need to change the `server` IP address to the correct one, you can find it with the following command:

```bash
$ sudo kubectl cluster-info
Kubernetes control plane is running at https://172.18.0.2:6443
CoreDNS is running at https://172.18.0.2:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
Metrics-server is running at https://172.18.0.2:6443/api/v1/namespaces/kube-system/services/https:metrics-server:https/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
$ 
```

Or you can display all the endpoints of the clusters running:

```bash
$ sudo kubectl get endpoints
NAME         ENDPOINTS         AGE
kubernetes   172.18.0.2:6443   3h34m
$ 
```

> For resolving this issue, I found this issue on GitHub: https://github.com/argoproj/argo-cd/issues/4204#issuecomment-1040210354

And after all that, you can go to the Argo CD Web UI at `https://localhost:8080` and login with the `admin` user and the password you set earlier.<br /><br />

#### **IMPORTANT EDIT**
You're not supposed to add the context of your cluster to the Argo CD CLI if your Argo CD server is running in the same cluster. You can skip this step if it's the case, we will see that in the next section.

## 2.5 - Looking around Argo CD

__The commands that shows information with `argocd` CLI can also be found in the dashboard of Argo CD Web UI directly.__

- If we list the cluster that Argo CD knows about:
```bash
$ sudo argocd cluster list
SERVER                          NAME        VERSION  STATUS   MESSAGE                                                  PROJECT
https://kubernetes.default.svc  in-cluster           Unknown  Cluster has no applications and is not being monitored.
$ 
```
The cluster `https://kubernetes.default.svc` with the name `in-cluster` is the cluster where Argo CD is running. This is the default behavior of Argo CD when it's installed in a Kubernetes cluster, it automatically adds the cluster where it's running as a managed cluster, and you cannot remove it. And it's absolutely not necessary to add the context of your cluster to the Argo CD CLI if your Argo CD server is running in the same cluster, because Argo CD already knows about this cluster. We showed how we add a new context to Argo CD CLI in the previous section, but it's not necessary in this case.

If you already added the context of your cluster to the Argo CD CLI, you can see that there are now 2 clusters listed:

```bash
$ sudo argocd cluster list
SERVER                          NAME        VERSION  STATUS   MESSAGE                                                  PROJECT
https://kubernetes.default.svc  in-cluster           Unknown  Cluster has no applications and is not being monitored.
https://172.18.0.2:6443          k3d-p3-cluster  v1.21.5  Unknown  Cluster has no applications and is not being monitored.
$ 
```

And if you want to remove the added cluster, you can use the following command:

```bash
$ sudo argocd cluster rm https://172.18.0.2:6443
Cluster 'k3d-p3-cluster' removed
{"level":"info","msg":"ClusterRoleBinding \"argocd-manager-role-binding\" deleted","time":"2025-10-20T12:39:17+02:00"}
{"level":"info","msg":"ClusterRole \"argocd-manager-role\" deleted","time":"2025-10-20T12:39:17+02:00"}
{"level":"info","msg":"ServiceAccount \"argocd-manager\" deleted","time":"2025-10-20T12:39:17+02:00"}
$ 
```

You can use the name or the server URL to remove the cluster.

- If we list the applications that Argo CD manages:
```bash
$ sudo argocd app list
NAME  CLUSTER  NAMESPACE  PROJECT  STATUS  HEALTH  SYNCPOLICY  CONDITIONS  REPO  PATH  TARGET
$ 
```
No application is created yet, so the list is empty.

More information about `in-cluster` in the [**Official Documentation of Argo CD**](https://argo-cd.readthedocs.io/en/stable/operator-manual/upgrading/2.14-3.0/#using-clusterinclusterenabled-false).

- If we list the accounts that Argo CD knows about:
```bash
$ sudo argocd account list
NAME   ENABLED  CAPABILITIES
admin  true     login
$ 
```
Only the `admin` account is created by default.

- If we list the projects that Argo CD manages:
```bash
$ sudo argocd proj list
NAME     DESCRIPTION  DESTINATIONS  SOURCES  CLUSTER-RESOURCE-WHITELIST  NAMESPACE-RESOURCE-BLACKLIST  SIGNATURE-KEYS  ORPHANED-RESOURCES  DESTINATION-SERVICE-ACCOUNTS
default               *,*           *        */*                         <none>                        <none>          disabled            <none>
$ 
```
Only the `default` project is created by default.

_What is a `project` in Argo CD?_

The documentation says (it cannot be better explained than that):
> Projects provide a logical grouping of applications, which is useful when Argo CD is used by multiple teams. Projects provide the following features:<br />- restrict what may be deployed (trusted Git source repositories)<br />- restrict where apps may be deployed to (destination clusters and namespaces)<br />- restrict what kinds of objects may or may not be deployed (e.g. RBAC, CRDs, DaemonSets, NetworkPolicy etc...)<br />- defining project roles to provide application RBAC (bound to OIDC groups and/or JWT tokens)

So projects are a way to group applications and define policies for them, you can found the [**Official Documentation of Argo CD about Projects**](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/).

_And what is this `default` project?_

The `default` project is the default project that is created when you install Argo CD. It has no restrictions, which means that applications can be deployed to any cluster and namespace, and can use any Git source repository. It's **recommended** to create your own projects with specific restrictions for your applications, and not use the `default` project for production applications.

This project is useful for testing and learning purposes, but it's not recommended to use it in production environments. You can modify it, but cannot delete it.

You can remove all the permissions of the `default` project to make it more secure, more information in the [**Official Documentation of Argo CD about Project - The Default Project**](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/#the-default-project).

# 3 - Time to Deploy an Application with Argo CD

It's time to do something concrete with Argo CD. We will deploy a simple application to our Kubernetes cluster using Argo CD, using our own Git repository that contains the manifests of the application, and our own container image stored in Docker Hub.

## 3.1 - Prepare the Docker Image

First, we need to create a simple application and build a Docker image for it. For this example, we will create an image that runs Doom. We use that image: https://hub.docker.com/r/kasmweb/doom

For the `Dockerfile`, we hasn't done anything special, we just used the `kasmweb/doom` image from Docker Hub:

```Dockerfile
FROM kasmweb/doom:latest
```

Okay, now we will build 2 version of this image: `v1` and `v2` as tags.

For the `v1` version, we will run a container that runs Doom with the default configuration with the tag `v0`, you will understand later.

```bash
sudo docker build -t nimpo/doom:v0 .
```

And now, we will run the container:

```bash
sudo docker run --rm -it --shm-size=512m -p 6901:6901 -e VNC_PW=password nimpo/iot-doom:v0
```

After that, you can access the Doom application at `https://localhost:6901` with the user `kasm_user` password `password` when the server is ready.

**The fun part**: Play docker and save the game, with a name that can be recognized later, for example `v1`.

After that, you can stop the container (by `sudo docker stop <container_id>` or by `CTRL+C`), and commit the changes to a new image with the tag `v1`:

```bash
sudo docker commit <container_id> nimpo/doom:v1
```
Now, you have the `v1` version of the image that contains the saved game.


Finally, push the image to Docker Hub:

```bash
sudo docker push nimpo/doom:v1
```
Now, you have the `v1` version of the image that contains the saved game.


Relaunch a container with the `v1` image to verify that the saved game is present:

```bash
sudo docker run --rm -it --shm-size=512m -p 6901:6901 -e VNC_PW=password nimpo/iot-doom:v1
```

If all is good, we can create the `v2` version of the image with another saved game.
Relaunch a container with the `v0` image again to create the `v2` version:

```bash
sudo docker run --rm -it --shm-size=512m -p 6901:6901 -e VNC_PW=password nimpo/iot-doom:v0
```

Play docker and save the game with the name `v2`, then stop the container and commit the changes to a new image with the tag `v2`:

```bash
sudo docker commit <container_id> nimpo/doom:v2
```

Finally, push the image to Docker Hub:

```bash
sudo docker push nimpo/doom:v2
```

Now, you have the `v2` version of the image that contains the second saved game.

**<ins>And you have 2 versions of the image of your application that you can deploy with Argo CD</ins>**.

Now that we have our Docker images pushed to Docker Hub, we can create an Argo CD application to deploy them. We can go to the next step, to Argo CD.

## 3.2 - Create an Argo CD Application

<!-- TODO: CONTINUER LA DOC POUR LA CREATION D'UNE APP ICI UNE FOIS REUSSI -->

> Okay so, I realized I forgor to finish this part of the documentation... I will do it later... maybe... We had finished the project 1 and half months ago since today (the date of this commit). By having the idea to write a `README.md` today, I wanted to check if if the doc was finished, even if was 100% SURE it was finished, but I wanted to check despite everything... So okay, I deleted my VM (where I did the project) with everything in it and I have la mega flemme to re-create a VM and re-install and re-configure everything in it. Just for being okay with myself, follow these final steps to create an Argo CD application that deploys the Doom application we created earlier.<br /><br />
> First, create a Git repository that contains the manifests of the application. You can use your `deployment.yaml` and push it to the separate repository.<br /><br />
> Then, create an Argo CD application that points to this Git repository and deploys the application to your Kubernetes cluster. You can use the Argo CD Web UI or the Argo CD CLI to create the application (use the GUI it's easier).<br /><br />
> After that, you can sync the application to deploy it to your cluster. You can use the Argo CD Web UI or the Argo CD CLI to sync the application.<br /><br />
> Finally, you can verify that the application is running in your cluster by checking the pods and services in the `default` namespace (or the namespace you deployed the application to). And everything will be okay.<br /><br />
> Hoping it's clear enough... The official documentation of Argo CD will be your best friend. See you!
