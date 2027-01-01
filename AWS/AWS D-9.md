# Day 9 – EC2 Advanced Concepts: Load Balancing and Auto Scaling

Welcome to Day 9\!

Yesterday, you learned how to launch and manage an EC2 instance. Today, we'll learn how to run applications reliably when traffic increases and servers fail.

These concepts are extremely important for the **AWS Solutions Architect Associate (SAA-C03)** exam and entry-level AWS Cloud Engineer interviews.

## 1. Why do we need EC2 Auto Scaling?

Imagine you have a Node.js application running on one EC2 instance.

Initially, 100 users access your application. Your server handles the traffic comfortably.

Suddenly, 10,000 users visit your application.

Your single EC2 instance might become overloaded.

Possible problems\:

- High CPU utilization.
- Slow application response.
- Server crashes.
- Application downtime.
- Poor user experience.

One solution is to add more EC2 instances automatically.

This is called **Auto Scaling**\.

## 2. What is an Auto Scaling Group (ASG)?

An Auto Scaling Group automatically maintains the desired number of EC2 instances.

It can\:

- Launch new EC2 instances when demand increases.
- Terminate instances when demand decreases.
- Replace unhealthy instances.
- Maintain a minimum number of running instances.
- Distribute instances across multiple Availability Zones.

### Important ASG settings

| Setting | Meaning | Example |
|--------|--------|--------|
| Minimum capacity | Lowest number of instances | 2 |
| Desired capacity | Target number of instances | 2 |
| Maximum capacity | Highest number of instances | 5 |

Example\:

**Auto Scaling Group configuration**

# 2

Minimum

# 2

Desired

# 5

Maximum

---

**Traffic increases**

Before scaling **2 instances**

(Running)

Scale out

(5 instances – maximum capacity)

**Important terminology\:**

- Scale out = Add more EC2 instances.
- Scale in = Remove EC2 instances.
- Horizontal scaling = Increase or decrease the number of servers.
- Vertical scaling = Increase or decrease the resources of an individual server, such as CPU or RAM.

### Interview question

What is the difference between horizontal and vertical scaling?

**Answer\:** Horizontal scaling adds or removes servers. Vertical scaling increases or decreases the resources of an existing server.

## 3. What is a Launch Template?

A Launch Template contains the configuration AWS uses to launch EC2 instances.

It can define\:

- AMI.
- Instance type.
- Key pair.
- Security Groups.
- IAM instance profile.
- EBS storage.
- User Data.
- Network configuration.

### Real-world example

Suppose you need five EC2 instances running the same Node.js application.

Instead of configuring each instance manually, create a Launch Template.

Your template might contain\:

| Configuration | Value |
|--------|--------|
| AMI | Ubuntu |
| Instance type | t3.micro |
| Security Group | Application-SG |
| IAM Role | EC2-S3-Role |
| User Data | Node.js deployment script |
| Storage | Encrypted EBS |

The Auto Scaling Group uses this Launch Template to launch instances consistently.

**Exam tip\:** Launch Templates are the recommended modern option for defining EC2 launch configurations. Launch Configurations are the older, legacy feature.

## 4. What is Elastic Load Balancing (ELB)?

Imagine your application runs on three EC2 instances.

If all users send requests to one instance, that instance can become overloaded.

A Load Balancer distributes incoming requests across multiple healthy targets.

Example\:

```text
             Users
                |
                v
       Application Load Balancer
                |
       ---------------------
       |         |         |
       v         v         v
     EC2-1     EC2-2     EC2-3
```

Benefits\:

- Distributes incoming traffic.
- Improves application availability.
- Routes requests to healthy targets.
- Supports scalable application architectures.
- Can terminate HTTPS connections.

## 5. Types of AWS Load Balancers

AWS provides four major Elastic Load Balancing types.

**1\. Application Load Balancer (ALB)**

(Layer 7)

- Works with HTTP and HTTPS.
- Supports path-based routing.
- Supports host-based routing.
- Suitable for web applications and APIs.

Example: `/api` routes to one target group and `/admin` to another.

---

**2\. Network Load Balancer (NLB)**

(Layer 4)

- Handles TCP, UDP and TLS traffic.
- Designed for very high performance and low latency.
- Supports static IP addresses.

Example: High-throughput TCP applications.

---

**3\. Gateway Load Balancer (GWLB)**

(Layer 3)

- Distributes traffic to virtual network appliances.
- Used with firewalls and intrusion detection systems.
- Uses GENEVE encapsulation.

Example: Deploying third-party network security appliances.

---

**4\. Classic Load Balancer (CLB)**

(Legacy)

- Older generation load balancer.
- Supports basic Layer 4 and Layer 7 load balancing.
- Generally prefer ALB or NLB for new architectures.

### ALB vs NLB – Important exam comparison

| Feature | ALB | NLB |
|--------|--------|--------|
| OSI layer | Layer 7 | Layer 4 |
| Protocols | HTTP, HTTPS | TCP, UDP, TLS |
| Path-based routing | Yes | No |
| Host-based routing | Yes | No |
| Static IP | Not directly as a fixed frontend IP | Yes |
| Common use | Web apps and APIs | High-performance network traffic |

Remember\:

- Web application → ALB.
- High-performance TCP/UDP application → NLB.
- Security appliance inspection → GWLB.

## 6. What is a Target Group?

A Target Group tells a load balancer where to send incoming requests.

Targets can include\:

- EC2 instances.
- IP addresses.
- Lambda functions (for supported ALB configurations).

Example\:

