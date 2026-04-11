# Module 11 - Kubernetes on AWS - EKS

This repository contains a demo project created as part of my **DevOps studies** in the [TechWorld with Nana – DevOps Bootcamp](https://www.techworld-with-nana.com/devops-bootcamp).

**Demo Project:** Complete CI/CD Pipeline with EKS and private DockerHub registry

**Technologies used:** Kubernetes, Jenkins, AWS EKS, Docker Hub, Java, Maven, Linux, Docker,Git

**Project Description:**

- Write K8s manifest files for Deployment and Service configuration
- Integrate deploy step in the CI/CD pipeline to deploy newly built application image from DockerHub private registry to the EKS cluster
- So the complete CI/CD project we build has the following configuration:
   a. CI step: Increment version
   b. CI step: Build artifact for Java Maven application
   c. CI step: Build and push Docker image to DockerHub
   d. CD step: Deploy new application version to EKS cluster
   e. CD step: Commit the version update

---

### Prerequisites

Before starting, complete the following module:

- **CD - Deploy to EKS cluster from Jenkins Pipeline**: https://github.com/explicit-logic/eks-module-11.4

### Overview

![](./images/overview.png)

---

### Write K8s manifest files for Deployment and Service configuration

See:

[Deployment config](./kubernetes/deployment.yaml)

[Service config](./kubernetes/service.yaml)

### Install `gettext-base` tool on Jenkins

- Connect to Jenkins server and go inside Jenkins container
```sh
ssh root@<DROPLET_IP>
docker ps
docker exec -it -u 0 <container_id> bash
```

- Install `gettext-base`

```sh
apt-get install gettext-base

# to verify installation is completed
envsubst -V
```

- Leave container

### Create Secret for DockerHub credentials

> Secrets would be hosted in one repository
> One Secret per Namespace

- Configure conection to your cluster
```sh
aws configure list
aws eks update-kubeconfig --name demo-cluster --region <your-region>
```

- Create a secret

```sh
kubectl create secret docker-registry dockerhub \
--docker-server=docker.io \
--docker-username=<your-username> \
--docker-password=<your-password>

kubectl get secret
```

![](./images/dockerhub-secret.png)

### Configure a Multibranch Pipeline in Jenkins

### Install Required Plugin

1. Navigate to **Manage Jenkins** → **Plugins** → **Available Plugins**
2. Search for and install:

**Plugin:** `Ignore Committer Strategy`

> Prevents multibranch pipelines from triggering new builds when commits are made by ignored email addresses — used here to break the CI commit loop.

### Create GitHub Credentials

Jenkins needs a GitHub Personal Access Token to clone the repository and update commit statuses.

**Create the token:**

1. Go to [github.com/settings/tokens/new](https://github.com/settings/tokens/new)
2. Set **Note** to `jenkins`
3. Select the following scopes:

| Scope | Reason |
|---|---|
| `admin:repo_hook` | Create, read, and delete webhooks |
| `public_repo` | Access public repositories |
| `repo:status` | Update commit statuses |

4. Click **Generate token** and copy it immediately

**Add the token to Jenkins:**

1. Navigate to **Manage Jenkins** → **Credentials**
2. Click **Add Credentials** and fill in:

| Field | Value |
|---|---|
| Kind | `Username with password` |
| ID | `github` |
| Username | Your GitHub username *(not your email)* |
| Password | Your personal access token *(starts with `ghp_`)* |

### Create a Multibranch Pipeline

1. Go to **Dashboard** → **New Item**
2. Name it `cicd-dockerhub`, select **Multibranch Pipeline**, click **OK**

**Branch Sources:**

Click **Add source** → **GitHub** and fill in:

| Field | Value |
|---|---|
| Credentials | `github` |
| Repository HTTPS URL | `https://github.com/explicit-logic/eks-module-11.6` |

Click **Validate** to confirm access.

**Behaviors** — click **Add** and enable:
- `Discover branches`

**Build Configuration:**
- Script Path: `Jenkinsfile`

**Build Strategies:**

1. Add `Ignore Committer Strategy`
   - **List of author emails to ignore:** `jenkins@example.com`
2. Check **Allow builds when a changeset contains non-ignored author(s)**

> This combination ensures that version-bump commits made by Jenkins do not re-trigger the pipeline, preventing an infinite build loop.

3. Click **Save** — Jenkins will scan the repository and create a job for each branch.

### Add AWS credentials to Jenkins

#### Create an IAM user for Jenkins

1. Go to **IAM** → **Users** → **Create user**
   - Name: `jenkins`
2. Select **Attach policies directly** and attach the following managed policies:
   - `AmazonEKSClusterPolicy`
   - `AmazonEKSWorkerNodePolicy`
   - `AmazonEC2ContainerRegistryFullAccess`
3. Complete user creation.

![AWS Jenkins IAM user](./images/aws-jenkins-user.png)

#### Grant the IAM user access to the EKS cluster

Find the user's ARN in the IAM console:

![Jenkins user ARN](./images/jenkins-user-arn.png)

```sh
eksctl create iamidentitymapping \
  --cluster demo-cluster \
  --region <REGION> \
  --arn arn:aws:iam::<ACCOUNT_ID>:user/jenkins \
  --group system:masters \
  --username jenkins
```

#### Create an access key

1. In IAM, open the `jenkins` user → **Security credentials** → **Create access key**
2. Use case: **Application running outside AWS**
3. Copy the **Access key** and **Secret access key**

![Access key](./images/access-key.png)

#### Store credentials in Jenkins

Go to `cicd-dockerhub` → **Credentials** → **Global** → **Add Credentials**

Add two **Secret text** credentials:

| ID | Secret |
|---|---|
| `AWS_ACCESS_KEY_ID` | `<Access key>` |
| `AWS_SECRET_ACCESS_KEY` | `<Secret access key>` |

![Jenkins AWS credentials](./images/jenkins-aws-creds.png)

---
