import pypandoc, os, textwrap

md = r'''# Enterprise-Grade AWS DevSecOps & GitOps Platform

> **Portfolio project:** End-to-end CI/CD, DevSecOps, GitOps deployment, autoscaling and observability on AWS.
>
> **Target roles:** Junior DevOps Engineer / Cloud Engineer / DevOps Intern  
> **Cloud:** AWS | **Orchestration:** Amazon EKS | **IaC:** Terraform

![AWS](https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws)
![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-326CE5?logo=kubernetes)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform)
![Jenkins](https://img.shields.io/badge/CI-Jenkins-D24939?logo=jenkins)
![ArgoCD](https://img.shields.io/badge/GitOps-Argo_CD-EF7B4D?logo=argo)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 1. Project Overview

This project implements a production-style DevSecOps workflow on AWS. A developer pushes application code to GitHub. Jenkins automatically builds and tests the application, checks code quality, scans the container image, and publishes a versioned image to Amazon ECR. Jenkins then updates a separate GitOps repository. Argo CD detects the Git change and deploys the approved version to Amazon EKS.

Prometheus collects cluster and application metrics, Grafana visualizes them, and Alertmanager routes alerts. Terraform provisions the cloud infrastructure. Kubernetes health checks, rolling updates, resource limits and Horizontal Pod Autoscaler (HPA) provide operational resilience.

### Key outcomes

- Infrastructure provisioned using Terraform.
- Private container image stored in Amazon ECR.
- Automated CI pipeline with Jenkins.
- Static analysis with SonarQube and image scanning with Trivy.
- GitOps-based continuous delivery using Argo CD.
- Application deployed to Amazon EKS.
- Autoscaling using Kubernetes HPA.
- Monitoring with Prometheus and Grafana.
- Documented rollback, troubleshooting and cleanup procedures.

> **Important:** This is a portfolio implementation inspired by production practices, not a claim of a fully certified production environment. Add your own test results, screenshots and cost evidence after implementing it.

---

## 2. Architecture

### High-level workflow

```mermaid
flowchart TD
    DEV[Developer] --> GH[GitHub Application Repository]
    GH -->|Webhook| J[Jenkins on EC2]
    J --> TEST[Build and Unit Tests]
    TEST --> SQ[SonarQube Quality Gate]
    SQ --> TR[Trivy Image Scan]
    TR --> ECR[Amazon ECR]
    ECR --> GIT[GitOps Repository: update image tag]
    GIT --> ARGO[Argo CD]
    ARGO --> EKS[Amazon EKS]
    EKS --> APP[Application Pods and Service]
    EKS --> MON[Prometheus]
    MON --> GRAF[Grafana Dashboards]
    MON --> AM[Alertmanager]
    TF[Terraform] --> AWS[AWS VPC, IAM, EKS, ECR, EC2]
    AWS --> J
    AWS --> EKS
```

### AWS deployment layout

```mermaid
flowchart TB
    subgraph AWS["AWS Account"]
      subgraph VPC["Custom VPC"]
        subgraph PUB["Public subnets - across 2 AZs"]
          ALB["Application Load Balancer"]
          NAT["NAT Gateway (optional, cost-bearing)"]
        end
        subgraph PRIV["Private subnets - across 2 AZs"]
          EKS["EKS managed node group"]
          PODS["Application / monitoring pods"]
        end
        EC2["Jenkins EC2 instance"]
        ECR["Amazon ECR"]
        IAM["IAM roles + EKS access / IRSA"]
      end
    end
    USER["User / Browser"] --> ALB
    ALB --> EKS
    EKS --> PODS
    EC2 --> ECR
    EC2 --> EKS
    IAM --> EC2
    IAM --> EKS
```

**Network note:** For a real deployment, keep worker nodes in private subnets and expose the application through an internet-facing ALB. Restrict the EKS API endpoint and Jenkins access to trusted IP addresses. A NAT Gateway and load balancers can create ongoing charges.

---

## 3. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Source control | Git, GitHub | Application and GitOps repositories |
| CI | Jenkins | Build, test, scan and publish |
| Code quality | SonarQube | Static code analysis |
| Container | Docker | Build application image |
| Image security | Trivy | Scan image vulnerabilities |
| Registry | Amazon ECR | Store versioned images |
| Infrastructure | Terraform | Provision AWS resources |
| Cloud | AWS VPC, EC2, IAM | Network, Jenkins host and permissions |
| Kubernetes | Amazon EKS | Container orchestration |
| CD / GitOps | Argo CD | Reconcile cluster from Git |
| Ingress | AWS Load Balancer Controller | ALB ingress |
| Metrics | Prometheus | Collect metrics |
| Dashboards | Grafana | Visualize metrics |
| Alerting | Alertmanager | Route alerts |

---

## 4. Repository Design

Use two GitHub repositories so application code and deployment configuration have separate responsibilities.

### Repository 1: `aws-devsecops-application`

```text
aws-devsecops-application/
├── app/
│   ├── app.py
│   └── requirements.txt
├── tests/
│   └── test_app.py
├── Dockerfile
├── .dockerignore
├── Jenkinsfile
├── sonar-project.properties
└── README.md
```

### Repository 2: `aws-devsecops-gitops`

```text
aws-devsecops-gitops/
├── apps/
│   └── demo-app/
│       ├── namespace.yaml
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── ingress.yaml
│       ├── hpa.yaml
│       └── kustomization.yaml
├── argocd/
│   └── application.yaml
└── monitoring/
    └── README.md
```

### Optional infrastructure repository

```text
aws-devsecops-infrastructure/
├── terraform/
│   ├── versions.tf
│   ├── providers.tf
│   ├── variables.tf
│   ├── main.tf
│   ├── outputs.tf
│   └── terraform.tfvars.example
└── README.md
```

Do not commit `.tfstate`, `.tfstate.backup`, `.terraform/`, private keys, kubeconfig files, AWS credentials, passwords or real `terraform.tfvars`.

---

## 5. Prerequisites

### Local workstation

Install:

- Git
- AWS CLI v2
- Terraform
- kubectl
- Docker
- eksctl (optional; this guide uses Terraform for infrastructure)
- Helm
- Python 3 (for the sample application)

Verify installations:

```bash
git --version
aws --version
terraform version
kubectl version --client
docker --version
helm version
```

### AWS account preparation

1. Use an IAM Identity Center user or a dedicated IAM role/user with only the permissions needed for this lab.
2. Enable MFA.
3. Configure AWS billing alerts and a budget before creating resources.
4. Choose one AWS region and use it consistently. Example below: `ap-south-1` (Mumbai).
5. Never paste AWS access keys, secret keys, passwords or tokens into GitHub or this README.

Configure the CLI:

```bash
aws configure
aws sts get-caller-identity
aws configure get region
```

If using IAM Identity Center:

```bash
aws configure sso
aws sso login --profile devops-lab
export AWS_PROFILE=devops-lab
```

Set shell variables (change names to globally unique values):

```bash
export AWS_REGION=ap-south-1
export PROJECT=devsecops-platform
export ECR_REPOSITORY=demo-app
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export ECR_URI=${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPOSITORY}
```

---

## 6. Phase 1 - Create the Sample Application

This guide uses a small Python Flask API so the delivery pipeline stays easy to understand. You can replace it with your own application later.

`app/app.py`:

```python
from flask import Flask, jsonify
import os

app = Flask(__name__)

@app.get("/")
def home():
    return jsonify({
        "service": "devsecops-demo",
        "message": "Deployed on Amazon EKS",
        "version": os.getenv("APP_VERSION", "local")
    })

@app.get("/health")
def health():
    return jsonify({"status": "healthy"}), 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8080)
```

`app/requirements.txt`:

```text
Flask==3.1.0
gunicorn==23.0.0
```

`tests/test_app.py`:

```python
from app.app import app

def test_home():
    client = app.test_client()
    response = client.get("/")
    assert response.status_code == 200
    assert response.json["service"] == "devsecops-demo"

def test_health():
    client = app.test_client()
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json["status"] == "healthy"
```

`Dockerfile`:

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    APP_VERSION=container

WORKDIR /app

RUN addgroup --system app && adduser --system --ingroup app app

COPY app/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ ./app/

USER app
EXPOSE 8080

CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "2", "app.app:app"]
```

`.dockerignore`:

```text
.git
.venv
__pycache__
.pytest_cache
.env
*.pyc
```

Test locally:

```bash
python -m pip install -r app/requirements.txt pytest
python -m pytest -q
docker build -t demo-app:local .
docker run --rm -p 8080:8080 demo-app:local
```

Open `http://localhost:8080` and `http://localhost:8080/health`.

Commit the application:

```bash
git init
git add .
git commit -m "feat: add containerized demo application"
git branch -M main
git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/aws-devsecops-application.git
git push -u origin main
```

---

## 7. Phase 2 - Provision AWS Infrastructure with Terraform

### 7.1 Terraform state

For a team-style setup, use a remote S3 backend with state locking. Create the S3 bucket and enable versioning and encryption. Follow the current Terraform AWS provider documentation for the backend and locking configuration. Do not store state in the Git repository.

Example bucket creation (choose a globally unique name):

```bash
aws s3api create-bucket \
  --bucket <UNIQUE-TERRAFORM-STATE-BUCKET> \
  --region $AWS_REGION \
  --create-bucket-configuration LocationConstraint=$AWS_REGION

aws s3api put-bucket-versioning \
  --bucket <UNIQUE-TERRAFORM-STATE-BUCKET> \
  --versioning-configuration Status=Enabled

aws s3api put-public-access-block \
  --bucket <UNIQUE-TERRAFORM-STATE-BUCKET> \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

aws s3api put-bucket-encryption \
  --bucket <UNIQUE-TERRAFORM-STATE-BUCKET> \
  --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
```

### 7.2 Infrastructure to create

Terraform should create:

- Custom VPC with at least two Availability Zones.
- Public and private subnets.
- Internet Gateway and route tables.
- NAT Gateway only if required by your design and budget.
- Amazon EKS cluster and managed node group.
- ECR repository.
- IAM roles and policies for EKS, node group and Jenkins.
- Security groups with restricted ingress.
- Optional EC2 instance for Jenkins.

Use maintained Terraform modules or current AWS provider resources. Pin provider/module versions and review changes before applying.

### 7.3 Terraform workflow

From the infrastructure repository:

```bash
cd terraform
terraform fmt -recursive
terraform init
terraform validate
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
```

Save outputs:

```bash
terraform output
```

Never run `terraform apply -auto-approve` blindly in a real account. Inspect the plan first.

### 7.4 EKS access

After EKS is provisioned, configure kubeconfig using the actual cluster name from Terraform output:

```bash
aws eks update-kubeconfig \
  --region $AWS_REGION \
  --name <EKS_CLUSTER_NAME>

kubectl get nodes
kubectl get namespaces
```

Expected result: worker nodes report `Ready`. If access is denied, verify the IAM principal has been granted EKS access through the cluster access configuration / access entries.

---

## 8. Phase 3 - Create ECR Repository

If Terraform has not already created ECR, create it:

```bash
aws ecr create-repository \
  --repository-name $ECR_REPOSITORY \
  --image-scanning-configuration scanOnPush=true \
  --encryption-configuration encryptionType=AES256 \
  --region $AWS_REGION
```

Authenticate Docker:

```bash
aws ecr get-login-password --region $AWS_REGION \
  | docker login --username AWS --password-stdin \
    ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com
```

Build, tag and push a test image:

```bash
docker build -t ${ECR_REPOSITORY}:test .
docker tag ${ECR_REPOSITORY}:test ${ECR_URI}:test
docker push ${ECR_URI}:test
```

Verify:

```bash
aws ecr describe-images \
  --repository-name $ECR_REPOSITORY \
  --region $AWS_REGION
```

Use immutable, unique tags (for example, a Git commit SHA) in the real pipeline. Avoid relying on `latest` for deployment traceability.

---

## 9. Phase 4 - Install Jenkins

For this portfolio design, Jenkins runs on a dedicated EC2 instance. In a more hardened environment, use private access through SSM Session Manager or a VPN rather than exposing the Jenkins UI to the public internet.

### 9.1 EC2 design

- Use a supported Amazon Linux image.
- Attach an instance profile with only required ECR permissions and the minimum GitOps update permissions.
- Restrict inbound administration to your IP or use SSM.
- Store Jenkins secrets in Jenkins Credentials or AWS Secrets Manager.
- Keep Jenkins controller executors low; use isolated agents for builds.

Install Java and Jenkins following the official Jenkins installation instructions for the chosen operating system and current LTS release. Do not copy old repository commands from outdated tutorials.

After installation, verify:

```bash
sudo systemctl status jenkins
sudo systemctl enable jenkins
```

Retrieve the initial setup password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Complete the setup in the browser through your restricted access path.

### 9.2 Jenkins plugins

Install only required, maintained plugins:

- Pipeline
- Git
- Credentials Binding
- Docker Pipeline (if using Docker on the agent)
- SonarQube Scanner
- AWS Credentials (only if needed)
- JUnit

Configure:

1. GitHub repository connection.
2. SonarQube server and token in Jenkins Credentials.
3. AWS access through an EC2 instance role where possible.
4. GitOps repository credential with write access limited to that repository.
5. A webhook or polling trigger for the application repository.

Do not put credentials directly in `Jenkinsfile`.

---

## 10. Phase 5 - Configure SonarQube and Trivy

### SonarQube

Run SonarQube using a supported deployment method and a supported database configuration. For a lab, a container deployment may be used, but do not treat a single-container, single-instance setup as production-ready.

`sonar-project.properties`:

```properties
sonar.projectKey=devsecops-demo
sonar.projectName=DevSecOps Demo
sonar.sources=app
sonar.tests=tests
sonar.python.version=3.12
```

Configure the SonarQube token in Jenkins Credentials as a secret text credential. Configure a quality gate and fail the pipeline when the gate fails.

### Trivy

Install Trivy on the Jenkins build agent using the official installation instructions. Scan the built image:

```bash
trivy image --exit-code 1 --severity HIGH,CRITICAL ${ECR_URI}:${IMAGE_TAG}
```

For an initial learning run, you may report findings without failing the pipeline, then switch to a blocking policy after fixing known issues. Document any accepted risk and never silently ignore critical findings.

---

## 11. Phase 6 - Build the Jenkins CI Pipeline

The pipeline performs:

1. Checkout.
2. Unit tests.
3. SonarQube analysis and quality gate.
4. Docker build.
5. Trivy image scan.
6. ECR authentication and push.
7. Update GitOps image tag and push the GitOps commit.

Example `Jenkinsfile` (adapt tool names, credentials IDs and agent setup to your Jenkins installation):

```groovy
pipeline {
  agent any

  options {
    timestamps()
    disableConcurrentBuilds()
  }

  environment {
    AWS_REGION = 'ap-south-1'
    ECR_REPOSITORY = 'demo-app'
    AWS_ACCOUNT_ID = credentials('aws-account-id')
    IMAGE_TAG = "${GIT_COMMIT.take(7)}"
    GITOPS_REPO = 'https://github.com/<YOUR_GITHUB_USERNAME>/aws-devsecops-gitops.git'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Unit Tests') {
      steps {
        sh '''
          python3 -m pip install -r app/requirements.txt pytest
          python3 -m pytest -q --junitxml=test-results.xml
        '''
      }
      post {
        always {
          junit 'test-results.xml'
        }
      }
    }

    stage('SonarQube Analysis') {
      steps {
        withSonarQubeEnv('sonarqube-server') {
          sh 'sonar-scanner'
        }
      }
    }

    stage('Build Image') {
      steps {
        sh '''
          docker build \
            --label org.opencontainers.image.revision=$GIT_COMMIT \
            -t $ECR_REPOSITORY:$IMAGE_TAG .
        '''
      }
    }

    stage('Trivy Scan') {
      steps {
        sh 'trivy image --exit-code 1 --severity HIGH,CRITICAL $ECR_REPOSITORY:$IMAGE_TAG'
      }
    }

    stage('Push to ECR') {
      steps {
        sh '''
          aws ecr get-login-password --region $AWS_REGION \
            | docker login --username AWS --password-stdin \
              $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com

          docker tag $ECR_REPOSITORY:$IMAGE_TAG \
            $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY:$IMAGE_TAG

          docker push \
            $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY:$IMAGE_TAG
        '''
      }
    }

    stage('Update GitOps Repository') {
      steps {
        withCredentials([usernamePassword(
          credentialsId: 'gitops-repo-credentials',
          usernameVariable: 'GIT_USER',
          passwordVariable: 'GIT_TOKEN'
        )]) {
          sh '''
            rm -rf gitops-work
            git clone https://${GIT_USER}:${GIT_TOKEN}@github.com/<YOUR_GITHUB_USERNAME>/aws-devsecops-gitops.git gitops-work
            cd gitops-work
            sed -i "s|image: .*|image: $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY:$IMAGE_TAG|" apps/demo-app/deployment.yaml
            git config user.email "jenkins@example.invalid"
            git config user.name "Jenkins CI"
            git add apps/demo-app/deployment.yaml
            git commit -m "deploy: update demo-app to $IMAGE_TAG"
            git push origin main
          '''
        }
      }
    }
  }

  post {
    always {
      cleanWs()
    }
  }
}
```

**Pipeline notes:**

- Replace every `<YOUR_GITHUB_USERNAME>` placeholder.
- Create the `aws-account-id` credential as a secret text credential containing your AWS account ID, or use a safer environment/role-based approach.
- Prefer a GitHub App or narrowly scoped fine-grained token for the GitOps repository. Do not use a personal token with broad permissions.
- The sample `sed` expression assumes one image line in the deployment manifest. Use `yq` or a Kustomize image transformer for more complex repositories.
- Ensure the Jenkins agent has Python, Docker, AWS CLI, Trivy and Sonar Scanner installed.
- Use a dedicated, isolated build agent. Do not give untrusted pull-request builds access to production credentials.
- Configure a SonarQube quality gate wait step before publishing if your pipeline requires a blocking gate.

---

## 12. Phase 7 - Create Kubernetes Manifests

Create the GitOps repository and add the following files.

`apps/demo-app/namespace.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: demo-app
```

`apps/demo-app/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-app
  namespace: demo-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-app
  template:
    metadata:
      labels:
        app: demo-app
    spec:
      containers:
        - name: demo-app
          image: <AWS_ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/demo-app:<IMAGE_TAG>
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /health
              port: http
            initialDelaySeconds: 15
            periodSeconds: 20
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
```

`apps/demo-app/service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: demo-app
  namespace: demo-app
spec:
  type: ClusterIP
  selector:
    app: demo-app
  ports:
    - name: http
      port: 80
      targetPort: http
```

`apps/demo-app/hpa.yaml`:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: demo-app
  namespace: demo-app
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: demo-app
  minReplicas: 2
  maxReplicas: 6
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

`apps/demo-app/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
  - deployment.yaml
  - service.yaml
  - hpa.yaml
```

Use the actual ECR image URI and a real image tag in `deployment.yaml`. Do not leave the placeholders in a live deployment.

### ECR image pull permissions

Configure the EKS worker node role to have the required ECR pull permissions (normally the EKS worker-node policy set includes ECR read access). If using Fargate or a different node identity model, configure the corresponding execution role. Do not put registry passwords in Kubernetes manifests.

---

## 13. Phase 8 - Install Argo CD and Connect GitOps

Install Argo CD in its own namespace:

```bash
kubectl create namespace argocd
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd
```

For a lab-only local access method:

```bash
kubectl port-forward svc/argocd-server -n argocd 8081:443
```

Open `https://localhost:8081`. Retrieve the initial admin password:

```bash
kubectl get secret argocd-initial-admin-secret \
  -n argocd -o jsonpath="{.data.password}" | base64 -d
```

Change the initial password after login. Do not expose the Argo CD admin endpoint publicly without authentication, TLS and network restrictions.

`argocd/application.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: demo-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<YOUR_GITHUB_USERNAME>/aws-devsecops-gitops.git
    targetRevision: main
    path: apps/demo-app
  destination:
    server: https://kubernetes.default.svc
    namespace: demo-app
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

Apply:

```bash
kubectl apply -f argocd/application.yaml
kubectl get applications -n argocd
```

For a private GitOps repository, configure repository credentials securely in Argo CD. Do not commit credentials to the repository.

**GitOps flow:** Jenkins updates the image tag in Git. Argo CD detects the change and reconciles the cluster. Avoid having Jenkins directly run `kubectl apply` for the application; Git should remain the deployment source of truth.

---

## 14. Phase 9 - Expose the Application with AWS Load Balancer Controller

Use AWS Load Balancer Controller to provision an ALB from Kubernetes Ingress resources.

High-level steps:

1. Associate an IAM OIDC provider with the EKS cluster.
2. Create a dedicated IAM policy for the controller using the current official AWS policy document.
3. Create a Kubernetes service account with IAM Roles for Service Accounts (IRSA), or use EKS Pod Identity if that is your chosen supported approach.
4. Install the controller using the official Helm chart and the correct cluster name, VPC ID, region and service account.
5. Verify controller pods and events before creating Ingress.

Example Helm installation (after IAM and service account are correctly configured):

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update

helm upgrade --install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=<EKS_CLUSTER_NAME> \
  --set region=$AWS_REGION \
  --set vpcId=<VPC_ID> \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

`apps/demo-app/ingress.yaml` (adjust certificate, hostname and subnet/security-group configuration for your environment):

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-app
  namespace: demo-app
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP":80}]'
spec:
  ingressClassName: alb
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: demo-app
                port:
                  number: 80
```

For a public-facing deployment, configure HTTPS with AWS Certificate Manager, a DNS name, secure listener policies and appropriate WAF/network controls. Do not treat plain HTTP as production-ready.

After Argo CD syncs the Ingress:

```bash
kubectl get ingress -n demo-app
kubectl describe ingress demo-app -n demo-app
```

Use the ALB hostname shown by Kubernetes to test the application.

---

## 15. Phase 10 - Monitoring with Prometheus and Grafana

Install the community `kube-prometheus-stack` Helm chart for a learning environment:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

kubectl create namespace monitoring

helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring
```

Verify:

```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

For temporary Grafana access:

```bash
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80
```

Retrieve the chart-created admin password from the Kubernetes secret (secret name can vary by release/chart version):

```bash
kubectl get secrets -n monitoring
```

Do not publish Grafana publicly without authentication, TLS and access controls.

### Suggested dashboards

- Kubernetes cluster health.
- Node CPU and memory.
- Pod CPU and memory.
- Pod restarts and failed deployments.
- Application request rate and error rate (add application instrumentation if you want application-level metrics).
- HPA desired vs current replicas.

### Alert examples

- Pod restart count increasing.
- Deployment has unavailable replicas.
- Node NotReady.
- CPU or memory utilization remains high.
- Application health endpoint fails.

Configure Alertmanager receivers only after testing delivery. Keep webhook URLs and notification credentials in Kubernetes Secrets or a secrets manager.

---

## 16. Phase 11 - Validate the Complete CI/CD Flow

Perform this test from end to end:

1. Change the API response or version in `app/app.py`.
2. Commit and push to the application repository.
3. Confirm that the GitHub webhook triggers Jenkins.
4. Confirm unit tests pass.
5. Confirm SonarQube analysis and quality gate result.
6. Confirm Trivy scan result.
7. Confirm a unique image tag is pushed to ECR.
8. Confirm Jenkins updates the image tag in the GitOps repository.
9. Confirm Argo CD detects the commit and syncs.
10. Confirm the EKS Deployment uses the new image.
11. Open the ALB URL and verify the new response.
12. Confirm metrics appear in Prometheus and Grafana.

Useful commands:

```bash
kubectl get pods -n demo-app
kubectl get deployments -n demo-app
kubectl get hpa -n demo-app
kubectl get ingress -n demo-app
kubectl describe application demo-app -n argocd
kubectl rollout status deployment/demo-app -n demo-app
kubectl logs deployment/demo-app -n demo-app
```

---

## 17. Phase 12 - Test Autoscaling and Rollback

### HPA test

Install a load generator only in a controlled test environment. Watch the HPA:

```bash
kubectl get hpa -n demo-app --watch
kubectl get pods -n demo-app --watch
```

HPA needs metrics-server and valid CPU requests. Verify:

```bash
kubectl top nodes
kubectl top pods -n demo-app
```

Do not generate heavy traffic against a public endpoint or incur unexpected cloud costs.

### Rollback test

With GitOps, the preferred rollback is to revert the GitOps commit that changed the image tag:

```bash
git log --oneline
git revert <DEPLOYMENT_COMMIT_SHA>
git push origin main
```

Argo CD will reconcile the previous manifest version. Verify the running image and application response. Document the rollback time and outcome.

---

## 18. Security Best Practices

- Use IAM roles and short-lived credentials instead of long-lived access keys wherever possible.
- Enable MFA and least-privilege IAM.
- Keep EKS worker nodes in private subnets.
- Restrict the EKS API endpoint to trusted networks where practical.
- Use IRSA / EKS Pod Identity for AWS access from workloads.
- Scan images with Trivy and enable ECR image scanning.
- Use non-root containers and resource requests/limits.
- Keep secrets out of Git; use AWS Secrets Manager or another approved secret store.
- Enable encryption at rest and TLS in transit.
- Patch Jenkins, agents, Kubernetes add-ons and container base images.
- Restrict Jenkins and Argo CD administration interfaces.
- Protect `main` branches with pull requests and required checks.
- Do not expose dashboards, cluster APIs or admin panels to the whole internet.
- Review CloudTrail and AWS security findings.

---

## 19. Troubleshooting

| Symptom | Checks |
|---|---|
| `kubectl` unauthorized | Check active AWS identity, EKS access entry and kubeconfig context |
| Nodes not Ready | Check node group health, subnet routing, node IAM role and security groups |
| Pod `ImagePullBackOff` | Check ECR URI/tag, node role ECR pull permissions and image architecture |
| Jenkins cannot push ECR | Check EC2 instance role, region, repository policy and ECR login |
| Argo CD OutOfSync | Check Git URL, branch, manifest path, YAML validity and sync events |
| ALB not created | Check controller logs, IAM policy, subnet discovery tags and ingress events |
| HPA shows unknown metrics | Check metrics-server, resource requests and `kubectl top` |
| SonarQube stage fails | Check scanner installation, server URL, token credential and quality gate |
| Trivy stage fails | Review the vulnerability report, base image and severity policy |

Useful diagnostics:

```bash
kubectl get events -A --sort-by=.lastTimestamp
kubectl describe pod <POD_NAME> -n <NAMESPACE>
kubectl logs <POD_NAME> -n <NAMESPACE>
kubectl get nodes -o wide
kubectl get pods -A
aws eks describe-cluster --name <EKS_CLUSTER_NAME> --region $AWS_REGION
```

---

## 20. Cost Management and Cleanup

AWS resources such as EKS control planes, EC2, NAT Gateways, ALBs, EBS volumes, data transfer and public IPv4 addresses can incur charges even when the application is idle. Check current AWS pricing for your region before deployment. Set a budget and billing alerts first.

### Cost-control checklist

- Use small, suitable instance types for a learning environment.
- Keep the node count and autoscaling maximum low.
- Avoid leaving NAT Gateways and ALBs running when not testing.
- Use log retention limits.
- Delete unused EBS volumes, snapshots and load balancers.
- Do not assume stopping an EC2 instance removes all charges.
- Review AWS Cost Explorer after each lab session.

### Cleanup order

1. Delete the Argo CD Application / Kubernetes Ingress and application resources.
2. Uninstall monitoring and Argo CD if no longer needed.
3. Delete the EKS cluster and managed node groups through Terraform.
4. Delete Jenkins EC2 and attached resources through Terraform.
5. Delete ECR images and repository if no longer needed.
6. Delete VPC dependencies such as NAT Gateways, load balancers, EIPs and unattached volumes.
7. Keep or delete the Terraform state bucket deliberately; do not delete state before infrastructure cleanup is complete.

If Terraform manages all infrastructure:

```bash
cd terraform
terraform plan -destroy
terraform destroy
```

Inspect the destroy plan carefully. Do not manually delete Terraform-managed resources first unless you understand how to reconcile the state.

---

## 21. Screenshots and Evidence for GitHub

Create a folder called `docs/images/` and add your own screenshots after the project is running. Use clear, readable screenshots with no credentials, tokens, account IDs or private IP information visible.

Recommended evidence:

| Filename | Screenshot to capture |
|---|---|
| `architecture.png` | Final architecture diagram |
| `jenkins-pipeline.png` | Successful Jenkins pipeline stages |
| `sonarqube-quality-gate.png` | SonarQube project and quality gate |
| `trivy-scan.png` | Trivy scan summary |
| `ecr-image.png` | ECR repository with versioned image |
| `eks-nodes.png` | EKS nodes in Ready state |
| `argocd-sync.png` | Argo CD application Synced / Healthy |
| `application-alb.png` | Running application through ALB |
| `grafana-dashboard.png` | Kubernetes monitoring dashboard |
| `hpa-scaling.png` | HPA replica count changing during test |

After adding screenshots, embed them in this README. Example:

```markdown
## Jenkins Pipeline
![Jenkins Pipeline](docs/images/jenkins-pipeline.png)

## Argo CD Deployment
![Argo CD](docs/images/argocd-sync.png)

## Grafana Monitoring
![Grafana](docs/images/grafana-dashboard.png)
```

Do not use fabricated screenshots. Real evidence from your own AWS account makes the project credible.

---

## 22. Resume-Ready Project Description

Use this only after you have actually implemented and verified the listed components.

**Project: Enterprise-Grade AWS DevSecOps & GitOps Platform**

- Designed and provisioned AWS infrastructure using Terraform, including VPC networking, IAM, Amazon EKS and ECR.
- Built an automated Jenkins CI pipeline for application testing, SonarQube code analysis, Trivy vulnerability scanning and Docker image publishing.
- Implemented GitOps-based continuous delivery using Argo CD to deploy versioned container images to Amazon EKS.
- Configured Kubernetes health probes, resource limits, rolling updates and Horizontal Pod Autoscaler for application resilience.
- Integrated Prometheus and Grafana for cluster monitoring, dashboards and operational visibility.
- Applied least-privilege IAM, private networking, secrets management and documented rollback and cleanup procedures.

**Do not claim tools or features you did not deploy.** If you only completed the local demo, describe it as a lab implementation rather than a production deployment.

---

## 23. Interview Talking Points

Be prepared to explain:

1. Why did you separate CI (Jenkins) and CD (Argo CD)?
2. How does Argo CD detect and reconcile Git changes?
3. How does Jenkins authenticate to ECR without hard-coded AWS keys?
4. How does an EKS worker node pull a private ECR image?
5. What is the difference between a readiness probe and a liveness probe?
6. How does HPA decide to scale pods?
7. What happens when a Trivy scan finds a critical vulnerability?
8. How would you roll back a bad deployment using GitOps?
9. How are public and private subnets used in this architecture?
10. Which AWS resources continue to cost money when the application is idle?

---

## 24. Completion Checklist

- [ ] Application runs locally and tests pass.
- [ ] Application repository is pushed to GitHub.
- [ ] Terraform provisions the AWS network and EKS infrastructure.
- [ ] ECR repository is created and receives versioned images.
- [ ] Jenkins pipeline builds and tests the application.
- [ ] SonarQube analysis and quality gate are configured.
- [ ] Trivy scans the container image.
- [ ] Jenkins updates the GitOps repository.
- [ ] Argo CD deploys the application to EKS.
- [ ] ALB exposes the application securely over HTTPS.
- [ ] HPA and metrics-server are verified.
- [ ] Prometheus and Grafana dashboards show real metrics.
- [ ] Rollback has been tested.
- [ ] Screenshots and architecture evidence are added.
- [ ] AWS resources are cleaned up after testing.

---

## 25. Official Documentation

Always check current versions and installation instructions before running commands.

- [Amazon EKS Documentation](https://docs.aws.amazon.com/eks/)
- [Amazon ECR Documentation](https://docs.aws.amazon.com/ecr/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Jenkins Documentation](https://www.jenkins.io/doc/)
- [Argo CD Documentation](https://argo-cd.readthedocs.io/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)
- [Trivy Documentation](https://trivy.dev/)
- [SonarQube Documentation](https://docs.sonarsource.com/)

---

## Author

**Your Name:** `<YOUR_NAME>`  
**GitHub:** `https://github.com/<YOUR_GITHUB_USERNAME>`  
**Project:** Enterprise-Grade AWS DevSecOps & GitOps Platform

> Built as a hands-on cloud and DevOps portfolio project. Update this README with your actual AWS region, architecture choices, repository links, deployment URL (if safe to share), test evidence and screenshots.
'''

out = "/mnt/data/README_AWS_DevSecOps_GitOps_Project.md"
pypandoc.convert_text(md, 'md', format='md', outputfile=out, extra_args=['--standalone'])
print(out, os.path.getsize(out))
