# ☁️ AWS EC2 Deployment: Sentiment Analysis Application

## 📋 Project Objective
This repository documents the end-to-end cloud deployment strategy for a Python-based Sentiment Analysis application. The goal was to move a locally developed model to a production-ready cloud environment, making it accessible via a public IP address.

**Key Competencies Demonstrated:**
* **Infrastructure as a Service (IaaS):** Provisioning and managing AWS EC2 instances.
* **Linux Administration:** Command-line navigation, permission management, and package installation on Ubuntu.
* **Network Security:** Configuring Security Groups and Firewalls (Port management).
* **Process Management:** Using `tmux` for persistent application sessions.

---

## 🏗️ Infrastructure Architecture

* **Cloud Provider:** Amazon Web Services (AWS)
* **Service:** EC2 (Elastic Compute Cloud)
* **Instance Type:** `t2.micro` (Free Tier eligible)
* **Operating System:** Ubuntu Server 22.04 LTS
* **Web Framework:** Streamlit (Hosted on Custom Port 8501)

---

## ⚙️ Deployment Implementation Guide

This section outlines the specific technical steps taken to configure the server and deploy the application.

### Phase 1: AWS Console Configuration
1.  **Instance Launch:** Provisioned a `t2.micro` instance with Ubuntu OS.
2.  **Key Pair Creation:** Generated a `.pem` private key for secure SSH authentication.
3.  **Security Group Rules (Firewall):**
    * configured inbound traffic rules to ensure accessibility:
    * **SSH (Port 22):** Allowed for remote administration.
    * **HTTP (Port 80):** Standard web traffic.
    * **Custom TCP (Port 8501):** Opened specifically for the Streamlit interface.

### Phase 2: Secure Remote Connection
Established a secure connection from the local machine (Windows/VS Code) to the remote Linux server.

# 1. Modify private key permissions (Read-only access)
chmod 400 "streamlit.app_key.pem"

# 2. SSH into the Ubuntu instance
ssh -i "streamlit.app_key.pem" ubuntu@<EC2_PUBLIC_IP_ADDRESS>

### Phase 3: Server Environment Setup
Once inside the Linux shell, I prepared the environment for Python execution.

1. System Updates:

Bash

sudo apt update && sudo apt upgrade -y

2. Installing Dependencies: Installed Python 3, pip, virtual environment tools, and Git.

Bash

sudo apt install python3-pip python3-venv tmux git -y

### Phase 4: Application Deployment
1. Repository Cloning:

Bash

git clone 
cd NLP_Sentiment_analysis   

2. Virtual Environment Configuration: Created an isolated environment to manage dependencies and avoid version conflicts.

Bash

# Create environment
python3 -m venv venv

# Activate environment (Linux Command)
source venv/bin/activate

3. Dependency Installation:

Bash

pip install --upgrade pip
pip install -r requirements.txt

### Phase 5: Production Execution (Persistent Session)
To ensure the app keeps running even after the SSH session is closed, I used Tmux (Terminal Multiplexer).

Bash

# 1. Start a new Tmux session
tmux new -s myapp

# 2. Launch the application
streamlit run app.py --server.port 8501 --server.address 0.0.0.0
The application is now live at: http://<EC2_PUBLIC_IP>:8501

🛡️ Challenges & Solutions
Challenge: The application was running but not accessible via the browser.

Solution: Identified that AWS Security Groups default to blocking unknown ports. I manually added a Custom TCP Rule for Port 8501 to allow external traffic.

Author
Rajashekhar




