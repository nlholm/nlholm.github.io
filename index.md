# Hi, I'm Niina! 👋

Based in Helsinki, Finland, I'm Niina Holmroos, a Business IT student at Haaga-Helia UAS, specialising in ICT Infrastructures and Cloud Services. With over a decade of experience in global logistics, I'm now bridging my commercial seniority with a deep dive into modern technology.

---

## 🚀 The Journey

- **The Background**: I spent 10+ years in international logistics, rising from operations to Key Account Management.
- **The Pivot**: As a Trainer and Key User for global ERP and CRM systems, I realised I wanted to build and maintain the systems, not just use them.
- **The Goal**: I'm currently seeking an entry level position in Cloud, Infra, Consulting or System Administration.

---

## 🛠 Technical Proficiencies

### ☁️ Cloud & Infrastructure

- **Platforms**: Azure, AWS.
- **Virtualization**: Incus (System Containers), Docker.
- **Operating Systems**: Linux (Debian/Ubuntu), Windows Server (AD/DNS).
- **Automation (IaC)**: Terraform, OpenTofu, SaltStack, Ansible, Vagrant.
- **Networking**: TCP/IP fundamentals (CCNA-level).

### 💻 Development & Data

- **Languages**: Python, SQL, Java, JavaScript.
- **Tools**: VSCode, Docker, Docker Compose, Git, GitHub.

### 🏢 Enterprise Platforms

- **Experience**: SAP TM, SAP CRM, Salesforce CRM, eCommerce Platforms (Key User/Trainer), Proprietary ERP Systems, Qlik Sense, Power BI.

---

## 📜 Certifications

- **Microsoft**: Build great solutions with the Microsoft Azure Well-Architected Framework. 04/2025.
- **Cisco**: CCNAv7: Introduction to Networks. 01/2025.

---

## 📂 Projects

### ☁️ AWS & Terraform: 3-Tier Taiga Deployment (IaC)

An automated, single-command Infrastructure as Code (IaC) project deploying **Taiga** (an open-source agile project management platform) on **AWS**. Built with **Terraform**, **Docker Compose v2**, and **Amazon RDS PostgreSQL 16**, it showcases production-minded 3-tier cloud architecture, network isolation, and cost-conscious cloud design.

- **Key Features**: Private RDS subnets with Security Group chaining and enforced SSL/TLS (`PGSSLMODE=require`), automated zero-cost HTTPS via `nip.io` and Let's Encrypt, dynamic secret generation, and a refactored upstream Docker stack.
- **Outcome**: Provisions 21 AWS resources end-to-end with a single command and zero manual Console configuration (no ClickOps), while keeping estimated 24/7 baseline costs at ~$55.96/month.
- **Tech**: AWS (VPC, EC2, RDS PostgreSQL 16, Security Groups), Terraform, Linux (Ubuntu 24.04), Docker Compose v2, Nginx, Certbot.
- 🔗 [Check out the Repo](https://github.com/nlholm/taiga-aws-iac-demo) | [App Stack Repo](https://github.com/nlholm/taiga-aws-iac-app)

### 🤖 Incus & Ansible: Automated LEMP Stack Deployment

A comprehensive Infrastructure as Code (IaC) project demonstrating modern server automation. This project uses **Ansible** to provision fully functional WordPress environments inside isolated **Incus** system containers.

- **Key Features**: Modular Ansible Roles, secret management with Ansible Vault, dynamic configuration via Jinja2 templates, and mass provisioning capability.
- **Outcome**: Provisions secure, production-ready web servers with a single command.
- **Tech**: Linux (Debian 12), Incus (LXC), Ansible, Nginx, MariaDB, PHP-FPM, WordPress.
- 🔗 [Check out the Repo](https://github.com/nlholm/incus-ansible-lemp-demo)

### 🐳 Docker & SaltStack: Automated Load-Balanced Web Cluster

A hands-on demonstration of automated infrastructure. This project provisions a virtual environment using **Vagrant** and **SaltStack** to deploy a cluster of **Docker** containers behind an **Nginx** load balancer.

- **Key Features**: Idempotent provisioning, multi-container orchestration, and reverse proxy configuration.
- **Outcome**: Deploys a scalable, load-balanced web cluster where traffic is automatically distributed across multiple container instances.
- **Tech**: Linux, Vagrant, SaltStack, Docker, Nginx.
- 🔗 [Check out the Repo](https://github.com/nlholm/docker-demo)

### 🏗️ Technical Sandbox: Linux Home Lab

I maintain a versatile testing environment using **VirtualBox** and **WSL2** (Windows Subsystem for Linux) to deepen my Linux administration skills.

- **Focus**: Debian server configuration, SSH management, web servers (Apache, Nginx), and integrating Linux workflows with Windows tools.
- **Why?** This is my playground for breaking things, fixing them, and learning how systems work under the hood.

---

## 📫 Let's Connect!

- **LinkedIn**: [LinkedIn](https://www.linkedin.com/in/niina-holmroos)
- **GitHub**: [nlholm](https://github.com/nlholm)
- **Email**: niina.holmroos @ gmail.com

---

Thanks for visiting! 😊

<img src="./images/nlholm_profile_picture.png" width="200" style="border-radius:50%; display: block; margin-left: auto; margin-right: auto;"/>

