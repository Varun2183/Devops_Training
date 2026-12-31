# Day 8 – Amazon EC2 Fundamentals

Welcome to Day 8 of your AWS learning roadmap\!

Today, we’ll learn **Amazon EC2 (Elastic Compute Cloud)** in a practical way. EC2 is one of the most important AWS services for the Solutions Architect Associate exam and entry-level Cloud Engineer roles.

By the end of this lesson, you should understand how to choose, launch, connect to, secure, and monitor an EC2 instance.

## 1. What is Amazon EC2?

Amazon EC2 is an AWS service that provides virtual servers in the cloud.

You can use an EC2 instance to\:

- Host a Node.js, Python, Java, or PHP application.
- Run web servers such as Nginx or Apache.
- Host APIs and backend services.
- Run background jobs and scripts.
- Deploy development and testing environments.

Think of EC2 as renting a computer from AWS instead of purchasing and maintaining physical hardware.

**Example\:** Suppose you have a Node.js application. You can launch an Ubuntu EC2 instance, install Node.js, deploy your application, and make it accessible through a web server.

## 2. EC2 Instance Types

An EC2 instance type determines the amount of CPU, memory, storage, and networking capacity available to your virtual server.

AWS provides different instance families for different workloads.

| Instance family | Best suited for | Example workload |
|--------|--------|--------|
| General purpose (T, M) | Balanced CPU and memory | Web applications |
| Compute optimized (C) | High CPU performance | Batch processing |
| Memory optimized (R, X) | Large memory requirements | In-memory databases |
| Storage optimized (I, D) | High local storage performance | Data processing |
| Accelerated computing (P, G) | GPUs and specialized hardware | Machine learning |

### Common instance examples

- `t3.micro` – small general-purpose workloads.
- `t3.small` – small applications with more resources.
- `m7i.large` – general-purpose workloads.
- `c7i.large` – compute-intensive workloads.
- `r7i.large` – memory-intensive workloads.

Instance availability and specifications vary by AWS Region and generation.

**Interview tip\:** If an application needs more CPU, consider a compute-optimized instance. If it needs more RAM, consider a memory-optimized instance.

## 3. EC2 Instance Naming Convention

Let's understand `t3.micro`\.

# t

**Family**

General purpose

# 3

**Generation**

Third generation

# micro

**Size**

Small size tier

Example: t3.micro

The size generally determines how much CPU and memory capacity the instance provides within that family.

## 4. What is an AMI?

AMI stands for **Amazon Machine Image**\.

An AMI is a template used to launch an EC2 instance. It contains the information required to create the instance, such as\:

- Operating system.
- Preconfigured software.
- Application configuration.
- Launch permissions and storage mappings.

Examples\:

- Ubuntu Server AMI.
- Amazon Linux AMI.
- Windows Server AMI.
- Custom AMI created from your configured EC2 instance.

**Real-world example\:**

You configure one EC2 instance with\:

- Ubuntu.
- Node.js.
- Nginx.
- Required application dependencies.

You create an AMI from it. Later, you can launch multiple EC2 instances using the same image.

**Remember\:** An AMI is a template; an EC2 instance is the running virtual server.

## 5. What is an EC2 Key Pair?

A key pair is used to authenticate securely when connecting to an EC2 instance.

It contains two parts\:

| Key | Purpose |
|--------|--------|
| Public key | Stored/configured on the EC2 instance |
| Private key | Kept securely by you |

For Linux EC2 instances, SSH commonly uses the private key file (`.pem`\).

Example\:

```bash
ssh -i my-key.pem ubuntu@PUBLIC_IP
```

For Amazon Linux, the default SSH username is commonly `ec2-user`\. For Ubuntu, it is commonly `ubuntu`\.

**Security best practices\:**

- Never share your private key.
- Never upload private keys to GitHub.
- Restrict access to private key files.
- Prefer Systems Manager Session Manager when configured and suitable, rather than exposing SSH to the internet.
- Do not allow SSH from `0.0.0.0/0` in production.

## 6. What is EBS?

EBS stands for **Elastic Block Store**\.

EBS provides persistent block storage volumes for EC2 instances.

Think of EBS as the hard disk attached to your virtual server.

Example\:

Your EC2 instance has\:

- Operating system.
- Application files.
- Logs.
- Database files (where appropriate).

These can be stored on EBS volumes.

### Important EBS concepts

| Feature | Explanation |
|--------|--------|
| Volume | Virtual block storage device |
| Snapshot | Point-in-time backup of a volume |
| Encryption | Protects stored data |
| Root volume | Volume containing the operating system |
| Additional volume | Extra storage attached to the instance |

**Important exam point\:** EBS volumes are normally tied to an Availability Zone. To use a snapshot to create a volume in another AZ, create the new volume from that snapshot in the target AZ.

### EBS vs Instance Store

| EBS | Instance Store |
|--------|--------|
| Persistent block storage | Temporary local storage |
| Data generally survives instance stop/start | Data can be lost when the instance stops or terminates, depending on lifecycle |
| Can be detached and reattached in supported situations | Physically attached to the host |
| Supports snapshots | No EBS-style snapshots |

## 7. EC2 Pricing Models

AWS provides multiple ways to pay for EC2.

