# ☕ Starbucks App — CI/CD with Jenkins, Docker & AWS EC2

A Starbucks clone web app built with **React** and **Tailwind CSS**, containerized with **Docker**, and deployed using a **Jenkins CI/CD pipeline** on an **Amazon Linux EC2** instance.

This README explains the project structure, the objective of the project, and a simple, step-by-step guide to set up the entire pipeline yourself — even if you are doing this for the first time.

---

## 🎯 Objective of this Project

The goal of this project is to demonstrate a complete **DevOps CI/CD workflow** for a front-end application:

1. A developer pushes code to **GitHub**.
2. **Jenkins** (running on an EC2 server) automatically pulls the latest code.
3. Jenkins **builds a Docker image** of the React app.
4. Jenkins **pushes the image to DockerHub**.
5. Jenkins **runs the container**, making the app live.

In short: **Code → Build → Push → Deploy**, all automated — so that every time the code changes, the live application can be updated with a single click (or automatically).

> Note: This project also contains a `kubernetes` folder, but it is **not used** in this workflow — it can be ignored.

---

## 🏗️ Project Structure

```
Starbucks-App/
├── Dockerfile              # Instructions to containerize the React app
├── Jenkinsfile             # CI/CD pipeline definition (Build → Push → Run)
├── package.json            # Project dependencies & npm scripts
├── package-lock.json       # Locked dependency versions
├── tailwind.config.js      # Tailwind CSS configuration
│
├── public/                 # Static assets served as-is
│   ├── index.html          # Root HTML page
│   ├── favicon.ico, logo192.png, logo512.png
│   ├── manifest.json
│   └── robots.txt
│
└── src/                     # Application source code
    ├── index.js             # React entry point (renders <App/>)
    ├── App.js               # Defines all page routes (React Router)
    ├── App.css / index.css  # Global styles
    │
    ├── components/          # Reusable UI components
    │   ├── Header.js
    │   └── Footer.js
    │
    ├── pages/                # Individual pages/screens of the app
    │   ├── Home.js
    │   ├── Store.js
    │   ├── Order.js
    │   ├── Pay.js
    │   ├── Gift.js
    │   ├── Rewards.js
    │   ├── Profile.js
    │   └── Search.js
    │
    ├── data/                 # Static data used across pages
    │   └── index.js
    │
    └── assests/              # Images and fonts used in the UI
```

### What each key file does

| File | Purpose |
|---|---|
| `Dockerfile` | Builds a Docker image: installs dependencies and starts the React app with `npm start` on port `3000`. |
| `Jenkinsfile` | Defines the automated pipeline: checkout code → build Docker image → push to DockerHub → run container. |
| `package.json` | Lists React dependencies and the `start`/`build` scripts. |

---

## 🛠️ Tech Stack

- **Frontend**: React 18, React Router, Tailwind CSS
- **Containerization**: Docker
- **CI/CD**: Jenkins (Declarative Pipeline)
- **Image Registry**: DockerHub
- **Hosting**: AWS EC2 (Amazon Linux)

---

## 🚀 Step-by-Step Execution Guide (Amazon Linux EC2)

This guide assumes you are starting from a **brand-new Amazon Linux EC2 instance**.

### Step 1: Launch an EC2 Instance

1. Go to AWS Console → EC2 → Launch Instance.
2. Choose **Amazon Linux 2023 (AMI)**.
3. Instance type: `t2.medium` or larger (Jenkins + Docker need at least 2 GB RAM).
4. Create/select a Key Pair (`.pem` file) — you'll need it to SSH in.
5. Configure **Security Group** (Inbound Rules) to allow:
   | Port | Purpose |
   |---|---|
   | 22 | SSH access |
   | 8080 | Jenkins web UI |
   | 3000 | React app (running in container) |
6. Launch the instance.

### Step 2: Connect to the EC2 Instance

```bash
chmod 400 your-key.pem
ssh -i "your-key.pem" ec2-user@<EC2-PUBLIC-IP>
```

### Step 3: Update the System & Install Git

```bash
sudo yum update -y
sudo yum install git -y

# Required by Node.js on Amazon Linux (especially Graviton/ARM instances) —
# without it Node fails with "error while loading shared libraries: libatomic.so.1"
sudo yum install libatomic -y
```

### Step 4: Install Docker

```bash
# Install Docker
sudo yum install docker -y

# Start Docker and enable it on boot
sudo systemctl start docker
sudo systemctl enable docker

# Allow ec2-user and jenkins to run docker without sudo
sudo usermod -aG docker ec2-user
sudo usermod -aG docker jenkins   # run this only after Jenkins is installed (Step 5)

# Verify installation
docker --version
```

