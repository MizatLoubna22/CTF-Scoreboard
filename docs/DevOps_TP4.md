# **Lab report 4: Kubernetes** 

Names of the Members: **MIZAT Loubna Kheira** Module: **DevOps CHEMSEDDINE Khadidja LADHEM Meriem Wafaa BENALI Hosna** 

Team Name: **ing5-LMKH** 

# <u>Part A:</u> **A cluster** 

## **<u>Exercise 1:</u>** 

Choose three pods created: 

- **coredns:** CoreDNS provides DNS resolution, allowing applications to find Services using their names inside the cluster. 

- **etcd-scoreboard-control-plane:** etcd stores the cluster's configuration and state. Without it, Kubernetes cannot persist its cluster data. 

- **kube-apiserver-scoreboard-control-plane:** The API Server exposes the Kubernetes API. Without it, users and cluster components cannot manage Kubernetes resources. 

The NodePort Service exposes the application externally and forwards traffic to the Pod on port 8000. The EndpointSlice confirms that Kubernetes has correctly registered the Pod as a Service endpoint. 

# <u>Part B:</u> **Deploy and reach it** 

## **<u>Exercise 2:</u>** 

## **a) In two sentences: How does a Service find its Pods?** 

A Kubernetes Service uses a label selector to identify the Pods that should receive its traffic. Kubernetes continuously monitors matching Pods and updates the corresponding EndpointSlices with their IP addresses and ports. 

### **b) Why does it find no pod now?** 

The Service selector was changed to app: scoreboard-v2, but the Pod still has the label app: scoreboard. Since the labels don't match, Kubernetes cannot find any eligible Pod, so the EndpointSlice contains no endpoints. 

## **EndpointSlice interpretation** 

- **NAME:** The EndpointSlice associated with the scoreboard Service. 

- **PORTS:** <unset> means no backend Pod port is currently available. 

- **ENDPOINTS:** <unset> means no Pod IP addresses match the Service selector. 

# <u>Part C:</u> **Readiness is not liveness** 

## **<u>Exercise 3:</u>** 

- **a) After the first change: write down the READY and RESTARTS columns of the new pod. What does the old pod do?** 

The new Pod has READY 0/1 and RESTARTS 0. The old Pod remains running and ready (1/1) because the Deployment's rolling update strategy keeps the previous available replica while the replacement Pod is not ready. 

### **b) After the second change: write down RESTARTS after two minutes.** 

After changing the liveness probe to /readyz, the RESTARTS counter increases because the liveness probe fails when the database is unavailable. 

### **c) Explain both results. Say which probe reads which endpoint.** 

- The startup probe checks /healthz to verify that the application has finished starting. 

- The liveness probe checks /healthz to verify that the application is still running correctly. 

- The readiness probe checks /readyz to verify that the application is ready to receive traffic. 

- Initially, when the database is unavailable, the application stays running but becomes not ready. After changing the liveness probe to /readyz, Kubernetes considers the application unhealthy and restarts the container. 

### **d) The database is down. Why does the second configuration make the incident worse?** 

The second configuration makes the incident worse because restarting the application cannot fix the database problem. Kubernetes repeatedly restarts the application instead of allowing it to remain running while waiting for the database to become available. 

The correct configuration should use /healthz for liveness and /readyz for readiness. 

# <u>Part D:</u> **A bad release, and a rollback** 

## **<u>Exercise 4:</u>** 

- **a) Why? Give the status of the new pod. Name the behaviour of the Deployment that kept the old pod running.** 

### **our Pods before rollback:** 

|**NAME**|**READY**|**STATUS**|**RESTARTS**|
|---|---|---|---|
|scoreboard-69bd855d96-hq44k|0/1|ImagePullBackOff|0|
|scoreboard-85598988f5-vd2bs|1/1|Running|2|



The new Pod had: 

- **READY:** 0/1 

- **STATUS:** ImagePullBackOff 

- **RESTARTS:** 0 

ImagePullBackOff means Kubernetes couldn't pull the requested image, so the new application container never started. 

The old Pod remained 1/1 Running, so the Service continued sending traffic to it. That's why all the smoke tests passed. 

The Deployment behaviour is called a RollingUpdate strategy. It keeps the old available replica while attempting to replace it with a new one. 

### **b) rollout undo does not replace Git. What record does it leave?** 

kubectl rollout undo does not modify your Git repository or rewrite your YAML files. 

Instead, Kubernetes rolls the Deployment back to a previous revision, using its stored Deployment revision history. It leaves a record of the rollout revisions, which you can inspect with: **kubectl -n scoreboard rollout history deploy/scoreboard** 

So the record is in Kubernetes' Deployment revision history, not in Git. 

### **c) What does k8s/deployment.yaml say now?** 

The rollback changed the live cluster, not the repository file. To inspect the file, we use: 

### **grep -n -E 'replicas:|image:|DATABASE_URL:|path:' k8s/deployment.yaml** 

The file still specifies one replica, the correct image tag, the original database configuration, and /healthz for liveness. 

This distinction matters because the live cluster and the repository can temporarily disagree. 

# <u>Part E:</u> **The Files Are the Truth** 

After scaling the Deployment to two replicas, we used: 

### **kubectl -n scoreboard scale deploy/scoreboard --replicas=2** 

Then we checked the differences between the repository files and the live cluster: 

### **kubectl diff -f k8s/** 

We see a difference because: 

- The repository specifies replicas: 1. 

- The live Deployment now specifies replicas: 2. 

kubectl diff shows what would change if we applied the repository configuration. 

## **Resolve the difference:** 

<u>Option 1: Change replicas: 1 to replicas: 2 in the deployment file and apply the</u> configuration. 

<u>Option 2: Apply the configuration files again to return the Deployment to one replica.</u> 

### **kubectl apply -f k8s/** 

An empty diff means the live cluster matches the configuration files. 

## **<u>Exercise 5:</u>** 

- **a) A colleague reads only the repository. Which of these four changes can this colleague see?** 

None of the four changes is automatically visible in the repository. The commands set env, patch, set image, and scale modify the live Kubernetes cluster, not the YAML files or Git history. 

### **b)  Name a tool that solves this problem. How?** 

GitOps tools such as Argo CD solve this problem by continuously comparing the desired configuration stored in Git with the live Kubernetes cluster and reconciling differences automatically. 

