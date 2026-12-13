  **Lab report 6: Supply Chain and Measurement** 

Names of the Members:  **MIZAT Loubna Kheira**                     Module: **DevOps**  
          **CHEMSEDDINE Khadidja**  
          **LEDHEM Meriem Wafaa**  
          **BENALI Housna**    

     
Team Name: **ing5-LMKH**                 


Part A: **What is in the image** 

## **Exercise 1:**

1) **Give the three numbers.**   
* Total packages found in the SPDX file: **126**.  
* Package types reported by Syft: **13 binary, 87 deb, and 25 Python**.  
* Packages declared in requirements.txt: **7**.  
2) **The SBOM finds more packages than you declared. Explain the difference. Separate Python packages from operating-system packages.** 

   The requirements.txt file contains only the Python packages declared by the developer.

   The SBOM finds more packages because it also detects indirect dependencies and operating-system packages.

> > > > > > * **Python packages:** Packages installed using pip, including their dependencies.  
> > > > > > * **Operating-system packages:** System packages such as libraries and tools installed through the Linux package manager (deb).


3)  **Which of these two groups could the pip-audit gate of lab sheet 2 see?** 

   The pip-audit gate can detect vulnerable Python packages. It cannot scan operating-system packages such as deb packages. 

   

Part B: **Scan the list** 

## **Exercise 2:**

1) ### **Compare the numbers of high and critical findings with the numbers of Trivy in lab sheet 3\.** 

| Severity | Grype | Trivy |
| :---: | :---: | :---: |
| Critical | 0 | 0 |
| High | 84 | 9 |

 


   > Grype detected 84 high vulnerabilities, while Trivy detected only 9\. Neither scanner detected critical vulnerabilities. 

2) **Give one reason why two scanners can disagree about the same image.** 

   The two scanners may use different vulnerability databases or different methods to identify vulnerabilities.

3) **Months after the build, someone publishes a new advisory. Why is it useful, on that day, to have kept sbom.spdx.json?** 

   The SBOM contains a list of all components and their versions in the image. We can scan it again using an updated vulnerability database to check if the image is affected, without rebuilding it. 

Part C: **Prove where the image comes from** 

## **Exercise 3:**

1) **Read the successful output. List what the attestation proves about the image (repository, workflow, commit, ...)**

   The attestation proves the image's origin and build information:

* Build repository: MizatLoubna22/CTF-Scoreboard  
* Build workflow: .github/workflows/ci.yml@refs/heads/main   
* Workflow branch: main  
  * **Signer repository:** MizatLoubna22/CTF-Scoreboard  
  * **Signer workflow:** .github/workflows/ci.yml@refs/heads/main  
* Image digest: Identifies the exact image that was built.  
* **Image tag / Source commit SHA:** d46ab3c4f2134e6cfd55f0a08eda5be39cbf15d1

  The verification of the nginx image failed because no matching attestation was found in our repository. The command returned exit=1.

2) **Name the one thing that it does not prove.** 

   It does not prove that the image is secure or free from vulnerabilities.

   An image can have a valid attestation and still contain vulnerable dependencies or malicious code.

3) **Nobody had to store a signing key anywhere. Why? Use the permission id-token: write in your answer.** 

   Nobody needed to store a permanent private signing key because GitHub Actions uses OpenID Connect (OIDC).

   The id-token: write permission allows the workflow to request a short-lived identity token. Sigstore Fulcio uses this identity to issue a short-lived certificate. The temporary signing key is discarded after signing, and the signing information is recorded in the Rekor transparency log.

   Therefore, no permanent signing key needs to be stored.

   

Part D: **Deploy exactly this image**  

## **Exercise 4:**

1)  **What does a digest add? Answer with this question: who can change what the image name points to?** 

   A commit-based tag (:sha) is better than :latest because it identifies an image built from a specific commit.

   However, someone with registry permissions can still change what a tag points to.

   A digest (@sha256:...) identifies the exact image content using a cryptographic hash. If the image content changes, its digest also changes.

   Therefore, a digest makes sure that we deploy exactly the same image.

   Anyone with push access to the registry can change what a tag points to, but nobody can change what a digest points to. 

2)  **The manifest now contains only a hash. How do you keep it readable for a person?** 

   We can keep the manifest readable by adding a comment containing the image tag and commit SHA next to the digest. We can also use the image label org.opencontainers.image.revision to identify the source commit.

   

Part E: **Measure your team** 

## **Exercise 5:**

1) **ive the four DORA numbers of your team: deployment frequency, lead time for changes, change failure rate, time to restore. For each number, give the command or observation that it comes from. Also give the assumption behind it.** 

   

| DORA metric | Our team's result | Command or observation | Assumption |
| ----- | ----- | ----- | ----- |
| Deployment frequency | At least 1 confirmed successful deployment during the observed period. | GitHub Actions run 48564997556 succeeded, and ArgoCD showed Synced and Healthy after deployment commit 1c1aff8. | We count a successful deployment to our Kubernetes cluster. |
| Lead time for changes | Cannot calculate accurately. | Compare the build commit and deployment commit. | We need the start time of the work and the successful deployment time. |
| Change failure rate | Cannot calculate accurately. | Check GitHub Actions failures, deployment failures and rollbacks. | We need the total number of deployments and the number that caused failures. |
| Time to restore service | Cannot calculate accurately. | Observe the Kubernetes incident and service recovery. | We need the incident start time and the time when the service was restored. |

2)  **Which of the four numbers can you not measure honestly from this history? What should you have recorded to measure it?** 

   We cannot calculate these three metrics accurately:

* **Lead time for changes:** We should have recorded when the work started or the change was first committed and when it was successfully deployed.  
* **Change failure rate:** We should have recorded the total number of deployments and the number of deployments that caused failures or rollbacks.  
* **Time to restore service:** We should have recorded when each incident started and when the service returned to normal.

  Deployment frequency is the only metric for which we have evidence of at least one successful deployment. However, a complete deployment history is needed to calculate it accurately. 


3) **Name two ways a team could deploy more often and, at the same time, make its software worse.**   
1.  **Skipping tests and security checks:** The team can deploy faster, but this may introduce bugs and security vulnerabilities.  
2.  **Deploying without proper code review:** The team can increase the number of deployments, but the software may become unstable and less reliable.

   

   

   