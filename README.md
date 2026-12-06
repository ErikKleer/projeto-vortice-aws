# Project Vórtice: On-Demand Minecraft Server with Serverless Automation on AWS

> 🇧🇷 [Leia em português](README.pt-BR.md)

## 📄 Summary

Project Vórtice is a cost-optimized platform for hosting a private Minecraft server on AWS. **It was built as a hands-on study of core AWS services and as preparation for the AWS Certified Cloud Practitioner exam.** The server runs on demand: a web dashboard starts it through a serverless backend, and an event-driven sensor shuts it down when nobody is playing, bringing idle cost down to zero.

---

## 🖥️ Control Panel

A simple web interface starts the server and shows its current status, including the IP address to connect to.

---

## 🎯 The Problem

A private game server hosted 24/7 in the cloud costs money even when no one is online. Starting and stopping it by hand is slow, needs technical access, and is not friendly for a group of players.

---

## 💡 The Solution

An automated, event-driven system on AWS made of:

1. **Web control panel:** a static site that starts the server with one click and shows its status.
2. **Serverless automation engine:** API Gateway and Lambda functions that start and stop the EC2 instance asynchronously.
3. **Real-time inactivity sensor:** an event-driven flow that detects when the last player leaves (from the game logs) and starts a shutdown sequence with a grace period.
4. **Secure, resilient operations:** secrets management, automatic game startup, proactive monitoring and automatic backups.

---

## 🏛️ Architecture

The design favors serverless, event-driven and managed services to keep cost low and the system robust.

### 1. Web dashboard access

![Diagram: web dashboard access](images/AWS1.png)

The user opens the public URL served by **Amazon CloudFront**, which acts as a CDN and enforces **HTTPS**. CloudFront serves the static files (`index.html` and assets) hosted on **Amazon S3** with static website hosting.

### 2. Start request (asynchronous)

![Diagram: server start request](images/AWS2.png)

Clicking "Start server" sends `POST /start-server` to **Amazon API Gateway**, which invokes the **AWS Lambda** function `vortex-start-server-function`. The Lambda only sends `StartInstances` to the **Amazon EC2** instance and immediately returns "command received". The instance boots in the background.

### 3. Status check (polling)

![Diagram: server status check](images/AWS3.png)

The frontend then polls `GET /server-status` every 10 seconds. API Gateway invokes `vortex-get-server-status-function`, which calls `DescribeInstances` and returns the state (`pending`, `running`, `stopped`) and the public IP once the instance is `running`. Polling stops when the state is `running` or `stopped`.

### 4. Automatic shutdown (event-driven)

![Diagram: automatic server shutdown](images/AWS4.png)

When the last player leaves, Minecraft writes a log line on the **Amazon EBS** volume. The **CloudWatch Agent** ships it to **CloudWatch Logs**, where a **subscription filter** matches "lost connection" and invokes the `stopServer` **Lambda** right away.

The Lambda reads the RCON password from **SSM Parameter Store** and uses **SSM Run Command** to run `mcrcon list` on the instance and confirm that the player count is really zero. If it is, instead of stopping right away, it creates a one-time schedule in **Amazon EventBridge Scheduler** to run again in 5 minutes. On the second run it checks the player count again and, if it is still zero, calls `StopInstances`.

### 5. Continuous monitoring and security

![Diagram: continuous monitoring and security](images/AWS5.png)

While the instance runs, metrics (CPU, network, player count) go to **CloudWatch Metrics** and a **CloudWatch dashboard**. **Alarms** on metrics such as `CPUUtilization` notify the administrator by email through **Amazon SNS**. **AWS Data Lifecycle Manager (DLM)** takes automatic **EBS** snapshots. **AWS IAM** limits each component to the permissions it needs, and **SSM Parameter Store** keeps the RCON password as a `SecureString`.

---

## ✨ Features

- **On-demand start** from the web dashboard.
- **Asynchronous status** with startup progress and the dynamic IP.
- **Event-driven shutdown** that reacts as soon as the last player leaves.
- **Grace period** of 5 minutes before the final shutdown.
- **Zero idle cost:** the EC2 instance stops automatically.
- **Secure secret:** RCON password managed in SSM Parameter Store.
- **HTTPS frontend** served by CloudFront.
- **Game autostart:** a `systemd` service starts Minecraft when the instance boots.
- **Monitoring and alerts** through a CloudWatch dashboard and SNS notifications.
- **Automatic backups** with DLM.

---

## 🛠️ Tech Stack

- **Compute:** Amazon EC2 (t2.micro, configurable), AWS Lambda (Python 3.11+ with Boto3)
- **Networking:** Amazon VPC, security groups, Amazon API Gateway (HTTP API), Amazon CloudFront
- **Storage:** Amazon S3 (static website hosting), Amazon EBS
- **Monitoring and logs:** Amazon CloudWatch (Logs, Metrics, Alarms, Dashboards, Agent)
- **Automation and management:** Amazon EventBridge Scheduler, AWS Systems Manager (Run Command, Parameter Store), AWS Data Lifecycle Manager
- **Security:** AWS IAM (roles, policies, trust relationships)
- **Notifications:** Amazon SNS
- **Server:** Amazon Linux 2023, `systemd`, `mcrcon`
- **Frontend:** HTML, CSS, vanilla JavaScript

---

## 📁 Repository Structure

```
frontend/index.html                      # control panel (hosted on S3 + CloudFront)
lambda_functions/start_server_lambda.py  # POST /start-server
lambda_functions/get_status_lambda.py    # GET /server-status
lambda_functions/stop_server_lambda.py   # event-driven shutdown with grace period
sensor_script/check_players.sh           # player count check on the instance
```

---

## 🚀 Development Journey

1. **Foundation (EC2, manual control):** an **EC2** instance hosted the server on an **EBS** volume, operated by hand over SSH.
2. **Serverless backend:** **API Gateway** became the HTTP entry point, and Python **Lambda** functions (Boto3) called `StartInstances` and `DescribeInstances`.
   - *Challenge:* the 30-second API Gateway limit forced a move to an **asynchronous architecture** with frontend polling.
3. **Frontend delivery:** the dashboard moved to **S3** static hosting behind **CloudFront** for HTTPS and performance.
   - *Challenge:* **CORS** on API Gateway had to allow requests from the CloudFront domain.
4. **Smart shutdown:** periodic checks were replaced by an event-driven flow (CloudWatch Agent → CloudWatch Logs → subscription filter → Lambda), a real-time player check with **SSM Run Command**, and a 5-minute grace period with **EventBridge Scheduler**.
   - *Challenge:* debugging **IAM** permissions (`iam:PassRole`, `lambda:InvokeFunction`) and trust policies between Lambda and Scheduler.
5. **Security and robustness:** the RCON password moved to **SSM Parameter Store**, a `systemd` service made startup automatic, IAM policies were narrowed to least privilege, and dashboards, alarms, SNS and DLM backups were added.

---

## 🤔 Challenges and Lessons Learned

- **Resource limits:** the `t2.micro` instance had performance issues, solved with troubleshooting (status checks, EC2 screenshots) and tuning Minecraft's `view-distance`.
- **API timeouts:** the 30-second API Gateway limit required moving from synchronous to asynchronous calls.
- **IAM permissions and trust:** getting `iam:PassRole`, `lambda:InvokeFunction` and service trust policies right was key to the event-driven flow.
- **Serverless debugging:** CloudWatch Logs was essential to understand what happened inside each Lambda.
- **AWS details:** minimum `TimeoutSeconds` in SSM, CORS configuration, and the different service principals in IAM policies.

---

## 📜 License

See [LICENSE](LICENSE).
