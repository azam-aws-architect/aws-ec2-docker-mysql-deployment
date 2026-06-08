# Deploying an Isolated Relational MySQL Database Container on AWS EC2

## 🏢 Business Scenario & Client Requirement (Company Base)
* **Client:** EcoTracks (Logistics & Delivery Startup)
* **Problem:** The client required a highly fast and secure Relational Database Management System (RDBMS) to handle dynamic transactional data, logs, and delivery status updates. However, they strictly demanded that the database must be completely isolated from direct public internet access to prevent brute-force attacks and security vulnerabilities.
* **Solution:** Provisioned a hardened cloud compute platform on AWS EC2, configured strict firewall inbound rules, and initialized an isolated official MySQL instance inside a Docker container sandbox runtime.

---

## 🛠️ Tech Stack & Tools Used
* **Cloud Infrastructure:** AWS (Amazon Web Services) EC2
* **Database Engine:** MySQL Relational Database (Latest Core Engine)
* **Containerization Engine:** Docker Runtime
* **Base Platform Host OS:** Ubuntu Linux
* **Secure Firewall Framework:** AWS VPC Security Groups

---

## 📐 Logical Architecture Diagram

[ Public Users ] ──( Strictly Blocked )──X ( Firewall: Port 3306 )

[ Remote Admin ] ──( Secure SSH Port 22 )──► [ AWS EC2 Host Platform ]
│
(Localhost Bridging Node)
│
▼
[ Isolated Docker Engine Container ]
(MySQL Database Active on Port :3306)

---

## 🚀 Step-by-Step Implementation Log

### Step 1: Cloud Provisioning & Network Hardening
1. Launched an AWS EC2 instance with an **Ubuntu Linux** image using a **t3.micro** shape.
2. Formulated maximum infrastructure hardening by managing **VPC Security Group Rules**:
   * **SSH (Port 22):** Only allowed for secure systems engineering and administrative terminal management.
   * **MySQL (Port 3306):** Explicitly left closed/unexposed to the public internet (`0.0.0.0/0`) to ensure 100% database network isolation.

### Step 2: Runtime Engine Environment Setup
Connected via secure MobaXterm terminal shell and initialised core installations:
```bash
sudo apt-get update -y
sudo apt-get install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
