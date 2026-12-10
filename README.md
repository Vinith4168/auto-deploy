End-to-End CI/CD Pipeline Setup: Jenkins Master/Slave + Maven + Apache Tomcat 9 (Amazon Linux 2023)
This guide covers provisioning a 3-server CI/CD architecture on AWS EC2 using Amazon Linux 2023, Amazon Corretto Java 21, Apache Maven, Jenkins (Freestyle Job + Inbound WebSocket Agent), and Apache Tomcat 9.0.125.
---
Architecture & AWS EC2 Setup Overview
Launch 3 EC2 instances using the Amazon Linux 2023 AMI (`t3.medium` or `t3.micro` with 8 GB storage) and connect via SSH as `ec2-user`:
Server	Role	Software Installed	Security Group Inbound Ports
Server 1 (Master)	Jenkins Controller: Hosts UI, receives GitHub webhooks, triggers jobs.	Java 21 Corretto, Jenkins	`22` (SSH), `8080` (Jenkins UI & GitHub Webhook)
Server 2 (Slave)	Build Worker: Pulls GitHub code and compiles `.war` with Maven.	Java 21 Corretto JDK, Git, Maven	`22` (SSH) — No inbound ports needed for WebSocket agent
Server 3 (Production)	Live Tomcat Host: Receives `.war` file via HTTP and serves end users.	Java 21 Corretto, Apache Tomcat 9	`22` (SSH), `8080` (Tomcat HTTP)
---
Phase 1: Prepare Server 1 (Jenkins Master)
SSH into Server 1 as `ec2-user` and install Java 21 + Jenkins:
```bash
   sudo dnf update -y
   sudo dnf install -y fontconfig java-21-amazon-corretto-headless wget
   sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/rpm-stable/jenkins.repo
   sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
   sudo dnf install -y jenkins
   ```
Ensure Java 21 is the active default:
```bash
   sudo alternatives --set java /usr/lib/jvm/java-21-amazon-corretto.x86_64/bin/java
   java -version
   ```
Start Jenkins and retrieve the initial admin password:
```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now jenkins
   sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   ```
Verification: Open `http://<SERVER-1-IP>:8080` in your browser, paste the initial admin password, select Install suggested plugins, and create your `admin` user.
---
Phase 2: Prepare Server 2 (Build Slave)
SSH into Server 2 as `ec2-user` and install Java 21 JDK, Git, and Maven:
```bash
   sudo dnf update -y
   sudo dnf install -y java-21-amazon-corretto-devel git maven
   ```
Force Java 21 as the default runtime and compiler (prevents Maven from falling back to Java 17):
```bash
   sudo alternatives --set java /usr/lib/jvm/java-21-amazon-corretto.x86_64/bin/java
   sudo alternatives --set javac /usr/lib/jvm/java-21-amazon-corretto.x86_64/bin/javac
   echo 'export JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto.x86_64' >> ~/.bashrc
   source ~/.bashrc
   ```
Create the Jenkins workspace directory:
```bash
   mkdir -p /home/ec2-user/jenkins
   ```
Verification: Run `mvn -version` and `javac -version`. Both must report Java 21 without errors.
---
Phase 3: Prepare Server 3 (Production Tomcat Server)
SSH into Server 3 as `ec2-user`, install Java 21, and download Tomcat 9.0.125:
```bash
   sudo dnf update -y
   sudo dnf install -y java-21-amazon-corretto-headless wget tar
   cd /opt
   sudo wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.125/bin/apache-tomcat-9.0.125.tar.gz
   sudo tar -xf apache-tomcat-9.0.125.tar.gz
   sudo mv apache-tomcat-9.0.125 tomcat
   sudo chown -R ec2-user:ec2-user /opt/tomcat
   ```
Configure `tomcat-users.xml` (Create GUI and Script Deployment Users):
Open `/opt/tomcat/conf/tomcat-users.xml`:
```bash
   nano /opt/tomcat/conf/tomcat-users.xml
   ```
Inside the `<tomcat-users>` tags, add:
```xml
   <role rolename="manager-gui"/>
   <role rolename="manager-script"/>
   <user username="admin" password="AdminPassword123" roles="manager-gui,manager-script"/>
   <user username="deployer" password="DeployerPassword123" roles="manager-script"/>
   ```
