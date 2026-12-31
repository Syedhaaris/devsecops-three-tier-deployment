[DevSecOps-Project.md](https://github.com/user-attachments/files/37063884/DevSecOps-Project.md)
I have organized your complete DevSecOps practical into a step-by-step revision document. I have retained your commands, configurations, Jenkins pipeline scripts, credentials, folder names, deployment sequence, verification commands, and cleanup steps.

I have also filled in the three missing security-group configurations you asked about and added important explanations so you can repeat the project independently.

# **DevSecOps Three-Tier Application Deployment**

Complete practical documentation · AWS EC2 · Jenkins · SonarQube · Docker · Trivy · OWASP · Kubernetes · kOps

# DEVSECOPS PROJECT: THREE-TIER APPLICATION DEPLOYMENT

## 1. PROJECT OBJECTIVE

The objective of this project is to deploy a Three-Tier Web Application using DevSecOps practices.

The project uses:

- AWS EC2 – Infrastructure
- Jenkins – CI/CD automation
- Docker – Containerization
- SonarQube – Static code analysis
- OWASP Dependency-Check – Dependency vulnerability scanning
- Trivy – Filesystem and Docker image vulnerability scanning
- Docker Hub – Container image repository
- Kubernetes – Application deployment and orchestration
- kOps – Kubernetes cluster creation and management
- AWS S3 – Kubernetes cluster state storage

### Overall Project Workflow

1. Launch three EC2 instances.
2. Install and configure Jenkins.
3. Install Jenkins plugins and tools.
4. Install and configure SonarQube.
5. Install Trivy.
6. Configure Jenkins with SonarQube.
7. Configure Docker Hub credentials.
8. Create Jenkins folders and pipelines.
9. Install AWS CLI, kOps and kubectl.
10. Create an S3 bucket for kOps.
11. Create a Kubernetes cluster.
12. Create the Kubernetes namespace.
13. Configure Kubernetes credentials in Jenkins.
14. Deploy the database.
15. Deploy the backend.
16. Verify backend connectivity.
17. Configure the frontend API endpoint.
18. Deploy the frontend.
19. Verify the complete application.
20. Verify the database.
21. Delete the Kubernetes cluster to avoid unnecessary AWS charges.

---

# PART 1: AWS INFRASTRUCTURE SETUP

## 2. Launch Three EC2 Instances

All three EC2 instances use Ubuntu.

### EC2 Instance 1: Jenkins-Machine

Configuration:

- Name: Jenkins-Machine
- AMI: Ubuntu
- Instance Type: t2.large
- Storage: 20 GB
- Volume Type: gp3
- Security Group: Create a new security group.

### Jenkins-Machine Security Group

Add these inbound rules:

| Type       | Port | Source |
| ---------- | ---- | ------ |
| SSH        | 22   | My IP  |
| Custom TCP | 8080 | My IP  |

Purpose:

- Port 22: SSH connection to Jenkins-Machine.
- Port 8080: Access Jenkins through a browser.

For Jenkins access from another trusted EC2 instance, you can additionally allow port 8080 from that instance's security group.

### EC2 Instance 2: SonarQube-Server

Configuration:

- Name: SonarQube-Server
- AMI: Ubuntu
- Instance Type: t2.medium
- Storage: 15 GB
- Volume Type: gp3
- Security Group: Create a new security group.

### SonarQube-Server Security Group

Add these inbound rules:

| Type       | Port | Source                         |
| ---------- | ---- | ------------------------------ |
| SSH        | 22   | My IP                          |
| Custom TCP | 9000 | Jenkins-Machine Security Group |
| Custom TCP | 9000 | My IP (for browser access)     |

Purpose:

- Port 22: SSH connection.
- Port 9000: SonarQube web interface.
- Jenkins needs access to SonarQube on port 9000.

### EC2 Instance 3: K8S-Workstation

Configuration:

- Name: K8S-Workstation
- AMI: Ubuntu
- Instance Type: t2.medium
- Storage: 20 GB
- Volume Type: gp3
- Security Group: Create a new security group.

I also attached an IAM role to this EC2 instance with Administrator access.

### K8S-Workstation Security Group

Add these inbound rules:

| Type | Port | Source |
| ---- | ---- | ------ |
| SSH  | 22   | My IP  |

Purpose:

- Port 22: SSH connection to K8S-Workstation.

No inbound Kubernetes application ports are required on this workstation because the Kubernetes cluster is created separately by kOps.

### Important Security Note

For all three security groups:

- Keep outbound traffic enabled as required for package downloads, Docker Hub, AWS APIs and other external services.
- Avoid opening SSH (22) to 0.0.0.0/0.
- Do not expose Jenkins (8080) or SonarQube (9000) publicly without access restrictions.
- Prefer security-group references for communication between EC2 instances.

---

# PART 2: JENKINS INSTALLATION

## 3. Connect to Jenkins-Machine

Connect to the Jenkins-Machine EC2 instance using SSH.

Run the following commands.

### Step 1: Update Ubuntu

```
sudo apt-get update -y
```

### Step 2: Install Docker

```
sudo apt install docker.io -y
```

### Step 3: Give the current user access to Docker socket

```
sudo chown $USER /var/run/docker.sock
```

### Step 4: Verify Docker

```
docker ps
```

Docker should now be installed.

Note: Changing Docker socket ownership is a lab shortcut. Access to the Docker socket effectively grants root-level privileges. A more controlled setup uses Docker group membership and appropriate permissions.

## 4. Install Jenkins

### Step 1: Open Jenkins Official Website

Open a browser and search:

```
jenkins.io
```

Navigate to:

Download Jenkins → Debian/Ubuntu.

### Step 2: Install Java (JDK)

Jenkins runs on a Java environment.

Copy the Java installation commands from the official Jenkins Ubuntu/Debian installation instructions.

Execute those commands on Jenkins-Machine.

### Step 3: Install Jenkins

Navigate to the Long Term Support (LTS) installation instructions.

Copy the Jenkins installation commands and execute them on Jenkins-Machine.

Jenkins will be installed successfully.

## 5. Start and Enable Jenkins

Execute:

```
sudo systemctl start jenkins
```

```
sudo systemctl enable jenkins
```

Add Jenkins to the Docker group:

```
sudo usermod -aG docker jenkins
```

Restart Jenkins:

```
sudo systemctl restart jenkins
```

## 6. Access Jenkins Through Browser

Copy the public IP address of Jenkins-Machine.

Open the browser:

```
http://JENKINS_PUBLIC_IP:8080
```

Jenkins will display the initial administrator password instructions.

### Retrieve Initial Jenkins Password

Copy the file path displayed on the Jenkins page.

Execute on Jenkins-Machine:

```
sudo cat <copied-path>
```

Example:

```
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Copy the generated password.

Paste it into the Jenkins browser page.

## 7. Customize Jenkins

Select:

**Install suggested plugins**

Wait until the installation completes.

## 8. Create First Admin User

Enter:

- Username
- Password
- Confirm password
- Full name
- Email address

Click Next and complete the remaining setup screens.

Jenkins server setup is now complete.

---

# PART 3: JENKINS PLUGIN INSTALLATION

## 9. Install Required Jenkins Plugins

Navigate to:

Manage Jenkins → Plugins.

Install the following plugins:

1. SonarQube Scanner
2. NodeJS Plugin
3. OWASP Dependency-Check
4. Docker
5. Docker Pipeline
6. docker-build-step
7. CloudBees Docker Build and Publish
8. Kubernetes
9. Kubernetes CLI

During installation, select:

**Restart Jenkins when installation is complete and no jobs are running.**

Wait for Jenkins to restart.

---

# PART 4: KUBECTL INSTALLATION ON JENKINS

## 10. Install kubectl on Jenkins-Machine

Execute:

### Step 1: Set kubectl version

```
export KUBECTL_VERSION=v1.29.2
```

### Step 2: Download kubectl

```
sudo curl --silent --location -o /usr/local/bin/kubectl https://storage.googleapis.com/kubernetes-release/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl
```

### Step 3: Provide executable permission

```
sudo chmod +x /usr/local/bin/kubectl
```

### Step 4: Verify installation

```
kubectl version
```

kubectl is now installed on Jenkins-Machine.

---

# PART 5: SONARQUBE INSTALLATION

## 11. Connect to SonarQube-Server

Connect to the SonarQube-Server EC2 instance using SSH.

### Step 1: Update Ubuntu

```
sudo apt-get update -y
```

### Step 2: Install Docker

```
sudo apt install docker.io -y
```

### Step 3: Give current user access to Docker socket

```
sudo chown $USER /var/run/docker.sock
```

### Step 4: Verify Docker

```
docker ps
```

### Step 5: Update package information

```
sudo apt-get update -y
```

### Step 6: Run SonarQube Container

```
docker run -d --name sonar -p 9000:9000 sonarqube:lts-community
```

Explanation:

- `docker run`: Creates and starts a container.
- `-d`: Runs the container in detached mode.
- `--name sonar`: Names the container sonar.
- `-p 9000:9000`: Maps host port 9000 to container port 9000.
- `sonarqube:lts-community`: SonarQube Community image.

### Step 7: Verify SonarQube Container

```
docker ps
```

## 12. Access SonarQube

Copy the public IP of SonarQube-Server.

Open:

```
http://SONARQUBE_PUBLIC_IP:9000
```

### Default Login Credentials

Username:

```
admin
```

Password:

```
admin
```

After login, SonarQube will ask you to change the password.

The password used in this practical was:

```
admin123
```

Important: This is a weak lab password. Use a strong, unique password in an actual deployment.

SonarQube is now installed and accessible.

---

# PART 6: TRIVY INSTALLATION

## 13. Install Trivy on Jenkins-Machine

Connect to Jenkins-Machine.

Installation reference:

[https://trivy.dev/v0.18.3/installation/](https://trivy.dev/v0.18.3/installation/)

### Step 1: Remove Existing Trivy Repository File

```
sudo rm -f /etc/apt/sources.list.d/trivy.list
```

### Step 2: Create APT Keyrings Directory

```
sudo mkdir -p /etc/apt/keyrings
```

### Step 3: Download Trivy Repository Public Key

```
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | \
  gpg --dearmor | sudo tee /etc/apt/keyrings/trivy.gpg > /dev/null
```

### Step 4: Add Trivy Repository

```
echo "deb [signed-by=/etc/apt/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb jammy main" | \
  sudo tee /etc/apt/sources.list.d/trivy.list
```

### Step 5: Update Package Information

```
sudo apt-get update
```

### Step 6: Install Trivy

```
sudo apt-get install trivy
```

Trivy is now installed on Jenkins-Machine.

---

# PART 7: CONFIGURE JENKINS TOOLS

## 14. Configure Global Tools

Open Jenkins in the browser.

Navigate to:

Manage Jenkins → Tools.

### A. SonarQube Scanner Installations

Click Add SonarQube Scanner.

Configure:

- Name: `SonarScanner`
- Version: Third last version from the latest available versions.

### B. NodeJS Installations

Click Add NodeJS.

Configure:

- Name: `Nodejs`
- Version: `NodeJS 20.19.6`

### C. Dependency-Check Installations

Click Add Dependency-Check.

Configure:

- Name: `DP-Check`
- Install automatically: Checked
- Selected: Install from github.com
- Version: `dependency-check 12.1.3`

Click Apply and Save.

---

# PART 8: SONARQUBE PROJECT CONFIGURATION

## 15. Create a SonarQube Project

Open the SonarQube server page.

Click:

Create Project → Manually.

Enter:

- Project Display Name: `three-tier`
- Project Key: `three-tier`
- Main Branch Name: `main`

Click Set Up.

The SonarQube project will be created successfully.

## 16. Generate SonarQube Token

Open the newly created `three-tier` project.

Click:

Locally.

Navigate to Provide a token.

Configure:

- Token Name: A suitable token name.
- Expires In: 30 days.

Click Generate.

Copy the generated token and keep it secure.

---

# PART 9: JENKINS SONARQUBE CREDENTIAL CONFIGURATION

## 17. Add SonarQube Token to Jenkins Credentials

Navigate to:

Manage Jenkins → Credentials.

Add Credentials.

Select:

Secret text.

Configure:

- Scope: Global
- Secret: Paste the generated SonarQube token.
- ID: `sonarqube`
- Description: `sonarqube`

Save the credentials.

## 18. Configure SonarQube Server in Jenkins

Navigate to:

Manage Jenkins → System.

Find:

SonarQube installations.

Configure:

- Name: `sonarqube`
- Server URL: `http://public-ip-of-SonarQube-Server:9000`
- Server authentication token: `sonarqube`

Here, select the Jenkins credential ID created in the previous step.

Click Apply and Save.

Jenkins is now connected to SonarQube.

---

# PART 10: DOCKER HUB CREDENTIAL CONFIGURATION

## 19. Add Docker Hub Credentials to Jenkins

Navigate to:

Manage Jenkins → Credentials → Add Credentials.

Select:

Username with password.

Configure:

- Username: Your Docker Hub account username.
- Password: Your Docker Hub account password.
- ID: `dockercreds`
- Description: `dockercreds`

Save the credentials.

These credentials will be used by Jenkins to authenticate with Docker Hub and push Docker images.

Security recommendation: Use a Docker Hub access token instead of your account password.

---

# PART 11: CREATE JENKINS FOLDERS

## 20. Create Production Environment Folder

Go to Jenkins Home Page.

Click:

New Item.

Configure:

- Item Name: `Prod Env`
- Item Type: Folder
- Display Name: `Prod Env`

Click Apply and Save.

## 21. Create Other Environment Folders

Again, create three folders:

1. `Pre-Prod Env`
2. `QA Env`
3. `Dev Env`

The Jenkins folder structure is now:

```
Jenkins
│
├── Prod Env
│   ├── Frontend
│   ├── Backend
│   └── Database
│
├── Pre-Prod Env
│
├── QA Env
│
└── Dev Env
```

---

# PART 12: CREATE FRONTEND PIPELINE

## 22. Create Frontend Pipeline

Navigate to:

Prod Env → New Item.

Configure:

- Item Name: `Frontend`
- Item Type: Pipeline

Open Configure.

### General Configuration

Check:

Discard old builds.

Configure:

- Days to keep builds: `1`
- Max of builds to keep: `1`

### Pipeline Script

Select Pipeline Script and paste:

```
pipeline {
    agent any
    tools {
        nodejs "Nodejs"
    }

    environment {
        SCANNER_HOME = tool 'SonarScanner'
        DOCKER_IMAGE = 'samirshaikh7/frontend:latest'
        NAMESPACE    = 'three-tier'
    }

    stages {
        stage('Clone') {
            steps {
                git branch: 'main', changelog: false, poll: false, url: 'https://github.com/samir-shaikh7/Three-Tier-Web-Application.git'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonarqube') {
                    sh """
                        ${SCANNER_HOME}/bin/sonar-scanner \
                          -Dsonar.projectKey=three-tier \
                          -Dsonar.sources=.
                    """
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir('Application-Code/frontend') {
                    sh 'npm install'
                }
            }
        }

        stage('OWASP FS SCAN') {
            steps {
                dependencyCheck additionalArguments: '--scan ./ --disableYarnAudit --disableNodeAudit --disableOssIndex', odcInstallation: 'DP-Check'
                dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
        }

        stage('TRIVY FS SCAN') {
            steps {
                dir('Application-Code/frontend') {
                    sh "trivy fs . > trivyfs_frontend.txt"
                }
            }
        }

        stage('Docker Build & Push Frontend') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'dockercreds', toolName: 'docker') {
                        dir('Application-Code/frontend') {
                            sh "docker build -t frontend ."
                            sh "docker tag frontend ${DOCKER_IMAGE}"
                            sh "docker push ${DOCKER_IMAGE}"
                        }
                    }
                }
            }
        }

        stage("TRIVY"){
            steps{
                sh "trivy image ${DOCKER_IMAGE} > trivyimage_frontend.txt"
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                script {
                    // Use Jenkins credential that stores your kubeconfig
                    withKubeConfig([credentialsId: 'test-kops-kubeconfig']) {
                        sh "kubectl apply -f Kubernetes-Manifests-file/Frontend/ -n ${NAMESPACE}"
                        sh "kubectl rollout restart deployment frontend -n ${NAMESPACE}"
                    }
                }
            }
        }
    }
}
```

Click Apply and Save.

### Frontend Pipeline Stages Explained

1. Clone: Clones the GitHub repository.
2. SonarQube Analysis: Performs static code analysis.
3. Build Frontend: Installs frontend dependencies using npm.
4. OWASP FS SCAN: Scans project dependencies for vulnerabilities.
5. TRIVY FS SCAN: Scans the frontend filesystem.
6. Docker Build & Push Frontend: Builds and pushes the frontend image to Docker Hub.
7. TRIVY: Scans the Docker image.
8. Deploy to Kubernetes: Applies frontend Kubernetes manifests and restarts the frontend deployment.

---

# PART 13: CREATE BACKEND PIPELINE

## 23. Create Backend Pipeline

Navigate to:

Prod Env → New Item.

Configure:

- Item Name: `Backend`
- Item Type: Pipeline

### General Configuration

Check:

Discard old builds.

Configure:

- Days to keep builds: `1`
- Max of builds to keep: `1`

### Pipeline Script

Paste:

```
pipeline {
    agent any
    tools {
        nodejs "Nodejs"
    }

    environment {
        DOCKER_IMAGE = 'samirshaikh7/backend:latest'
        NAMESPACE    = 'three-tier'
    }

    stages {
        stage('Clone') {
            steps {
                git branch: 'main', changelog: false, poll: false, url: 'https://github.com/samir-shaikh7/Three-Tier-Web-Application.git'
            }
        }

        stage('Build Backend') {
            steps {
                dir('Application-Code/backend') {
                    sh 'npm install'
                }
            }
        }

        stage('TRIVY FS SCAN') {
            steps {
                dir('Application-Code/backend') {
                    sh "trivy fs . > trivyfs_backend.txt"
                }
            }
        }

        stage('Docker Build & Push Backend') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'dockercreds', toolName: 'docker') {
                        dir('Application-Code/backend') {
                            sh "docker build -t backend ."
                            sh "docker tag backend ${DOCKER_IMAGE}"
                            sh "docker push ${DOCKER_IMAGE}"
                        }
                    }
                }
            }
        }

        stage("TRIVY"){
            steps{
                sh "trivy image ${DOCKER_IMAGE} > trivyimage_backend.txt"
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                script {
                    // Use Jenkins credential that stores your kubeconfig
                    withKubeConfig([credentialsId: 'test-kops-kubeconfig']) {
                        sh "kubectl apply -f Kubernetes-Manifests-file/Backend/ -n ${NAMESPACE}"
                    }
                }
            }
        }
    }
}
```

Click Apply and Save.

### Backend Pipeline Stages Explained

1. Clone: Clones the GitHub repository.
2. Build Backend: Installs backend dependencies using npm.
3. TRIVY FS SCAN: Scans the backend filesystem.
4. Docker Build & Push Backend: Builds and pushes the backend image to Docker Hub.
5. TRIVY: Scans the backend Docker image.
6. Deploy to Kubernetes: Applies backend Kubernetes manifests.

---

# PART 14: CREATE DATABASE PIPELINE

## 24. Create Database Pipeline

Navigate to:

Prod Env → New Item.

Configure:

- Item Name: `Database`
- Item Type: Pipeline

### General Configuration

Check:

Discard old builds.

Configure:

- Days to keep builds: `1`
- Max of builds to keep: `1`

### Pipeline Script

Paste:

```
pipeline {
    agent any
    environment {
        NAMESPACE    = 'three-tier'
    }

    stages {
        stage('Clone') {
            steps {
                git branch: 'main', changelog: false, poll: false, url: 'https://github.com/samir-shaikh7/Three-Tier-Web-Application.git'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                script {
                    // Use Jenkins credential that stores your kubeconfig
                    withKubeConfig([credentialsId: 'test-kops-kubeconfig']) {
                        sh "kubectl apply -f Kubernetes-Manifests-file/Database/ -n ${NAMESPACE}"
                    }
                }
            }
        }
    }
}
```

Click Apply and Save.

### Database Pipeline Stages Explained

1. Clone: Clones the GitHub repository.
2. Deploy to Kubernetes: Applies the database Kubernetes manifests to the three-tier namespace.

---

# PART 15: KUBERNETES WORKSTATION SETUP

## 25. Connect to K8S-Workstation

Connect to the K8S-Workstation EC2 instance using SSH.

## 26. Install AWS CLI

### Step 1: Update Ubuntu

```
sudo apt-get update -y
```

### Step 2: Download AWS CLI

```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
```

### Step 3: Install unzip

```
sudo apt install unzip
```

### Step 4: Extract AWS CLI

```
unzip awscliv2.zip
```

### Step 5: Install AWS CLI

```
sudo ./aws/install
```

AWS CLI is now installed.

You can verify it using:

```
aws --version
```

The EC2 IAM role with Administrator access provides AWS credentials to the instance through its instance profile.

## 27. Install kOps

### Step 1: Set kOps Version

```
export KOPS_VERSION=v1.28.4
```

### Step 2: Download kOps

```
curl -LO https://github.com/kubernetes/kops/releases/download/${KOPS_VERSION}/kops-linux-amd64
```

### Step 3: Give Executable Permission

```
chmod +x kops-linux-amd64
```

### Step 4: Move kOps to System Binary Directory

```
sudo mv kops-linux-amd64 /usr/local/bin/kops
```

### Step 5: Verify Installation

```
kops version
```

kOps is now installed.

## 28. Create S3 Bucket for kOps

### Step 1: Create S3 Bucket

```
aws s3 mb s3://sambucketkops
```

### Step 2: Verify S3 Bucket

```
aws s3 ls
```

### Step 3: Configure kOps State Store

```
export KOPS_STATE_STORE=s3://sambucketkops
```

The S3 bucket stores Kubernetes cluster state information managed by kOps.

## 29. Install kubectl on K8S-Workstation

### Step 1: Set kubectl Version

```
export KUBECTL_VERSION=v1.29.2
```

### Step 2: Download kubectl

```
sudo curl --silent --location -o /usr/local/bin/kubectl https://storage.googleapis.com/kubernetes-release/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl
```

### Step 3: Give Executable Permission

```
sudo chmod +x /usr/local/bin/kubectl
```

### Step 4: Verify Installation

```
kubectl version
```

kubectl is now installed.

---

# PART 16: CREATE KUBERNETES CLUSTER USING KOPS

## 30. Generate SSH Key

Execute:

```
cd ~
```

Generate SSH key:

```
ssh-keygen
```

Follow the prompts to generate the SSH key pair.

## 31. Set kOps State Store Again

```
export KOPS_STATE_STORE=s3://sambucketkops
```

This ensures that kOps uses the S3 bucket created earlier.

## 32. Create Kubernetes Cluster

Execute:

```
kops create cluster --name=test.k8s.local --zones=ap-south-1a,ap-south-1b --node-count=2 --node-size=t2.medium --master-size=t2.medium --node-volume-size=20 --master-volume-size=20 --yes
```

### Understand the Command

- `kops create cluster`: Creates a Kubernetes cluster.
- `--name=test.k8s.local`: Cluster name.
- `--zones=ap-south-1a,ap-south-1b`: AWS availability zones.
- `--node-count=2`: Creates two worker nodes.
- `--node-size=t2.medium`: Worker node instance type.
- `--master-size=t2.medium`: Master/control-plane instance type.
- `--node-volume-size=20`: Worker node storage in GB.
- `--master-volume-size=20`: Master storage in GB.
- `--yes`: Applies the cluster creation immediately.

kOps will create the required AWS infrastructure.

## 33. Kubernetes Master and Worker Node Security Group Rules

kOps creates the Kubernetes infrastructure and associated security groups.

The security rules below describe the access you need to allow. Check the actual kOps-created security groups before adding rules; do not create duplicate or conflicting rules blindly.

### A. Master / Control Plane Security Group

| Type        | Port | Source                          | Purpose                           |
| ----------- | ---- | ------------------------------- | --------------------------------- |
| SSH         | 22   | My IP                           | SSH administration                |
| HTTPS       | 443  | K8S-Workstation IP / Jenkins IP | Kubernetes API access             |
| All traffic | All  | Cluster security group          | Internal Kubernetes communication |

Port 443 is used by kubectl and other Kubernetes clients to communicate with the Kubernetes API server.

### B. Worker Node Security Group

| Type        | Port        | Source                      | Purpose                        |
| ----------- | ----------- | --------------------------- | ------------------------------ |
| SSH         | 22          | My IP                       | SSH administration             |
| Custom TCP  | 30000–32767 | Trusted application clients | Kubernetes NodePort services   |
| All traffic | All         | Cluster security group      | Internal cluster communication |

Your application uses:

- Backend NodePort: 30002
- Frontend NodePort: 30080

Therefore, those ports must be reachable from the clients accessing the application.

For a lab where you want browser access, you can allow 30002 and 30080 from your own public IP instead of opening the complete NodePort range.

### Important Kubernetes Security Notes

1. Allow internal cluster traffic between the control plane and workers using the cluster security group.
2. Restrict Kubernetes API port 443 to trusted administrative clients.
3. Do not open port 22 to everyone.
4. Do not expose the entire NodePort range to the internet unless genuinely required.
5. The exact additional Kubernetes control-plane and node communication ports depend on the kOps-generated security group configuration and Kubernetes networking implementation. Preserve the kOps-managed internal rules.

---

# PART 17: CREATE KUBERNETES NAMESPACE

## 34. Create Namespace

After cluster creation, execute on K8S-Workstation:

```
kubectl create namespace three-tier
```

### Verify Namespace

```
kubectl get ns
```

The namespace `three-tier` should appear.

The namespace is used to organize the application resources.

---

# PART 18: CHECK AWS VPC

## 35. Verify New VPC

Open:

AWS Console → VPC.

You will see that a new VPC has been created by kOps.

The Kubernetes cluster infrastructure is now available in AWS.

---

# PART 19: CONNECT JENKINS TO KUBERNETES

## 36. Retrieve Kubernetes Configuration File

Connect to K8S-Workstation.

Execute:

```
sudo cat ~/.kube/config
```

Copy the complete content of the kubeconfig file.

## 37. Create kubeconfig File on Your Laptop

On your local laptop:

1. Create a new file named `config.txt`.
2. Paste the copied kubeconfig content.
3. Save the file.

This file contains the configuration Jenkins needs to authenticate with the Kubernetes cluster.

Protect this file because it contains sensitive cluster-access credentials.

## 38. Add Kubernetes Credentials to Jenkins

Open Jenkins.

Navigate to:

Manage Jenkins → Credentials.

Click Add Credentials.

Select:

Secret file.

Configure:

- Scope: Global
- File: Upload the saved `config.txt` file.
- ID: `test-kops-kubeconfig`
- Description: `test-kops-kubeconfig`

Save the credentials.

Now Jenkins can use this credential in the pipeline:

```
withKubeConfig([credentialsId: 'test-kops-kubeconfig']) {
    // Kubernetes commands
}
```

This is how Jenkins authenticates with the Kubernetes cluster.

---

# PART 20: DEPLOY DATABASE

## 39. Run Database Pipeline

Go to:

Jenkins Home → Prod Env → Database.

Click:

Build Now.

Wait until the pipeline finishes successfully.

The database Kubernetes manifests will be applied to the `three-tier` namespace.

## 40. Verify Database Pods

Connect to K8S-Workstation.

Execute:

```
kubectl get pods -n three-tier
```

Check the database pod status.

---

# PART 21: DEPLOY BACKEND

## 41. Run Backend Pipeline

Go to:

Jenkins Home → Prod Env → Backend.

Click:

Build Now.

Wait until the pipeline finishes successfully.

The backend image will be deployed to Kubernetes.

## 42. Verify Backend Pods

On K8S-Workstation:

```
kubectl get pods -n three-tier
```

Check the backend pod status.

## 43. Access Backend Using Worker Node Public IP

Copy the public IP address of a Kubernetes worker node.

Open the browser:

```
http://WORKER_NODE_PUBLIC_IP:30002
```

### Why Port 30002?

Open the project repository:

`Kubernetes-Manifests-file → Backend → service.yml`

Check the service configuration.

Its type is:

`NodePort`

The NodePort configured in the manifest is:

`30002`

Therefore, access the backend through port 30002.

### Expected Result

The browser displays:

```
Cannot GET /
```

This means the backend endpoint is reachable, although `/` does not have a matching route.

## 44. Verify Backend API

Open:

```
http://WORKER_NODE_PUBLIC_IP:30002/api/tasks
```

Expected result:

The browser displays a Pretty-print response containing the API data.

This verifies that the backend API endpoint is accessible.

---

# PART 22: CONFIGURE FRONTEND API ENDPOINT

## 45. Update Backend API URL in Frontend Deployment

After verifying the backend, copy the public IP address of the Kubernetes worker node.

Open your GitHub project repository:

`Three-Tier-Web-Application`

Navigate to:

`Kubernetes-Manifests-file → Frontend → deployment.yml`

Find the environment variable:

`env: value:`

Replace its existing value with:

```
http://WORKER_NODE_PUBLIC_IP:30002/api/tasks
```

This is the backend API endpoint that the frontend application will use.

Save the changes and commit/push the updated deployment manifest to GitHub.

---

# PART 23: DEPLOY FRONTEND

## 46. Run Frontend Pipeline

Go to:

Jenkins Home → Prod Env → Frontend.

Click:

Build Now.

Wait until the pipeline finishes successfully.

The pipeline will:

1. Clone the repository.
2. Perform SonarQube analysis.
3. Install frontend dependencies.
4. Run OWASP Dependency-Check.
5. Run Trivy filesystem scanning.
6. Build the frontend Docker image.
7. Push the image to Docker Hub.
8. Run Trivy image scanning.
9. Deploy the frontend to Kubernetes.
10. Restart the frontend deployment.

## 47. Verify SonarQube Analysis

Open the SonarQube server page.

Navigate to your project:

`three-tier`

Click:

Code Smells.

Review the code analysis results.

After the frontend pipeline completes successfully, SonarQube should show the analysis results.

## 48. Access Frontend Application

Copy the public IP address of a Kubernetes worker node.

Open the browser:

```
http://WORKER_NODE_PUBLIC_IP:30080
```

### Why Port 30080?

Open:

`Kubernetes-Manifests-file → Frontend → service.yml`

Check the service type.

It is:

`NodePort`

The configured NodePort is:

`30080`

Therefore, the frontend application is accessed through port 30080.

The frontend application should now be accessible.

---

# PART 24: VERIFY COMPLETE THREE-TIER APPLICATION

## 49. Application Deployment Successful

At this stage, the Three-Tier Application has been deployed successfully.

The three application tiers are:

1. Frontend
2. Backend
3. Database

The deployment workflow is:

```
GitHub Repository
       |
       v
     Jenkins
       |
       +------------------+
       |                  |
       v                  v
  SonarQube          Security Scans
                       |
                       +-- OWASP
                       +-- Trivy
       |
       v
   Docker Build
       |
       v
    Docker Hub
       |
       v
   Kubernetes
       |
       +------------------+
       |         |        |
       v         v        v
   Frontend   Backend   Database
   :30080     :30002    MongoDB
```

Open the frontend application in your browser and verify that the application is working.

---

# PART 25: VERIFY KUBERNETES DATABASE

## 50. Check All Application Pods

Connect to K8S-Workstation.

Execute:

```
kubectl get pods -n three-tier
```

This displays the pods running inside the three-tier namespace.

## 51. Enter MongoDB Pod

First, identify the MongoDB pod name from:

```
kubectl get pods -n three-tier
```

Then execute:

```
kubectl exec -it <mongoDB pod name> -n three-tier -- mongo
```

This opens the MongoDB shell inside the database pod.

Note: This command uses the legacy `mongo` shell, as in the original practical. It works only if that shell exists in the container image. Modern MongoDB images may provide `mongosh` instead.

## 52. Show Databases

Inside the MongoDB shell:

```
show dbs
```

This displays the available databases.

## 53. Select Todo Database

```
use todo
```

This switches to the `todo` database.

## 54. Show Collections

```
show collections
```

This displays the collections inside the selected database.

## 55. Display Tasks Collection Data

```
db.tasks.find().pretty()
```

This displays the documents stored inside the tasks collection in a readable format.

Database verification is now complete.

---

# PART 26: DELETE KUBERNETES CLUSTER

## 56. Delete Kubernetes Cluster

After completing the practical and verifying the application, delete the Kubernetes cluster to avoid unnecessary AWS infrastructure charges.

Execute on K8S-Workstation:

```
kops delete cluster --name=test.k8s.local --state=s3://sambucketkops --yes
```

This requests kOps to delete the cluster and its associated infrastructure.

Verify that the resources have been deleted from the AWS Console.

Important:

- Confirm that you no longer need the cluster before deleting it.
- The S3 bucket containing the kOps state store is separate and may remain.
- Delete the S3 bucket separately only if you no longer need its contents.
- Also check for leftover EC2 instances, EBS volumes, snapshots, load balancers, elastic IPs and other billable resources.

---

# PART 27: IMPORTANT REVISION NOTES

## 57. Important Ports Used in This Project

| Port        | Service                   | Purpose                          |
| ----------- | ------------------------- | -------------------------------- |
| 22          | SSH                       | Connect to EC2 instances         |
| 8080        | Jenkins                   | Jenkins web interface            |
| 9000        | SonarQube                 | SonarQube web interface          |
| 443         | Kubernetes API            | Kubernetes cluster communication |
| 30002       | Backend NodePort          | Backend application              |
| 30080       | Frontend NodePort         | Frontend application             |
| 30000–32767 | Kubernetes NodePort range | Kubernetes NodePort services     |

## 58. Important Credentials and IDs

| Component                           | Credential / ID                                  |
| ----------------------------------- | ------------------------------------------------ |
| Jenkins initial password            | Retrieved from Jenkins initialAdminPassword file |
| SonarQube username                  | admin                                            |
| SonarQube initial password          | admin                                            |
| SonarQube token credential ID       | sonarqube                                        |
| Docker Hub credential ID            | dockercreds                                      |
| Kubernetes kubeconfig credential ID | test-kops-kubeconfig                             |

Never store actual passwords or tokens in shared practical notes.

## 59. Important Versions Used

| Component                             | Version                                             |
| ------------------------------------- | --------------------------------------------------- |
| Jenkins                               | LTS (installation instructions used)                |
| NodeJS                                | 20.19.6                                             |
| NodeJS Jenkins Plugin                 | 1.6.0                                               |
| OWASP Dependency-Check Jenkins Plugin | 5.4.0                                               |
| Dependency-Check tool                 | 12.1.3                                              |
| kubectl                               | v1.29.2                                             |
| kOps                                  | v1.28.4                                             |
| SonarQube                             | LTS Community                                       |
| Trivy                                 | Installed using the documented Trivy APT repository |

## 60. Important Jenkins Pipelines

| Pipeline | Main Responsibilities                                                                                                        |
| -------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Frontend | Clone, SonarQube, npm install, OWASP scan, Trivy filesystem scan, Docker build/push, Trivy image scan, Kubernetes deployment |
| Backend  | Clone, npm install, Trivy filesystem scan, Docker build/push, Trivy image scan, Kubernetes deployment                        |
| Database | Clone and Kubernetes deployment                                                                                              |

## 61. Important Kubernetes Commands for Revision

Check namespaces:

```
kubectl get ns
```

Check pods:

```
kubectl get pods -n three-tier
```

Check services:

```
kubectl get svc -n three-tier
```

Check deployments:

```
kubectl get deployments -n three-tier
```

Check all resources:

```
kubectl get all -n three-tier
```

Check pod details:

```
kubectl describe pod <pod-name> -n three-tier
```

View pod logs:

```
kubectl logs <pod-name> -n three-tier
```

---

# PART 28: FINAL PROJECT CHECKLIST

Use this checklist whenever you repeat the practical.

## AWS Infrastructure

- Jenkins-Machine launched (t2.large, 20 GB gp3).
- SonarQube-Server launched (t2.medium, 15 GB gp3).
- K8S-Workstation launched (t2.medium, 20 GB gp3).
- Security groups configured.
- IAM role attached to K8S-Workstation.

## Jenkins

- Docker installed.
- Java installed.
- Jenkins installed.
- Jenkins started and enabled.
- Initial admin password retrieved.
- First admin user created.
- Required plugins installed.
- kubectl installed.

## SonarQube

- Docker installed.
- SonarQube container started.
- SonarQube web interface accessible.
- Password changed.
- three-tier project created.
- SonarQube token generated.

## Security Tools

- Trivy installed.
- SonarQube Scanner configured.
- NodeJS configured.
- Dependency-Check configured.

## Jenkins Credentials

- SonarQube secret text added.
- SonarQube server configured.
- Docker Hub credentials added.

## Jenkins Pipelines

- Prod Env folder created.
- Pre-Prod Env folder created.
- QA Env folder created.
- Dev Env folder created.
- Frontend pipeline created.
- Backend pipeline created.
- Database pipeline created.

## Kubernetes

- AWS CLI installed.
- kOps installed.
- kubectl installed.
- S3 bucket created.
- KOPS_STATE_STORE configured.
- SSH key generated.
- Kubernetes cluster created.
- Kubernetes namespace created.
- Worker nodes verified.
- kubeconfig retrieved.
- kubeconfig added to Jenkins credentials.

## Application Deployment

- Database pipeline executed.
- Database pod verified.
- Backend pipeline executed.
- Backend pod verified.
- Backend NodePort 30002 tested.
- Backend API /api/tasks tested.
- Frontend deployment.yml API endpoint updated.
- Frontend pipeline executed.
- SonarQube results checked.
- Frontend NodePort 30080 tested.
- Three-tier application verified.
- MongoDB database verified.

## Cleanup

- Kubernetes cluster deleted.
- Remaining AWS resources checked.
- Unused resources deleted.
- S3 state bucket reviewed.

---

# PROJECT COMPLETION

**Project:** DevSecOps Three-Tier Web Application Deployment

**Result:** Successfully deployed a three-tier application using Jenkins CI/CD pipelines, Docker, SonarQube, OWASP Dependency-Check, Trivy, Docker Hub, Kubernetes and kOps on AWS.

**Most Important Revision Point:** Remember the complete order:

AWS EC2 → Jenkins → Jenkins Plugins → SonarQube → Trivy → Jenkins Tools → Credentials → Jenkins Pipelines → AWS CLI → kOps → S3 → Kubernetes Cluster → Namespace → kubeconfig → Database → Backend → Frontend → Verification → Cleanup.

## **A few important corrections to remember**

These are additional technical precautions, not changes to the steps you performed:

1. **Kubernetes security groups:** kOps creates its own security groups. Verify the generated rules rather than blindly replacing them. API access, internal cluster traffic and NodePort access must all be configured correctly.
2. **Jenkins Docker access:** Jenkins needs permission to use Docker. Docker socket access is highly privileged.
3. **SonarQube password:** `admin123` is suitable only as a temporary lab example, not a production password.
4. **Kubernetes configuration:** Your kubeconfig is a sensitive credential. Do not upload it to GitHub or share it publicly.
5. **Cluster cleanup:** Deleting the kOps cluster does not necessarily delete the S3 state bucket or every leftover AWS resource.

**One particularly important point:** Your frontend and backend pipelines use the `latest` Docker image tag. When repeating this practical, make sure the Kubernetes deployment actually pulls the updated image; otherwise, an older cached image might be used.

Your original commands and all three pipeline scripts have been retained in the documentation.
