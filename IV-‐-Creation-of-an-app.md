# Introduction

After creating a `cluster`, we can do all what we want using **Objects** and the `kubectl` command line tool to manage them. The **Kubernetes API** is the core of Kubernetes, and everything you do with `kubectl` is a request to the API.

The ` kubectl` is THE tool to manage your cluster, you deploy Objects, you inspect them, you delete them, and so on. It is a very powerful tool, and you will use it a lot.

# 1 - Creation of the Deployment Object

Let's create 3 applications: **3 instances of differentes app running on a Pod, in our Node, inside our Cluster**.

For starting, we stay focused on only one app. And for this, we will create a **Deployment** Object.

## 1.1 - What is a Deployment?

You can go to the [**Official Documentation of Kubernetes - Deployments**](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) or/and read the [**condensed documentation we made**](https://github.com/Nimpoo/Inception-of-Things/wiki/II-%E2%80%90-Containers-Orchestration:-Kubernetes#21---deployment) for more information.

For beginning, a **Deployment** is an Object that manages a set of identical Pods. It ensures that the desired number of Pods are running and available at all times. If a Pod fails or is deleted, the Deployment will automatically create a new one to replace it.

On the [**Official Documentation of Kubernetes - Deployments**](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), this is what exemple is given:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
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

Let's cut this strange file:

- `apiVersion: apps/v1`: This specifies the version of the Kubernetes API that you are using to create this object. In this case, we are using the `apps/v1` version, which is the latest stable version for Deployments.
- `kind: Deployment`: This specifies the type of object you are creating. In this case, we are creating a Deployment.
- `metadata`: This section contains metadata about the object, such as its name and labels. The `name` field is used to identify the Deployment, and the `labels` field is used to categorize the Deployment.
- `spec`: This section contains the specification of the Deployment. It defines the **desired state** (it's a real term) of the Deployment, including the number of replicas, the selector for identifying Pods, and the template for creating new Pods.
	- `replicas: 3`: This specifies the number of replicas (Pods) that you want to run. In this case, we want to run 3 replicas.
	- `selector`: This section defines how the Deployment identifies the Pods that it manages. The `matchLabels` field specifies that the Deployment will manage Pods with the label `app: nginx`.
	- `template`: This section defines the template for creating new Pods. It contains metadata and a specification for the Pod. **We can say it's the section where  the containers are defined**.
		- `metadata`: This section contains metadata about the Pod, such as its labels. The `labels` field specifies that the Pod will have the label `app: nginx`.
		- `spec`: This section contains the specification of the Pod. It defines the containers that will run in the Pod.
			- `containers`: This field specifies the containers that will run in the Pod. In this case, we are defining a single container named `nginx` that uses the `nginx:1.14.2` image and exposes port 80.

**Concretely, this Deployment will create and manage 3 replicas of a Pod that runs the `nginx:1.14.2` container image: <ins>a Deployment is the blueprint for the Pods.</ins>**

With only that, we have a `nginx` web server running in our cluster, with 3 instances of it, and it's completely sufficient for a start.

We see later how to `apply` this file.

## 1.2 - Creation of the ConfigMap Object of our `index.html`

We only have the `nginx` placeholder page, but we want to display a custom page. For this, we will create a **ConfigMap** Object. [**Official Documentation of Kubernetes - ConfigMaps**](https://kubernetes.io/docs/concepts/configuration/configmap/)

A ConfigMap is an Object that allows you to store configuration data as key-value pairs. It can be used to store configuration files, command-line arguments, environment variables, and more. We can create a `yaml` file for this, but in our case, we will create it directly from the command line.

In our case, we have an [`index.html`](https://github.com/Nimpoo/Inception-of-Things/blob/main/p2/apps/app1/index-app1.html) file that we want to use as the homepage of our `nginx` web server.

**What we will do is to create a ConfigMap that contains our `index.html` file, and then we will mount this ConfigMap as a volume in our Pod.**

_What's the relation between with the Deployment ?_

The Deployment will manage the Pods that use this ConfigMap. When we update the ConfigMap, the Pods will automatically receive the updated configuration without needing to be restarted.

To create a ConfigMap from a file, we can use the following command:

```bash
kubectl create configmap <config_map_name> --from-file=<path_to_file>
```

And now the cluster knows our `index.html` file, it's present in the cluster, you can use it on any Object you want. and you can check it with:

```bash
kubectl get configmaps
```

Let's add it to our Deployment:

**`deployment-app3.yaml`**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app3
  labels:
    app: nginx-app3
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-app3
  template:
    metadata:
      labels:
        app: nginx-app3
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        # New from here
        volumeMounts:
        - name: html-content
          mountPath: /usr/share/nginx/html
      volumes:
      - name: html-content
        configMap:
          name: nginx-app3-html
          items:
          - key: index-app3.html
            path: index.html
```

Let's cut the new part:
- `volumeMounts`: This section defines the volumes that will be mounted in the container. In this case, we are mounting a volume named `html-content` at the path `/usr/share/nginx/html`, which is the default location for the `nginx` web server to serve static files. _What if the `volumeMounts` is not set?_ The volume will not be mounted in the container, and the container will not have access to the data stored in the ConfigMap.
- `volumes`: This section defines the volumes that will be used in the Pod. In this case, we are defining a volume named `html-content` that uses the ConfigMap named `nginx-app3-html`. The `items` field specifies that we want to mount the `index-app3.html` file from the ConfigMap as `index.html` in the container.

And now we can `apply` this to the Deployment file. It will create the Pods, the Pods will mount the ConfigMap as a volume, and the `nginx` web server will serve our custom `index.html` file:

```bash
kubectl apply -f <path_to_deployment_file>
```

# 2 - Creation of the Service Object

Now we have our application running in the cluster, but we can't access it from outside the cluster. For this, we will create a **Service** Object. [**Official Documentation of Kubernetes - Services**](https://kubernetes.io/docs/concepts/services-networking/service/) and [**condensed documentation we made**](https://github.com/Nimpoo/Inception-of-Things/wiki/II-%E2%80%90-Containers-Orchestration:-Kubernetes#6---service).

Here, the Service will expose our Deployment to the outside world, allowing us to access our `nginx` web server from outside the cluster.

_That's not the job of the Ingress ?_

No, the Ingress is used to expose HTTP and HTTPS routes from outside the cluster to services within the cluster. It provides load balancing, SSL termination, and name-based virtual hosting. The Service is used to expose a set of Pods as a network service. It provides a stable IP address and DNS name for the Pods, and it can also load balance traffic to the Pods.

![Ingress](assets/ingress.svg)

So let's see the exemple provide by the [**Official Documentation of Kubernetes - Services**](https://kubernetes.io/docs/concepts/services-networking/service/):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: MyApp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 9376

```

> I modified the keyword `app.kubernetes.io/name` to `app` because it doesn't exist in K3s.

Let's cut this file for better understanding:

- `apiVersion: v1`: This specifies the version of the Kubernetes API that you are using to create this object. In this case, we are using the `v1` version, which is the latest stable version for Services.
- `kind: Service`: This specifies the type of object you are creating. In this case, we are creating a Service.
- `metadata`: This section contains metadata about the object, such as its name and labels. The `name` field is used to identify the Service.
- `spec`: This section contains the specification of the Service. It defines the desired state of the Service, including the selector for identifying Pods and the ports that the Service will expose.
  - `selector`: This section defines how the Service identifies the Pods that it manages. The `app: MyApp` field specifies that the Service will manage Pods with the label `app: MyApp`.
  - `ports`: This section defines the ports that the Service will expose. In this case, we are exposing port 80 on the Service, and it will forward traffic to port 9376 on the Pods.
  - `protocol: TCP`: This specifies the protocol that the Service will use. In this case, we are using TCP.
  - `port: 80`: This specifies the port that the Service will expose. In this case, we are exposing port 80.
  - `targetPort: 9376`: This specifies the port on the Pods that the Service will forward traffic to. In this case, we are forwarding traffic to port 9376 on the Pods.

**What we need to do is to create a Service that exposes our Deployment.**

**`service-app3.yaml`**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-app3-service
spec:
  selector:
    app: nginx-app3
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

- `type: ClusterIP`: This specifies the type of Service that we are creating. In this case, we are creating a `ClusterIP` Service, which is the default type. A `ClusterIP` Service is only accessible from within the cluster. Other types of Services include `NodePort`, `LoadBalancer`, and `ExternalName`. The `NodePort` type exposes the Service on a static port on each node's IP address, allowing access from outside the cluster. The `LoadBalancer` type creates an external load balancer that routes traffic to the Service. The `ExternalName` type maps the Service to an external DNS name.
- `selector`: This section defines how the Service identifies the Pods that it manages. The `app: nginx-app3` field specifies that the Service will manage Pods with the label `app: nginx-app3`. This label is defined in our Deployment file.

_What is the state of the application ?_

Now we have a Deployment that manages 3 replicas of a Pod that runs the `nginx:alpine` container image, and a Service that exposes the Deployment on port 80. The Pods are running the `nginx` web server, and they are serving our custom `index.html` file.

Let's `apply` this file to create the Service:

```bash
kubectl apply -f <path_to_service_file>
```

Now we can access our `nginx` web server from within the cluster using the Service's IP address and port 80. But we can't access it from outside the cluster yet. For this, we will create an Ingress Object in the next section.

# 3 - Creation of the Ingress Object

Now we have our application running in the cluster, and we can access it from within the cluster using the Service's IP address and port 80. But we can't access it from outside the cluster yet. For this, we will create an **Ingress** Object. [**Official Documentation of Kubernetes - Ingress**](https://kubernetes.io/docs/concepts/services-networking/ingress/) and [**condensed documentation we made**](https://github.com/Nimpoo/Inception-of-Things/wiki/II-%E2%80%90-Containers-Orchestration:-Kubernetes#7---ingress)

Here, the Ingress will expose our Service to the outside world, allowing us to access our `nginx` web server from outside the cluster.

Let's see the exemple provide by the [**Official Documentation of Kubernetes - Ingress**](https://kubernetes.io/docs/concepts/services-networking/ingress/):

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: minimal-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx-example
  rules:
  - http:
      paths:
      - path: /testpath
        pathType: Prefix
        backend:
          service:
            name: test
            port:
              number: 80
```

Let's cut this file:

- `apiVersion: networking.k8s.io/v1`: This specifies the version of the Kubernetes API that you are using to create this object. In this case, we are using the `networking.k8s.io/v1` version, which is the latest stable version for Ingresses.
- `kind: Ingress`: This specifies the type of object you are creating. In this case, we are creating an Ingress.
- `metadata`: This section contains metadata about the object, such as its name and labels. The `name` field is used to identify the Ingress.
- `annotations`: This section contains annotations that provide additional information about the Ingress. In this case, it's using the `nginx.ingress.kubernetes.io/rewrite-target` annotation to specify the target path for the rewrite.
- `spec`: This section contains the specification of the Ingress. It defines the desired state of the Ingress, including the rules for routing traffic to Services.
  - `ingressClassName: nginx-example`: This specifies the Ingress class that will be used to handle this Ingress. In this case, we are using the `nginx-example` Ingress class, which is provided by the NGINX Ingress Controller.
  - `rules`: This section defines the rules for routing traffic to Services. Each rule consists of a host and a set of paths.
    - `http`: This section defines the HTTP rules for routing traffic.
      - `paths`: This section defines the paths for routing traffic. Each path consists of a path, a path type, and a backend Service.
        - `path: /testpath`: This specifies the path that will be used to route traffic. In this case, we are using the `/testpath` path.
        - `pathType: Prefix`: This specifies the type of path that we are using. In this case, we are using the `Prefix` path type, which means that any request that starts with `/testpath` will be routed to the backend Service.
        - `backend`: This section defines the backend Service that will receive the traffic.
          - `service`: This section defines the Service that will receive the traffic.
            - `name: test`: This specifies the name of the Service that will receive the traffic. In this case, we are using the `test` Service.
            - `port`: This section defines the port that the Service will receive the traffic on.
              - `number: 80`: This specifies the port number that the Service will receive the traffic on. In this case, we are using port 80.

That's a lot of information, but in summary, this Ingress will route any request that starts with `/testpath` to the `test` Service on port 80.

We can simplify this Ingress for our use case:

**`ingress.yaml`**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
spec:
  ingressClassName: traefik
  rules:
  - host: app3.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx-app3-service
            port:
              number: 80
```

We have remove:
1. The `annotations` section because we don't need it for our use case.
2. The `path` field because we want to route all traffic to the `nginx-app3-service` Service.
3. The `pathType` field because the default value is `Prefix`.

- And we added the `host` field (in `rules`) to specify the hostname that we want to use to access our application. In this case, we are using `app3.com`.

- The `name: nginx-app3-service` field (in `backend`) is the name of the Service that we created in the previous section.

- The `ingressClassName: traefik` field is the name of the Ingress class that we are using. Traefik is a popular Ingress controller that is easy to use and configure. We can use another Ingress controller if we want like NGINX, HAProxy, etc.

For more informations about Traefik, or any other Ingress controller:
- https://cast.ai/blog/traefik-vs-nginx/
- https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/kubernetes-ingress/

Now we can `apply` this file to create the Ingress:

```bash
kubectl apply -f <path_to_ingress_file>
```

# 4 - Creation of our two others apps

Now we have our first application running in the cluster, and we can access it from outside the cluster using the Ingress. We can create two other applications by following the same steps as before.

For the two others applications, we can reused the same file as the first one. Like that:

> Notice I set only 1 pod for the two new apps.

**`deployment-app1.yaml`**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app1
  labels:
    app: nginx-app1
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-app1
  template:
    metadata:
      labels:
        app: nginx-app1
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        # New from here
        volumeMounts:
        - name: html-content
          mountPath: /usr/share/nginx/html
      volumes:
      - name: html-content
        configMap:
          name: nginx-app1-html
          items:
          - key: index-app1.html
            path: index.html
```

**`deployment-app2.yaml`**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app2
  labels:
    app: nginx-app2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-app2
  template:
    metadata:
      labels:
        app: nginx-app2
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        # New from here
        volumeMounts:
        - name: html-content
          mountPath: /usr/share/nginx/html
      volumes:
      - name: html-content
        configMap:
          name: nginx-app2-html
          items:
          - key: index-app2.html
            path: index.html
```

And the Services:

**`service-app1.yaml`**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-app2-service
spec:
  selector:
    app: nginx-app2
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

**`service-app2.yaml`**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-app3-service
spec:
  selector:
    app: nginx-app3
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

And a single Ingress is sufficient for all the applications. We only need to add the new hosts in the `rules` section:

`ingress.yaml`
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
spec:
  ingressClassName: traefik
  rules:
  - host: app1.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx-app1-service
            port:
              number: 80
  - host: app2.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx-app2-service
            port:
              number: 80
  - host: app3.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx-app3-service
            port:
              number: 80
  - http:
      paths:
        - path: /
          pathType: Prefix
          backend:
            service:
              name: nginx-app3-service
              port:
                number: 80
```

- We simply add the `- host: app1.com` and `- host: app2.com` sections to the `rules` section.
- The `- http:` (`spec.rules`) section at the end is to redirect any request without a host to the `nginx-app3-service` Service. This is optional, but it's useful if you want to access your application without specifying a host. If I access to my server IP address, I will be redirected to the `nginx-app3-service` Service (the app3).

# 5 - Apply to all the files

1. Now we have all the files we need to create our applications. We can create the ConfigMaps in first:

```bash
kubectl create configmap nginx-app1-html --from-file=index-app1.html
kubectl create configmap nginx-app2-html --from-file=index-app2.html
kubectl create configmap nginx-app3-html --from-file=index-app3.html
```

The ConfigMaps here are be used in the Deployments files for mount the `index.html` files. Exactly, the cluster now knows our `index.html` files, you can use them on any Object you want. You can check it with:

```bash
kubectl get configmaps
```

2. Then we can apply the Deployment files:

```bash
kubectl apply -f deployment-app1.yaml
kubectl apply -f deployment-app2.yaml
kubectl apply -f deployment-app3.yaml
```

The Deployments will create the Pods, and the Pods will mount the ConfigMaps as volumes to serve our custom `index.html` files. Concretely, we have 3 applications running in our cluster but for access them, we need to create the Services, without them, we can't access the applications.

3. Then we can apply the Service files:

```bash
kubectl apply -f service-app1.yaml
kubectl apply -f service-app2.yaml
kubectl apply -f service-app3.yaml
```

The Services will expose the Deployments on port 80, allowing us to access our `nginx` web servers from within the cluster. But we can't access them from outside the cluster yet. For this, we will create the Ingress.

4. Finally, we can apply the Ingress file:

```bash
kubectl apply -f ingress.yaml
```

The Ingress will expose our Services to the outside world, allowing us to access our `nginx` web servers from outside the cluster using the hostnames `app1.com`, `app2.com`, and `app3.com` (and also the server IP address for the app3).

Before accessing the applications, we need to add the hostnames to our `/etc/hosts` file (or the equivalent on your OS) to point to the IP address of our cluster. For example:

```bash
<cluster_ip_address> app1.com app2.com app3.com
```

# And it's done!

![app1](assets/app1.png) ![app2](assets/app2.png) ![app3](assets/app3.png)

You can check the status of your applications (the Objects in the cluster) using the following commands:

```bash
kubectl get pods
kubectl get services
kubectl get ingress
```

Or use `kubectl get all` to see all the resources in your cluster.

If anything goes wrong, you can check the status of your Objects, or even you can check the logs of your Pods using the following command:

```bash
kubectl logs <pod_name>
```

---

On the next chapter, we will see how to use **ArgoCD** to manage our applications in a GitOps way, and see more theory about CI/CD, and others.
