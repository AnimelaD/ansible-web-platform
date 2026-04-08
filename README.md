 Ansible DevOps Server Setup

Enterprise-style **Ansible automation project** to provision and configure a complete **DevOps server environment**.
This project demonstrates how infrastructure can be automated using **Ansible roles, reusable variables, and best practices** commonly used in real DevOps teams.

The automation installs and configures a **ready-to-use DevOps platform** including Docker, Jenkins, Nginx, and security hardening on Linux servers.

---

#Project Goals

This repository demonstrates:

* Infrastructure automation using **Ansible**
* Using **Ansible Galaxy roles**
* Environment-based configuration
* Idempotent infrastructure provisioning
* Real-world DevOps server setup
* Reusable automation for multiple servers

After running the playbook, the target server will automatically be configured with:

✅ Docker
✅ Jenkins CI Server
✅ Nginx Web Server / Reverse Proxy
✅ Linux security hardening
✅ DevOps-ready environment

---

# Architecture

```
                +----------------------+
                |    Ansible Control   |
                |       Node           |
                +----------+-----------+
                           |
                           | SSH
                           |
                +----------v-----------+
                |   DevOps Target      |
                |       Server         |
                |                      |
                |  - Docker            |
                |  - Jenkins           |
                |  - Nginx             |
                |  - Security Hardening|
                +----------------------+
```

---

# Project Structure

```
ansible-devops-server-setup
│
├── ansible.cfg
├── inventory
├── site.yml
├── requirements.yml
│
├── group_vars
│   └── all.yml
│
├── roles/
│
└── README.md
```

### Description

| File             | Purpose                        |
| ---------------- | ------------------------------ |
| ansible.cfg      | Ansible configuration settings |
| inventory        | Target server inventory        |
| site.yml         | Main playbook                  |
| requirements.yml | External roles to install      |
| group_vars       | Global variables               |
| roles            | Downloaded Galaxy roles        |

---

# Prerequisites

Before running this project ensure the following:

* Linux or macOS control machine
* Ansible installed (v2.12+ recommended)
* SSH access to target server
* Python installed on target server

### Install Ansible

pip install ansible

Verify installation

ansible --version


---

# Install Required Roles

This project uses community roles from **Ansible Galaxy**.

Install roles using:

```
ansible-galaxy install -r requirements.yml
```

Example roles used:

* Docker installation
* Nginx web server
* Jenkins CI server
* Security hardening

---

# Inventory Configuration

Edit the **inventory** file and update your server details.

Example:

```
[devops]

devops1 ansible_host=192.168.1.50 ansible_user=ubuntu
```

Test connectivity:

```
ansible -i inventory all -m ping
```

---

# Configure Variables

Global variables are defined in:

```
group_vars/all.yml
```

Example configuration:

```
docker_users:
  - ubuntu

nginx_vhosts:
  - listen: "80"
    server_name: "devops.local"
    root: "/var/www/html"
```

These variables control how the roles configure services.

---

# Running the Automation

Execute the playbook:

```
ansible-playbook -i inventory site.yml
```

Ansible will automatically:

1. Connect to the server
2. Install required packages
3. Configure services
4. Start and enable services

---

#  Expected Result

After successful execution your server will have:

| Component | Description                 |
| --------- | --------------------------- |
| Docker    | Container runtime installed |
| Jenkins   | CI/CD automation server     |
| Nginx     | Web server / reverse proxy  |
| Security  | Hardened SSH configuration  |

---

# Verify Installation

Check services on the server:

Docker

```
docker --version
```

Jenkins

```
http://SERVER_IP:8080
```

Nginx

```
http://SERVER_IP
```

---

#DevOps Best Practices Used

This project demonstrates several best practices used in production environments:

* Infrastructure as Code (IaC)
* Role-based automation
* Reusable variables
* Idempotent playbooks
* Modular project structure
* Separation of configuration and code

---

# Security Notes

For production environments consider:

* Using **Ansible Vault** for secrets
* Restricting SSH access
* Implementing firewall rules
* Enabling HTTPS for Nginx

---

# Future Improvements

Potential enhancements for this project:

* Add **Prometheus + Grafana monitoring**
* Integrate **CI pipeline for Ansible testing**
* Add **Molecule role testing**
* Implement **dynamic inventory (AWS / cloud)**
* Add **Kubernetes installation automation**

---

# Contributing

Contributions are welcome.

You can improve this project by:

* Adding new automation roles
* Enhancing documentation
* Adding monitoring integrations
* Improving security automation

---

# License

This project is open-source and available under the **MIT License**.

---

# ⭐ Support

If you find this project useful:

*  Star the repository
*  Fork it
*  Share with the DevOps community

A