| Pricing model | Explanation | Best use |
|--------|--------|--------|
| On-Demand | Pay for usage without a long-term commitment | Short-term or unpredictable workloads |
| Reserved Instances | Commitment-based pricing for eligible usage | Predictable workloads |
| Savings Plans | Commit to a consistent hourly spend for a term | Flexible long-term usage |
| Spot Instances | Use spare AWS capacity at a discount | Fault-tolerant workloads |
| Dedicated Hosts | Physical server dedicated to your use | Licensing and compliance needs |

### Understand Spot Instances

Spot Instances can be significantly cheaper than On-Demand instances, but AWS can interrupt them when capacity is needed.

Good use cases\:

- Batch processing.
- Data analysis jobs.
- CI/CD build workers.
- Distributed processing.

Avoid depending exclusively on Spot Instances for workloads that cannot tolerate interruptions.

## 8. Important EC2 Concepts

| Concept | Meaning |
|--------|--------|
| Instance ID | Unique identifier of an EC2 instance |
| Public IP | Address reachable from the internet when networking permits |
| Private IP | Address used for private network communication |
| Security Group | Instance-level virtual firewall |
| EBS | Persistent block storage |
| AMI | Template used to launch an instance |
| Key Pair | SSH authentication mechanism |
| User Data | Script that can run during instance launch |
| Instance Profile | Mechanism for providing an IAM role to an EC2 instance |

### What is User Data?

User Data allows you to pass startup instructions to an EC2 instance.

For example, you can automatically install Nginx when an Ubuntu instance launches.

```bash
#!/bin/bash

apt-get update -y
apt-get install -y nginx

systemctl enable nginx
systemctl start nginx
```

This is useful for automating server setup.

For production deployments, make scripts repeatable, handle errors, avoid embedding secrets, and verify that the application actually started.

## 9. Practical Lab – Launch an EC2 Instance

Let's understand how to launch an Ubuntu EC2 instance through the AWS Console.

**Step 1: Open EC2**

1. Log in to AWS Management Console.
2. Search for EC2.
3. Open the EC2 dashboard.
4. Select **Launch instance**\.

**Step 2: Configure the instance**

| Setting | Suggested value |
|--------|--------|
| Name | `day8-demo-server` |
| AMI | Ubuntu Server |
| Instance type | `t3.micro` if eligible and available |
| Key pair | Create a new key pair |
| Network | Default VPC for this introductory lab |
| Public IP | Enable if you need direct SSH access |
| Storage | Default root volume |

**Step 3: Configure the Security Group**

For a basic SSH lab\:

- Type: SSH
- Port: 22
- Source: My IP

Do not use `Anywhere` $`0.0.0.0/0`$ for SSH access.

**Step 4: Launch**

Click **Launch instance**\.

Wait until\:

- Instance state = Running.
- Status checks = 2/2 checks passed.

**Step 5: Connect to the instance**

Select the instance and click **Connect**\.

You can use EC2 Instance Connect if it is supported and configured, or connect through SSH using your private key.

Example\:

```bash
ssh -i my-key.pem ubuntu@YOUR_PUBLIC_IP
```

**Step 6: Verify the server**

Run\:

```bash
whoami
```

```bash
hostname
```

```bash
uptime
```

```bash
ip addr
```

Check whether the operating system is Ubuntu\:

```bash
cat /etc/os-release
```

**Step 7: Install and verify Nginx**

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
```

To access the default Nginx page from your browser, add an inbound HTTP rule to the Security Group\:

- Type: HTTP
- Port: 80
- Source: `0.0.0.0/0` for this public web-server demonstration.

Open\:

```text
http://YOUR_PUBLIC_IP
```

You should see the Nginx welcome page.

(Cost reminder) Check the instance, EBS volume, and public IPv4 pricing applicable to your account and Region. When finished, terminate the lab instance and check for any separately retained resources. Stopping an instance alone may not stop all charges.

## 10. Production Architecture – Node.js Application on EC2

Let's connect today's concepts to a real deployment.

A typical production architecture\:

1. Users access the application through the internet.
2. An Application Load Balancer receives HTTP/HTTPS requests.
3. The load balancer forwards requests to EC2 instances in private subnets.
4. EC2 instances run the Node.js application.
5. An IAM role provides secure access to AWS services.
6. EBS provides persistent block storage where required.
7. CloudWatch monitors application and instance metrics.
8. Auto Scaling adjusts EC2 capacity based on demand.

**Production best practices\:**

- Use an Application Load Balancer for incoming application traffic.
- Deploy across multiple Availability Zones.
- Keep application instances in private subnets when possible.
- Use IAM roles instead of hardcoded AWS access keys.
- Encrypt EBS volumes.
- Use Systems Manager for secure administration.
- Use Auto Scaling for capacity management.
- Monitor health checks, logs, and metrics.

---

## 11. Interview Question

**Scenario\:**

A company has a Node.js application running on one EC2 instance. The application is becoming popular, and traffic is increasing.

The company wants to\:

- Handle increased traffic.
- Avoid a single point of failure.
- Store application data persistently.
- Securely access S3 from the application.
- Monitor the EC2 instance.

**Your task\:** Explain how you would improve this architecture using AWS services.

Think about\:

- Which load balancer would you use?
- How would you launch multiple EC2 instances?
- How would you distribute them across Availability Zones?
- How would the application securely access S3?
- Which service would you use for monitoring?

---
## Next: Day 9 – EC2 Advanced Concepts

We'll cover Auto Scaling Groups, Launch Templates, Application Load Balancers, Target Groups, health checks, and scaling policies.

---