```text
        Application Load Balancer
                    |
                    v
              Target Group
               /        \
              v          v
           EC2-1       EC2-2
```

A Target Group also defines health checks.

### Target Group health checks

A health check verifies whether a target can receive traffic.

For a Node.js application, you might configure\:

```text
Protocol: HTTP
Path: /health
Port: Traffic port
Success code: 200
```

Your Node.js application should respond to `/health` with HTTP status code 200 when it is ready to receive traffic.

Example\:

```javascript
app.get("/health", (req, res) => {
  res.status(200).json({
    status: "healthy"
  });
});
```

If a target becomes unhealthy, the load balancer stops routing new requests to it.

**Important\:** An unhealthy target is not automatically terminated just because the load balancer marks it unhealthy. An Auto Scaling Group can use load balancer health checks to replace unhealthy instances when configured.

## 7. What is a Scaling Policy?

A Scaling Policy determines when an Auto Scaling Group should add or remove EC2 instances.

AWS supports different scaling approaches.

| Scaling policy | Explanation |
|--------|--------|
| Target Tracking | Maintains a selected metric around a target value |
| Step Scaling | Adjusts capacity by different amounts based on alarm thresholds |
| Simple Scaling | Performs scaling based on a single alarm and adjustment |
| Scheduled Scaling | Changes capacity at scheduled times |
| Predictive Scaling | Uses forecasts to plan capacity ahead of expected demand |

### Example: Target Tracking Scaling

Suppose your target CPU utilization is 50%.

- CPU reaches a sustained level above the target → ASG may scale out.
- CPU stays below the target → ASG may scale in.

**Remember\:** CloudWatch provides metrics and alarms. Auto Scaling uses scaling policies to adjust capacity.

## 8. High Availability Architecture

Let's combine today's concepts into a production-style architecture for a Node.js application.

Architecture\:

1. Users access the application over HTTPS.
2. An Application Load Balancer receives incoming requests.
3. The ALB operates across public subnets in two Availability Zones.
4. An Auto Scaling Group manages EC2 instances in private subnets across those AZs.
5. A Target Group tracks application instance health.
6. CloudWatch monitors CPU utilization and other metrics.
7. The Auto Scaling Group launches or terminates instances based on scaling policies.
8. An Amazon RDS database can store application data separately.

### Why deploy across multiple AZs?

Suppose your application has two EC2 instances\:

- EC2-1 in Availability Zone A.
- EC2-2 in Availability Zone B.

If Availability Zone A experiences an issue, the application can continue serving traffic through healthy targets in Availability Zone B, provided it has enough capacity.

This improves availability and reduces the impact of a single-AZ failure.

## 9. Practical Lab – Explore Auto Scaling and Load Balancing

Today, explore these services through the AWS Console.

(Console exploration recommended)

**Step 1: Open EC2**

- Open AWS Console.
- Search for EC2.
- In the left navigation, find **Load Balancing**\.
- Explore Load Balancers and Target Groups.

**Step 2: Explore Launch Templates**

- Open Launch Templates.
- Examine the configuration fields.
- Identify AMI, instance type, IAM role, Security Group, EBS and User Data.

**Step 3: Explore Auto Scaling Groups**

- Open Auto Scaling Groups.
- Explore the options for minimum, desired and maximum capacity.
- Find the options for Availability Zones and subnets.
- Explore scaling policies and health checks.

**Step 4: Explore CloudWatch**

- Open CloudWatch.
- Find EC2 metrics.
- Explore CPU utilization and status check metrics.

**Cost warning\:** You can explore the console without creating resources. Creating an ALB, NAT Gateway, EC2 instances and other resources can incur charges. Do not create a full production architecture just for this lab. Clean up any resources you create.

## 10. Important Interview Questions

**Q1. What is the difference between Auto Scaling and Load Balancing?**

Auto Scaling adjusts the number of EC2 instances based on demand and health. Load Balancing distributes requests across registered targets.

**Q2. What happens when an EC2 instance becomes unhealthy?**

The load balancer stops sending new traffic to that unhealthy target. If the Auto Scaling Group is configured with load balancer health checks, it can replace the unhealthy instance.

**Q3. What is the difference between ALB and NLB?**

ALB works at Layer 7 and supports HTTP/HTTPS routing features such as path-based routing. NLB works at Layer 4 and handles TCP, UDP and TLS traffic.

**Q4. What is a Launch Template?**

A reusable configuration that defines how EC2 instances should be launched.

**Q5. What is Target Tracking Scaling?**

A scaling policy that adjusts capacity to maintain a chosen metric around a target value, such as average CPU utilization.

---

## 11. Day 9 Interview Scenario

**Scenario\:**

An e-commerce company has a Node.js application running on EC2.

During normal hours, it receives 500 users. During a sale, traffic increases to 20,000 users.

The company wants\:

- Automatically increase EC2 instances during high traffic.
- Automatically decrease instances when traffic drops.
- Distribute traffic across healthy EC2 instances.
- Continue operating if one Availability Zone becomes unavailable.
- Detect unhealthy application instances.

**Your task\:** Design the AWS architecture.

Explain how you would use\:

1. Application Load Balancer.
2. Target Groups.
3. Launch Templates.
4. Auto Scaling Groups.
5. CloudWatch.
6. Multiple Availability Zones.

Try to explain it as if you are answering an interviewer.

---


**Next: Day 10 – AWS Storage Services**

We'll learn Amazon S3, S3 storage classes, lifecycle policies, versioning, replication, encryption, EBS vs EFS, and storage architecture scenarios.

---