Save and exit (`Ctrl + O`, `Enter`, `Ctrl + X`).
Configure `context.xml` (Allow Remote Deployments from Jenkins):
Open `/opt/tomcat/webapps/manager/META-INF/context.xml`:
```bash
   nano /opt/tomcat/webapps/manager/META-INF/context.xml
   ```
Comment out the `<Valve ... RemoteAddrValve/>` block:
```xml
   <!--
   <Valve className="org.apache.catalina.valves.RemoteAddrValve"
          allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1" />
   -->
   ```
Save and exit.
Start Tomcat:
```bash
   /opt/tomcat/bin/startup.sh
   ```
Verification: Open `http://<SERVER-3-IP>:8080/manager/html` in your browser and log in with `admin` / `AdminPassword123`. Confirm the Tomcat Web Application Manager loads.
---
Phase 4: Prepare Your GitHub Repository (Java 21 Ready)
Create a public GitHub repository containing the following two files:
1. `pom.xml` (Root of Repository)
Uses `maven-war-plugin` `3.5.1` and `maven-compiler-plugin` `3.16.0` for full Java 21 compatibility.
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>auto-deploy-demo</artifactId>
    <version>1.0.0</version>
    <packaging>war</packaging>

    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.release>21</maven.compiler.release>
    </properties>

    <dependencies>
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>javax.servlet-api</artifactId>
            <version>4.0.1</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>

    <build>
        <finalName>myapp</finalName>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.16.0</version>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-war-plugin</artifactId>
                <version>3.5.1</version>
                <configuration>
                    <failOnMissingWebXml>false</failOnMissingWebXml>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```
2. `src/main/webapp/index.jsp`
```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Auto-Deploy CI/CD Demo</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background-color: #0f172a;
            color: #f8fafc;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .card {
            background: #1e293b;
            padding: 2.5rem;
            border-radius: 12px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
            text-align: center;
            max-width: 480px;
            border: 1px solid #334155;
        }
        .badge {
            background: #10b981;
            color: #064e3b;
            font-weight: 700;
            padding: 0.3rem 0.8rem;
            border-radius: 999px;
            font-size: 0.85rem;
            display: inline-block;
            margin-bottom: 1rem;
        }
        h1 { margin: 0 0 0.75rem; font-size: 1.75rem; }
        p { color: #94a3b8; line-height: 1.6; }
        code {
            background: #0f172a;
            padding: 0.2rem 0.4rem;
            border-radius: 4px;
            color: #38bdf8;
        }
    </style>
</head>
<body>
    <div class="card">
        <span class="badge">DEPLOYMENT SUCCESSFUL</span>
        <h1>Jenkins + Maven + Tomcat 9</h1>
        <p>Built on <code>maven-slave</code> (Java 21) and auto-deployed to Apache Tomcat.</p>
        <p>Server Time: <strong><%= new java.util.Date() %></strong></p>
    </div>
</body>
</html>
```
---
Phase 5: Configure Jenkins UI (Freestyle Job)
Open `http://<SERVER-1-IP>:8080` in your browser and complete these four steps:
Step 1: Install the "Deploy to container" Plugin
Go to Manage Jenkins > Plugins > Available plugins.
Search for Deploy to container, select it, and click Install.
Step 2: Add Tomcat Credentials
Go to Manage Jenkins > Credentials > System > Global credentials (unrestricted) > + Add Credentials.
Kind: `Username with password`
ID: `tomcat-deployer-creds`
Username: `deployer`
Password: `DeployerPassword123`
Click Create.
Step 3: Connect Server 2 (Inbound WebSocket Slave)
Go to Manage Jenkins > Nodes > + New Node, name it `maven-slave`, select Permanent Agent, and click Create.
Remote root directory: `/home/ec2-user/jenkins` (Must be writable by `ec2-user`)
Labels: `maven-slave`
Launch method: Select Launch agent by connecting it to the controller, check Use WebSocket, and click Save.
On Server 2, download `agent.jar` into `/home/ec2-user/jenkins` and start it in the background using the secret displayed on the Jenkins node screen:
```bash
   cd /home/ec2-user/jenkins
   curl -sO http://<SERVER-1-IP>:8080/jnlpJars/agent.jar
   nohup java -jar agent.jar -url http://<SERVER-1-IP>:8080/ -secret <YOUR-SECRET> -name "maven-slave" -webSocket -workDir "/home/ec2-user/jenkins" > agent.log 2>&1 &
   ```
Verification: Refresh Manage Jenkins > Nodes on Server 1 and confirm `maven-slave` shows Online.
Step 4: Create the Auto-Deploy Freestyle Job
Click Dashboard > + New Item, name it `maven-build-job`, select Freestyle project, and click OK.
General: Check Restrict where this project can be run and enter `maven-slave` in Label Expression.
Source Code Management: Select Git, enter your GitHub Repository URL (`https://github.com/<USERNAME>/<REPO>.git`), and set Branch Specifier to `*/main`.
Build Triggers: Check GitHub hook trigger for GITScm polling.
Build Steps: Click Add build step > Execute shell and enter:
```bash
   mvn clean package
   ```
Post-build Actions: Click Add post-build action > Deploy war/ear to container and configure:
WAR/EAR files: `**/*.war`
Context path: `myapp`
Click Add Container > Tomcat 9.x Remote
Credentials: `tomcat-deployer-creds`
Tomcat URL: `http://<SERVER-3-IP>:8080`
Click Save.
---
Phase 6: Connect GitHub Webhook & End-to-End Testing
1. Configure the GitHub Webhook
Open your GitHub repository and go to Settings > Webhooks > Add webhook.
Payload URL: `http://<SERVER-1-IP>:8080/github-webhook/` (include the trailing `/`)
Content type: `application/json`
Which events would you like to trigger this webhook?: Select Just the push event.
Click Add webhook and verify the delivery icon turns into a green checkmark (`200 OK`).
2. Run a Manual Build Test
Open `http://<SERVER-1-IP>:8080`, go to Dashboard > maven-build-job, and click Build Now.
Open the build's Console Output and verify:
Line 3 reads `Building remotely on maven-slave in workspace /home/ec2-user/jenkins/workspace/maven-build-job`.
`maven-war-plugin:3.5.1:war` builds `target/myapp.war` with `BUILD SUCCESS`.
`[DeployPublisher]` deploys `myapp.war` to Tomcat on Server 3 and ends with `Finished: SUCCESS`.
Open `http://<SERVER-3-IP>:8080/myapp/` in your browser and confirm the live page loads.
3. Verify Automated Push-to-Deploy
Edit `src/main/webapp/index.jsp` in GitHub (for example, update the heading text) and commit directly to `main`.
Within 5–10 seconds, Jenkins automatically triggers a new build on `maven-slave` and redeploys `myapp.war` to Server 3.
Refresh `http://<SERVER-3-IP>:8080/myapp/` to confirm your updated changes are live.
---
Quick Troubleshooting Reference
Symptom	Cause	Fix
`mvn: command not found`	Job ran on Jenkins Master (`built-in node`) instead of Server 2.	Enable Restrict where this project can be run and set Label Expression to `maven-slave`.
`AccessDeniedException: /jenkins`	Agent `-workDir` set to `/jenkins` instead of `/home/ec2-user/jenkins`.	Update Remote root directory in Jenkins Node config to `/home/ec2-user/jenkins` and restart `agent.jar`.
`Cannot access defaults field of Properties`	Legacy `maven-war-plugin` (`2.2`) incompatible with Java 21.	Upgrade `maven-war-plugin` to `3.5.1` in `pom.xml`.
`mvn -version` shows Java 17	`maven` package installed Java 17 as default.	Run `sudo alternatives --set java` to Java 21 and export `JAVA_HOME` in `~/.bashrc`.
Tomcat deploy fails (`401`/`403` or timeout)	Missing `manager-script` role, active `RemoteAddrValve`, or closed port `8080`.	Check `tomcat-users.xml`, comment out `RemoteAddrValve` in `context.xml`, restart Tomcat, and open port `8080` in AWS Security Group.

