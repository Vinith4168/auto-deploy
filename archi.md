# Automated 3-Tier Java CI/CD Pipeline on AWS EC2

End-to-end Continuous Integration and Continuous Deployment (CI/CD) pipeline built across three Amazon Linux 2023 EC2 instances using **GitHub Webhooks**, **Jenkins (Master–Slave via WebSocket)**, **Apache Maven**, and **Apache Tomcat 9**.

---

## Architecture Overview

```text
Developer (git push) ──▶ GitHub Webhook ──▶ Jenkins Master (Server 1)
                                                  │
                                          (Inbound WebSocket)
                                                  ▼
Live Browser ◀── Apache Tomcat 9 (Server 3) ◀── Maven Build Slave (Server 2)
                  (HTTP Manager API)             (mvn clean package -> myapp.war)