### Step 5: Install Jenkins

```bash
# Install Java (required by Jenkins)
sudo yum install java-17-amazon-corretto -y

# Add Jenkins repo and install Jenkins
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
sudo yum install jenkins -y

# Start Jenkins and enable it on boot
sudo systemctl start jenkins
sudo systemctl enable jenkins

# Check status
sudo systemctl status jenkins
```

After installing Jenkins, re-run the Docker group command and restart both services so Jenkins can run Docker commands:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart docker
sudo systemctl restart jenkins
```

### Step 6: Open Jenkins in the Browser

1. Go to: `http://<EC2-PUBLIC-IP>:8080`
2. Get the initial admin password:
   ```bash
   sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   ```
3. Paste the password, click **Install Suggested Plugins**, and create your admin user.

### Step 7: Add DockerHub Credentials in Jenkins

1. Jenkins Dashboard → **Manage Jenkins** → **Credentials** → **(global)** → **Add Credentials**.
2. Kind: `Username with password`
3. Username/Password: your DockerHub username and password (or access token).
4. **ID**: `dockerhub-creds`  (must match the ID used in the `Jenkinsfile`)
5. Click **Create**.

### Step 8: Create the Pipeline Job

1. Jenkins Dashboard → **New Item**.
2. Enter a name (e.g. `starbucks-pipeline`) → select **Pipeline** → **OK**.
3. Under **Pipeline** section:
   - Definition: `Pipeline script from SCM`
   - SCM: `Git`
   - Repository URL: your GitHub repo URL
   - Branch: `main`
   - Script Path: `Jenkinsfile`
4. Click **Save**.

### Step 9: Run the Pipeline

1. Click **Build Now**.
2. Open **Console Output** to watch the pipeline run through its stages:
   - **Git Checkout** – pulls the latest code from GitHub.
   - **Build Image** – builds the Docker image using the `Dockerfile`.
   - **Login and Push Image to DockerHub** – logs into DockerHub and pushes the image.
   - **Run Container** – removes any old container and runs a fresh one on port `3000`.

### Step 10: Access the Application

Open a browser and go to:

```
http://<EC2-PUBLIC-IP>:3000
```

The Starbucks app should now be live. 🎉

---

## 🔑 Jenkinsfile — Stage by Stage

```groovy
environment {
    DOCKERHUB_USERNAME = 'sumeetgaurav'
    IMAGE_NAME = 'starbucks'
    IMAGE_TAG = 'v1.1.0'
}
```
Sets reusable variables for the DockerHub username, image name, and tag.

| Stage | What it does |
|---|---|
| **Git Checkout** | Clones the `main` branch of the GitHub repo onto the Jenkins server. |
| **Build Image** | Runs `docker build` to package the app into an image named `<username>/starbucks:v1.1.0`. |
| **Login and Push Image to DockerHub** | Uses the stored `dockerhub-creds` to log in, pushes the image to DockerHub, then logs out. |
| **Run Container** | Stops/removes any existing `starbucks-container`, then starts a new one, mapping port `3000` on the host to port `3000` in the container. |

> Each time you update the code and want to re-deploy, just click **Build Now** in Jenkins again — the whole process is automatic.

---

## 🧹 Useful Commands (Manual Testing / Troubleshooting)

Run the app manually without Jenkins (useful for quick local testing on the EC2 instance):

```bash
# Build the Docker image manually
docker build -t starbucks-app .

# Run the container
docker run -d --name starbucks-container -p 3000:3000 starbucks-app

# View running containers
docker ps

# View container logs
docker logs -f starbucks-container

# Stop and remove the container
docker rm -f starbucks-container

# Check Jenkins logs (if the pipeline fails)
sudo journalctl -u jenkins -f

# Check Docker service status
sudo systemctl status docker
```

---

## ✅ Summary

| Step | Tool | Result |
|---|---|---|
| 1 | GitHub | Source code storage |
| 2 | Jenkins | Automates build & deploy |
| 3 | Docker | Packages the app into a portable image |
| 4 | DockerHub | Stores the built image |
| 5 | AWS EC2 (Amazon Linux) | Hosts Jenkins and runs the final container |

This setup gives a beginner-friendly, end-to-end CI/CD pipeline: push code → Jenkins builds and ships it → app runs live on EC2, with no manual steps needed after the initial setup.
