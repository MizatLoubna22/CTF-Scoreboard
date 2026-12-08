  **Lab report 5: GitOps, Error Budgets and a Canary** 

Names of the Members:  **MIZAT Loubna Kheira**                     Module: **DevOps**  
          **CHEMSEDDINE Khadidja**  
          **LEDHEM Meriem Wafaa**  
          **BENALI Housna**    

     
Team Name: **ing5-LMKH**                 


Part A: **Install Argo CD and give it the cluster** 

## **Exercise 1:**

1) **In which direction does the connection go?**

   The connection goes from the Kubernetes cluster to GitHub (pull). Argo CD runs inside the cluster and continuously reads the Git repository to check for changes. Nothing needs to connect from GitHub directly into the cluster.

2) **Imagine that a GitHub Actions job runs kubectl apply itself. Compare the credentials that each method needs.**

   A GitHub Actions job running kubectl apply needs a kubeconfig or access token with write permissions on the Kubernetes cluster. This credential must be stored as a GitHub secret, and the cluster API must be reachable by the GitHub runner.

   Argo CD only needs read access to the Git repository. Since our repository is public, it does not need a password. Cluster credentials stay inside the cluster.

3)  **Which method is the smaller target for an attacker?**

   The pull method using Argo CD is the smaller target. If a GitHub secret containing cluster credentials is stolen, an attacker could control the cluster. With Argo CD, there is no external administrator credential and no need to expose the Kubernetes API to the internet.

Part B: **Try to change the cluster by hand**

## **Exercise 2:**

1) ### **How many replicas are there after 20 seconds?**

   After 20 seconds, there is **1 replica**. We changed the number of replicas After 20 seconds, there is **1 replica**. We changed the number of replicas to 5 using the command: 

   > **kubectl scale deployment scoreboard \--replicas=5**

   However, Argo CD automatically restored it to 1\.

   > 

2) **Which setting causes this?**

   The setting responsible is:  **syncPolicy.automated.selfHeal: true**

   This setting allows Argo CD to detect manual changes and restore the configuration defined in Git.

3) **During an incident, an engineer repairs production by hand. What does this setting mean for this engineer?**

   Any manual change made using kubectl can be automatically overwritten by Argo CD. This means the engineer cannot permanently repair production by changing the cluster directly.

4) **What must the engineer do instead?**

   The engineer must modify the configuration files in Git, commit the changes and push them to the deploy branch. Argo CD will detect the changes and apply the new configuration to the cluster.

   

 


Part C: **Spend an error budget, then roll back with Git**

## **Exercise 3:**

1) **Compute the error budget: how many minutes of total failure does the objective allow?**  
   The service objective is 99.5% availability over 30 days.  
   30 days \= 43,200 minutes.  
   Error budget \= 43,200 × 0.005  
   Error budget \= 216 minutes (3.6 hours).  
     
2) **Give the error ratio that you measured. Compare it with 0.2.**  
   In our practical test, We obtained:  
   ok=200 err=0  
   The error ratio is calculated as:  
   Error ratio \= 0 / 200 \= 0 (0%).  
   The expected error ratio was 0.2 (20%), but my test did not produce the expected errors.  
     
3) **With this ratio, how many hours does it take to spend the budget of the whole month?**

For the expected error ratio of 0.2:

Burn rate \= 0.2 / 0.005 \= 40\.  
The monthly error budget is 720 hours.  
Time to spend the budget \= 720 / 40\.  
**The error budget would be consumed in 18 hours.**

4) **Write a Prometheus expression for an alert on this objective.**  
   The metric used is scoreboard\_http\_requests\_total, with labels such as route and status.  
   The Prometheus expression is:  
   sum(rate(scoreboard\_http\_requests\_total{route="/scoreboard",status="5xx"}\[5m\])) / sum(rate(scoreboard\_http\_requests\_total{route="/scoreboard"}\[5m\])) \> 0.005  
   This expression calculates the ratio of failed requests to total requests. The alert is triggered when the error ratio is greater than 0.5%.  
     
     
   

   ## **Exercise 4:**

1)  **What record does each one leave?**

   git revert creates a new commit in Git history. It keeps a record of the rollback and shows the changes made to the repository.

   kubectl rollout undo restores a previous Deployment revision inside Kubernetes. It leaves a record in the Deployment revision history, but it does not create a Git commit.

2)  **One minute later, someone runs kubectl apply \-f k8s/ from the main branch. What happens?**

   Running kubectl apply \-f k8s/ from the main branch can make the live cluster different from the desired configuration in the deploy branch.

   Argo CD detects this difference and, because self-healing is enabled, restores the configuration from the deploy branch.

   The same can happen after kubectl rollout undo: Argo CD can deploy the version defined in Git again.

   Therefore, git revert is the correct way to make a permanent rollback because it updates the Git history.

   

Part D: **A canary that you can recognise**

## **Exercise 5:**

1)  **How are the 20 answers distributed (how many decay, how many static)?**

   With 3 stable Pods using decay and 1 canary Pod using static, the expected distribution is approximately:

* Decay: 15 requests.  
* Static: 5 requests.

  This is an expected distribution because the Service sends traffic to all four matching Pods.


  


2)  **What decided this ratio?**

   The number of Pods behind the Kubernetes Service decides the approximate traffic distribution.

   The Service uses the label app: scoreboard to select the Pods. Since there are 3 stable Pods and 1 canary Pod, the canary receives approximately 25% of the traffic.

3) **What change sends about 10% of the traffic to the canary?**

   To send approximately 10% of the traffic to the canary, we can use 9 stable replicas and 1 canary replica.

   In deployment.yaml, we change: **replicas: 9**

   The canary Deployment keeps:**replicas: 1**

   This gives 10 Pods in total, with approximately 10% of the traffic going to the canary.

4)  **Why did you remove the canary with git rm and not with kubectl delete?**

   We used git rm because Argo CD manages the cluster using the Git repository.

   If we delete the canary only with kubectl delete, Argo CD can recreate it because the configuration file still exists in Git.

   Removing the file from Git is the correct way to reject the canary. Argo CD then detects the change and removes the canary from the cluster.

5)  **A program could take this decision without you (automated canary analysis). Name the metric and the rule that it uses.**

   Tools such as Argo Rollouts, Flagger and Kayenta can automate canary analysis.

   They compare metrics such as the HTTP error ratio (5xx requests divided by total requests) and response latency between the stable and canary versions.

   If the canary performs well within the defined limits, it is promoted. If its error ratio or latency becomes worse than the stable version, it is automatically rolled back.

   

   