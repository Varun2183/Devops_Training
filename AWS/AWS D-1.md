# AWS Solutions Architect Associate (SAA-C03) – Complete 12-Week Learning Roadmap

# From AWS Beginner to Certified Solutions Architect

(Beginner friendly) (12 weeks) (Hands-on learning)

# 84

Days of structured learning

# 2–3 hrs

Daily study commitment

# 8+

Practical AWS projects

# 5

Full-length mock exams

Your learning journey will have two parallel objectives\:

1. **Certification\:** Understand AWS services, compare architecture choices and solve SAA-C03 scenario-based questions.
2. **Career preparation\:** Build practical AWS skills, understand Linux and networking, deploy applications and create a GitHub portfolio.

You do not need professional IT experience to begin. We will build your knowledge from the fundamentals.

---

# 1. Your starting point and prerequisites

## What you need to know before starting

You do not need to master programming, Linux, networking or DevOps before starting AWS.

However, you should gradually learn the following\:

| Subject | Required beginner knowledge |
|--------|--------|
| Computer fundamentals | CPU, RAM, storage, operating systems |
| Networking | IP addresses, DNS, HTTP, ports |
| Linux | Commands, files, permissions, SSH |
| Programming | Basic JavaScript and Node.js |
| Databases | Tables, SQL, relational databases |
| Git | Repository, commit, push, pull |
| Cloud | Virtual machines, storage, networking |

## Tools to prepare

**AWS Management Console**

Your primary interface for creating and managing AWS resources.

---

**Ubuntu Linux**

For learning Linux commands and deploying applications.

---

**Visual Studio Code**

For writing configuration files, application code and documentation.

---

**Git and GitHub**

For maintaining your cloud engineering portfolio.

---

**Terraform**

For learning Infrastructure as Code after understanding AWS fundamentals.

## AWS account preparation and cost safety

Create an AWS account using your own email address and enable MFA immediately.

As of December 2026, AWS advertises a new-customer Free account plan with up to $200 in credits, including $100 at sign-up and opportunities to earn additional credits. The Free plan is limited to selected services and has a limited duration. Existing accounts may not qualify. Check the current terms before creating your account.  [AWS Free Tier](https://aws.amazon.com/free/?utm_source=chatgpt.com) [Amazon Web Services, Inc.](https://aws.amazon.com/free/free-tier-faqs/?utm_source=chatgpt.com)

**Important\:** Free Tier does not mean every AWS service or configuration is free.

For our labs\:

- Use the AWS Mumbai region (`ap-south-1`\) unless a lab requires another region.
- Set up billing alerts and budgets.
- Never leave unused EC2 instances, NAT Gateways, load balancers or RDS databases running.
- Delete resources after completing labs.
- Do not expose SSH or database ports to the entire internet.
- Never use your AWS root account for everyday administration.

(Potentially chargeable) NAT Gateway, Application Load Balancer, EC2, RDS, EBS, public IPv4 addresses, CloudFront data transfer and several networking services can incur charges. Check the pricing calculator before creating them.

---

# 2. Complete 12-week learning roadmap

The roadmap follows the four official SAA-C03 domains, rather than treating all AWS services as equally important.

## Phase overview

1. **Weeks 1–2: Cloud and IT fundamentals**
   
   (Foundation)
   
   Cloud computing, networking, Linux, AWS infrastructure, IAM and pricing.
2. **Weeks 3–4: Compute and storage**
   
   EC2, AMIs, Auto Scaling, ELB, Lambda, S3, EBS, EFS and backup.
3. **Weeks 5–6: AWS networking**
   
   VPC, subnets, routing, security, NAT, endpoints, Route 53 and CloudFront.
4. **Weeks 7–8: Databases and application integration**
   
   RDS, Aurora, DynamoDB, caching, SQS, SNS, EventBridge and Step Functions.
5. **Weeks 9–10: Security, monitoring and architecture**
   
   KMS, Secrets Manager, CloudTrail, CloudWatch, Config, Systems Manager and Well-Architected.
6. **Week 11: Advanced architecture and projects**
   
   High availability, disaster recovery, hybrid cloud and three-tier applications.
7. **Week 12: Certification preparation**
   
   Full-length mock exams, revision, weak-area analysis and final preparation.

## Phase 1 – Cloud computing fundamentals

(Weeks 1–2)

**Objective\:** Understand how cloud computing works before learning individual AWS services.

| Topic | What you will learn |
|--------|--------|
| Cloud computing | On-demand computing resources |
| IaaS | Infrastructure as a Service |
| PaaS | Platform as a Service |
| SaaS | Software as a Service |
| Deployment models | Public, private and hybrid cloud |
| AWS infrastructure | Regions, AZs and Edge Locations |
| Shared Responsibility | AWS security responsibilities versus customer responsibilities |
| AWS pricing | Pay-as-you-go, reservations, Savings Plans and data transfer |
| IAM | Authentication, authorization, users, roles and policies |
| Linux | Basic terminal commands |
| Networking | IP, DNS, TCP, UDP, HTTP, HTTPS and ports |

**Real-world example**

Imagine an e-commerce website.

Without cloud computing, the company might buy physical servers, install operating systems and maintain its own data centre.

With AWS, it can launch EC2 virtual machines, store product images in S3 and use RDS for its database.

**Architecture concept\:**

```mermaid

flowchart TB
    U["Customers"] --> W["Web Application"]
    W --> E["Amazon EC2"]
    E --> S["Amazon S3"]
    E --> D["Amazon RDS"]
    A["AWS Infrastructure"] --> E
    A --> S
    A --> D
```

**Milestone\:** Explain what cloud computing is, identify AWS infrastructure components and understand basic IAM permissions.

## Phase 2 – AWS compute and storage

(Weeks 3–4)

**Objective\:** Learn how applications run and where their data is stored.

### Compute services

| Service | What it does | Main exam concept |
|--------|--------|--------|
| Amazon EC2 | Virtual servers | Instance types, pricing and scaling |
| EC2 AMIs | Machine templates | Repeatable server deployment |
| Launch Templates | EC2 configuration templates | Standardized launches |
| Auto Scaling Groups | Automatically adjusts instance count | Elasticity and availability |
| Elastic Load Balancing | Distributes incoming traffic | High availability |
| AWS Lambda | Runs code without managing servers | Serverless compute |
| Amazon ECS | Container orchestration | Container management |
| Amazon EKS | Managed Kubernetes | Kubernetes workloads |
| AWS Fargate | Serverless container compute | No EC2 server management |

### Storage services

| Service | What it does | Main exam concept |
|--------|--------|--------|
| Amazon S3 | Object storage | Durability, classes and lifecycle |
| S3 Glacier classes | Archival storage | Retrieval time and cost |
| EBS | Block storage | EC2-attached volumes |
| EFS | Shared file storage | Linux shared filesystem |
| FSx | Managed specialized file systems | Windows, Lustre and others |
| AWS Backup | Centralized backup management | Backup policies and recovery |

Important distinctions\:

- EC2 runs applications.
- EBS stores block-level data for EC2.
- EFS provides shared file storage.
- S3 stores objects such as images, documents and backups.
- Lambda executes event-driven code without provisioning servers.

**Architecture concept\:**

```mermaid

flowchart TD
    U["Users"] --> ALB["Application Load Balancer"]
    ALB --> ASG["Auto Scaling Group"]
    ASG --> EC2A["EC2 Instance A"]
    ASG --> EC2B["EC2 Instance B"]
    EC2A --> S3["Amazon S3"]
    EC2B --> S3
    EC2A --> EBS["EBS Volume"]
    EC2B --> EBS2["EBS Volume"]
```

**Milestone\:** Launch and manage EC2 instances, host an S3 website and understand how to build scalable compute architectures.

## Phase 3 – AWS networking

(Weeks 5–6)

**Objective\:** Understand how AWS resources communicate securely.

This is one of the most important parts of your preparation.

| Service/concept | Purpose | Exam importance |
|--------|--------|--------|
| Amazon VPC | Private virtual network | Very high |
| Subnets | Divide network into segments | Very high |
| Route Tables | Control traffic routes | Very high |
| Internet Gateway | Internet connectivity | Very high |
| NAT Gateway | Outbound internet for private resources | Very high |
| Security Groups | Stateful virtual firewall | Very high |
| Network ACLs | Stateless subnet firewall | High |
| Elastic IP | Static public IPv4 address | Medium |
| VPC Peering | Connect two VPCs | High |
| VPC Endpoints | Private connectivity to supported AWS services | High |
| Transit Gateway | Central network hub | High |
| Route 53 | DNS service | High |
| CloudFront | Content delivery network | High |
| Direct Connect | Dedicated network connection | Medium |
| Site-to-Site VPN | Encrypted network connection | High |

### Secure VPC architecture

```mermaid

flowchart TB
    Internet["Internet"] --> IGW["Internet Gateway"]
    IGW --> Public["Public Subnet"]
    Public --> ALB["Load Balancer"]
    Public --> NAT["NAT Gateway"]
    ALB --> Private["Private Application Subnet"]
    Private --> EC2["EC2 Application"]
    EC2 --> DB["Private Database Subnet"]
    Private --> NAT
    NAT --> IGW
```

Understand\:

- Public subnet: Has a route to an Internet Gateway.
- Private subnet: Does not have a direct route to an Internet Gateway.
- Security Group: Controls traffic at resource/network-interface level.
- NACL: Controls traffic at subnet level.
- NAT Gateway: Allows private subnet resources to initiate supported outbound connections.

**Milestone\:** Design a VPC with public and private subnets and explain how traffic flows.

## Phase 4 – Databases and application integration

(Weeks 7–8)

### Database services

| Service | Type | Important distinction |
|--------|--------|--------|
| Amazon RDS | Relational database | Managed SQL databases |
| Amazon Aurora | Relational database | AWS-built MySQL/PostgreSQL-compatible database |
| DynamoDB | NoSQL database | Key-value and document workloads |
| ElastiCache | In-memory cache | Low-latency access |
| Read Replicas | Database read scaling | Read traffic distribution |
| Multi-AZ | High availability | Synchronous standby architecture for supported configurations |
| Database Backups | Recovery | Automated and manual backups |

### Application integration

| Service | What it does | When to use |
|--------|--------|--------|
| Amazon SQS | Message queue | Decouple applications |
| Amazon SNS | Pub/sub notifications | Fan-out messaging |
| EventBridge | Event routing | React to events |
| Step Functions | Workflow orchestration | Coordinate multiple tasks |

### Decoupled architecture

```mermaid

flowchart LR
    U["Customer"] --> API["Application"]
    API --> Q["Amazon SQS"]
    Q --> W["Worker Service"]
    W --> DB["Amazon DynamoDB"]
    W --> N["Amazon SNS"]
    N --> E["Email / Notification"]
```

**Milestone\:** Understand relational versus NoSQL databases, synchronous versus asynchronous communication and how to build decoupled applications.

## Phase 5 – Security, monitoring and management

(Weeks 9–10)

### Security and identity

| Service | Purpose |
|--------|--------|
| IAM Users | Human or programmatic identities |
| IAM Groups | Group IAM users and manage permissions |
| IAM Roles | Temporary, assumable permissions |
| IAM Policies | Permission documents |
| MFA | Additional authentication factor |
| AWS KMS | Managed encryption key service |
| Secrets Manager | Store and rotate secrets |
| Certificate Manager | Provision and manage certificates |
| AWS WAF | Filter web requests |
| AWS Shield | DDoS protection |
| AWS Organizations | Manage multiple AWS accounts |
| Service Control Policies | Set maximum available permissions for member accounts |

### Monitoring and management

| Service | Purpose |
|--------|--------|
| CloudWatch | Metrics, logs, alarms and monitoring |
| CloudTrail | API activity and account auditing |
| AWS Config | Resource configuration tracking and compliance |
| Systems Manager | Fleet management and operational tools |
| Trusted Advisor | Recommendations and checks |
| Well-Architected Framework | Architecture best practices |

**Important distinction\:**

- CloudWatch tells you how your resources are performing.
- CloudTrail tells you who performed API actions and when.
- AWS Config tracks resource configuration and evaluates compliance.

### AWS Well-Architected Framework

Learn all six pillars\:

1. Operational Excellence.
2. Security.
3. Reliability.
4. Performance Efficiency.
5. Cost Optimization.
6. Sustainability.

**Milestone\:** Explain how to secure AWS workloads, audit activity and monitor production systems.

## Phase 6 – Architecture, projects and examination

(Weeks 11–12)

You will combine your knowledge into real-world architectures.

Topics\:

- High availability.
- Fault tolerance.
- Scalability.
- Disaster recovery.
- Backup and restore.
- Pilot light and warm standby.
- Multi-AZ versus Multi-Region.
- Horizontal versus vertical scaling.
- Serverless architecture.
- Hybrid cloud.
- Cost optimization.
- Performance optimization.
- Security architecture.

**Milestone\:** Design a complete AWS application architecture from a business requirement.

---

# 3. Detailed daily study timetable – all 84 days

## Your daily 2–3 hour routine

Follow this timetable every day.

| Activity | Time |
|--------|--------|
| Learn the day's concept | 40 minutes |
| Study AWS service architecture | 30 minutes |
| AWS Console hands-on lab | 40 minutes |
| Practice questions | 20 minutes |
| Revision and notes | 10 minutes |
| **Total** | **140 minutes** |

On revision days, replace some theory time with quizzes and troubleshooting.

## Week 1 – Cloud computing fundamentals

(Beginner foundation)

| Day | Topics | Practical work |
|--------|--------|--------|
| 1 | What is cloud computing? | Understand traditional IT versus cloud |
| 2 | IaaS, PaaS, SaaS | Compare cloud service models |
| 3 | Public, private, hybrid cloud | Design simple cloud examples |
| 4 | AWS Global Infrastructure | Explore AWS Regions and AZs |
| 5 | Shared Responsibility Model | Identify customer versus AWS responsibilities |
| 6 | AWS pricing fundamentals | Explore AWS Pricing Calculator |
| 7 | Weekly revision and quiz | 25-question assessment |

## Week 2 – Networking, Linux and IAM

| Day | Topics | Practical work |
|--------|--------|--------|
| 8 | Networking fundamentals | Understand IP addresses and subnets |
| 9 | DNS, HTTP, HTTPS and ports | Use ping, curl and nslookup |
| 10 | Linux fundamentals | Practice terminal commands |
| 11 | SSH, users and permissions | Connect to a Linux machine or VM |
| 12 | IAM users and groups | Create a test IAM user |
| 13 | IAM roles, policies and MFA | Configure least-privilege access |
| 14 | Weekly revision and quiz | 30-question assessment |

## Week 3 – EC2 and compute

| Day | Topics | Practical work |
|--------|--------|--------|
| 15 | EC2 introduction | Explore EC2 dashboard |
| 16 | Instance types and pricing | Compare instance families |
| 17 | AMIs and EBS basics | Explore AMIs and volumes |
| 18 | Launch Templates | Create a template |
| 19 | Auto Scaling Groups | Create a small test ASG |
| 20 | Load Balancers | Explore ALB and target groups |
| 21 | Weekly assessment | EC2 architecture quiz |

## Week 4 – Advanced compute and storage

| Day | Topics | Practical work |
|--------|--------|--------|
| 22 | Lambda | Create a simple function |
| 23 | ECS, EKS and Fargate | Compare container options |
| 24 | S3 fundamentals | Create and upload to a bucket |
| 25 | S3 versioning and lifecycle | Enable versioning and lifecycle |
| 26 | S3 replication and storage classes | Compare storage choices |
| 27 | EBS, EFS and FSx | Compare storage types |
| 28 | AWS Backup and revision | Configure a backup plan where available |

## Week 5 – VPC fundamentals

| Day | Topics | Practical work |
|--------|--------|--------|
| 29 | VPC and CIDR | Create a custom VPC |
| 30 | Public and private subnets | Create two subnet types |
| 31 | Route Tables | Configure routing |
| 32 | Internet Gateway | Enable public connectivity |
| 33 | NAT Gateway | Understand private outbound access |
| 34 | Security Groups and NACLs | Configure network rules |
| 35 | Weekly assessment | Troubleshoot a VPC |

## Week 6 – Advanced networking

| Day | Topics | Practical work |
|--------|--------|--------|
| 36 | Elastic IP | Understand static addressing |
| 37 | VPC Peering | Study VPC connectivity |
| 38 | VPC Endpoints | Explore gateway and interface endpoints |
| 39 | Transit Gateway | Design hub-and-spoke connectivity |
| 40 | Route 53 | Configure DNS concepts |
| 41 | CloudFront | Understand content delivery |
| 42 | VPN and Direct Connect | Design hybrid connectivity |

## Week 7 – Database services

| Day | Topics | Practical work |
|--------|--------|--------|
| 43 | Relational database fundamentals | Practice SQL basics |
| 44 | RDS | Create a test database if cost permits |
| 45 | Aurora | Compare Aurora and RDS |
| 46 | Multi-AZ and Read Replicas | Design database availability |
| 47 | DynamoDB | Create a test table |
| 48 | ElastiCache | Understand caching |
| 49 | Database backups and revision | Database scenario quiz |

## Week 8 – Application integration

| Day | Topics | Practical work |
|--------|--------|--------|
| 50 | SQS | Create a queue |
| 51 | SNS | Create a notification topic |
| 52 | EventBridge | Understand event routing |
| 53 | Step Functions | Design a workflow |
| 54 | SQS versus SNS versus EventBridge | Compare messaging patterns |
| 55 | Serverless architecture | Connect Lambda with other services |
| 56 | Weekly assessment | Integration architecture quiz |

## Week 9 – AWS security

| Day | Topics | Practical work |
|--------|--------|--------|
| 57 | IAM advanced concepts | Review policies and roles |
| 58 | KMS | Study encryption and key policies |
| 59 | Secrets Manager | Store a test secret |
| 60 | Certificate Manager | Study TLS certificates |
| 61 | AWS WAF and Shield | Understand web protection |
| 62 | Organizations and SCPs | Study multi-account governance |
| 63 | Weekly assessment | Security scenario questions |

## Week 10 – Monitoring and management

| Day | Topics | Practical work |
|--------|--------|--------|
| 64 | CloudWatch | Create a test alarm |
| 65 | CloudTrail | Explore management events |
| 66 | AWS Config | Explore configuration history |
| 67 | Systems Manager | Study Session Manager and automation |
| 68 | Trusted Advisor | Review available checks |
| 69 | Well-Architected Framework | Evaluate a sample architecture |
| 70 | Weekly assessment | Monitoring and management quiz |

## Week 11 – Architecture and final projects

| Day | Topics | Practical work |
|--------|--------|--------|
| 71 | Three-tier architecture | Design web, app and database tiers |
| 72 | High availability | Build a multi-AZ design |
| 73 | Auto Scaling architecture | Configure scalable compute |
| 74 | Disaster recovery | Design backup and recovery |
| 75 | Hybrid cloud architecture | Design VPN connectivity |
| 76 | Serverless and decoupled design | Connect Lambda, SQS and DynamoDB |
| 77 | Cost optimization | Review architecture costs |

## Week 12 – Certification preparation

| Day | Topics | Practical work |
|--------|--------|--------|
| 78 | Full revision: compute and storage | 50 topic questions |
| 79 | Full revision: networking | 50 topic questions |
| 80 | Full revision: databases and security | 50 topic questions |
| 81 | Full revision: integration and monitoring | 50 topic questions |
| 82 | Mock examination 1 and analysis | 65 questions |
| 83 | Mock examinations 2 and 3 | Review weak areas |
| 84 | Mock examinations 4 and 5, readiness review | Final assessment and decision |

The five mocks are full-length practice assessments. On days 83–84, plan for additional study time if necessary; you do not need to complete all three in a single sitting. The final examination should be scheduled only when your scores and understanding support it.

---

# 4. AWS service learning checklist

This is your master syllabus. We will work through these services in the daily lessons.

For each service, the teaching format will be\:

1. Simple definition.
2. Why businesses use it.
3. How it works.
4. Real-world example.
5. Architecture diagram.
6. AWS Console demonstration.
7. Certification scenarios.
8. Common mistakes and interview questions.

## Service priority

**Core exam focus** (High priority)

- EC2, Auto Scaling, ELB, Lambda.
- S3, EBS, EFS.
- VPC, subnets, routing, security groups.
- IAM, KMS.
- RDS, Aurora, DynamoDB.
- Route 53, CloudFront.
- SQS, SNS.
- CloudWatch and CloudTrail.
- Multi-AZ, backups, disaster recovery.
  
  ---
  
  **Supporting and supplementary knowledge** (Study after fundamentals)
- EKS and Kubernetes details.
- Advanced FSx configurations.
- Transit Gateway implementation.
- Direct Connect implementation.
- Step Functions advanced workflows.
- Systems Manager advanced automation.
- AWS Organizations and SCP implementation.

All the services in your requested syllabus will be introduced. However, we will prioritize the official exam guide's service references and architecture scenarios over memorizing every configuration option. The current guide is periodically updated, so we will use its latest published version during preparation.  [Associate](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03.html?utm_source=chatgpt.com) [Associate](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-03-revisions.html?utm_source=chatgpt.com) [Associate](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-technologies-concepts.html?utm_source=chatgpt.com)

---

# 5. Hands-on AWS project roadmap

Practical projects are essential because certification knowledge alone does not make you job-ready.

We will complete at least eight projects.

## Project 1 – Launch an EC2 instance
**Difficulty\:** Beginner

**Architecture\:**

```mermaid

flowchart LR
    User["Your Computer"] --> SSH["SSH Connection"]
    SSH --> EC2["Amazon EC2"]
    EC2 --> Linux["Ubuntu Linux"]
```

**Services\:** EC2, VPC, Security Groups, EBS, IAM.

**Implementation\:**

1. Open AWS Console.
2. Navigate to EC2.
3. Select Launch Instance.
4. Choose an Ubuntu AMI.
5. Choose an eligible small instance type.
6. Configure the network.
7. Create a restricted SSH security group.
8. Launch the instance.
9. Connect using SSH.
10. Install and update basic packages.

Example Linux commands\:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install curl nginx -y
sudo systemctl status nginx
```

**Expected output\:** A working Ubuntu EC2 server.

**Security\:** Restrict SSH to your own public IP. Never expose SSH to `0.0.0.0/0`\.

**Cost\:** EC2 compute, storage and public IPv4 usage may incur charges.

**Verification\:** Instance running, SSH working, Nginx installed, instance terminated after the lab.

## Project 2 – Host a static website on S3
**Architecture\:**

```mermaid

flowchart LR
    User["Website Visitor"] --> S3["Amazon S3"]
    S3 --> HTML["HTML CSS JavaScript"]
```

**Implementation\:**

1. Create an S3 bucket.
2. Upload HTML, CSS and JavaScript.
3. Enable static website hosting.
4. Understand bucket policies and public access settings.
5. Test website access.
6. Explore the safer CloudFront and private S3 origin architecture.

**Expected output\:** A working static website.

**Security\:** For production, prefer CloudFront with Origin Access Control rather than making your S3 bucket publicly accessible.

**Cost\:** Storage and data transfer; CloudFront may also incur charges.

## Project 3 – Deploy Node.js with Nginx on EC2
**Architecture\:**

```mermaid

flowchart LR
    User["Browser"] --> Nginx["Nginx"]
    Nginx --> Node["Node.js Application"]
    Node --> EC2["Ubuntu EC2"]
```

**Implementation\:**

1. Launch Ubuntu EC2.
2. Connect using SSH.
3. Install Node.js and NPM.
4. Deploy a Node.js application.
5. Install Nginx.
6. Configure Nginx as a reverse proxy.
7. Configure the application as a managed service.
8. Test HTTP access.
9. Review logs and security rules.

**Expected output\:** A working Node.js website served through Nginx.

**Security\:** Do not expose the Node.js application port publicly. Use HTTPS, secure SSH access, least-privilege IAM and patch management.

**Cost\:** EC2, EBS, public IPv4 and data transfer.

## Project 4 – Create a custom VPC
**Architecture\:**

```mermaid

flowchart TB
    Internet["Internet"] --> IGW["Internet Gateway"]
    IGW --> Pub["Public Subnet"]
    Pub --> NAT["NAT Gateway"]
    Pub --> ALB["Load Balancer"]
    ALB --> Private["Private Subnet"]
    Private --> App["Application EC2"]
    Private --> NAT
    App --> DB["Private Database Subnet"]
```

**Implementation\:**

1. Create a VPC with a suitable CIDR range.
2. Create public and private subnets across two AZs.
3. Attach an Internet Gateway.
4. Configure route tables.
5. Create security groups.
6. Understand NAT Gateway routing.
7. Test connectivity.

**Expected output\:** A segmented VPC with appropriate routing.

**Security\:** No direct public access to private application or database instances.

**Cost warning\:** NAT Gateways are billed for uptime and data processing. Delete them when the lab is complete.

## Project 5 – Application Load Balancer and Auto Scaling
**Architecture\:**

```mermaid

flowchart TB
    Users["Users"] --> ALB["Application Load Balancer"]
    ALB --> TG["Target Group"]
    TG --> EC2A["EC2 - AZ A"]
    TG --> EC2B["EC2 - AZ B"]
    ASG["Auto Scaling Group"] --> EC2A
    ASG --> EC2B
```

**Implementation\:**

1. Prepare a launch template.
2. Configure an Auto Scaling Group.
3. Select two Availability Zones.
4. Configure an Application Load Balancer.
5. Create a target group.
6. Configure health checks.
7. Test distribution of traffic.
8. Explore scaling policies.

**Expected output\:** Traffic distributed across multiple EC2 instances.

**Cost warning\:** ALB and EC2 instances generate charges while running.

## Project 6 – Deploy an application with RDS

**Architecture\:**

```mermaid

flowchart LR
    User["User"] --> EC2["Application EC2"]
    EC2 --> SG["Database Security Group"]
    SG --> RDS["Amazon RDS"]
```

**Implementation\:**

1. Create an RDS database.
2. Select a supported database engine.
3. Configure database credentials securely.
4. Place the database in private subnets.
5. Allow access only from the application security group.
6. Connect your Node.js application.
7. Test CRUD operations.
8. Review backups and Multi-AZ options.

**Expected output\:** An application successfully reading and writing database records.

**Cost warning\:** RDS instances and allocated storage can incur charges even when not actively queried.

## Project 7 – S3 lifecycle and automated backups

**Architecture\:**

```mermaid

flowchart TD
    App["Application"] --> S3["S3 Bucket"]
    S3 --> Version["S3 Versioning"]
    S3 --> Life["Lifecycle Rules"]
    Life --> Glacier["Glacier Storage"]
    Backup["AWS Backup"] --> Restore["Recovery"]
```

**Implementation\:**

1. Create an S3 bucket.
2. Enable versioning.
3. Upload multiple versions of files.
4. Configure lifecycle rules.
5. Explore archival storage.
6. Configure a backup plan for an eligible resource.
7. Perform a restore test where supported.

**Expected output\:** Versioned storage and automated data lifecycle management.

**Cost warning\:** Retrieval, early deletion, backup storage and requests can generate costs.

## Project 8 – Highly available three-tier AWS architecture

(Capstone project)

**Architecture\:**

```mermaid

flowchart TB
    User["Internet Users"] --> R53["Route 53"]
    R53 --> CF["CloudFront"]
    CF --> ALB["Application Load Balancer"]
    ALB --> A1["EC2 - AZ A"]
    ALB --> A2["EC2 - AZ B"]
    A1 --> RDS["RDS Multi-AZ"]
    A2 --> RDS
    A1 --> S3["S3"]
    A2 --> S3
    CW["CloudWatch"] -.-> A1
    CW -.-> A2
```

**Implementation\:**

1. Design the VPC.
2. Create public and private subnets in two AZs.
3. Configure the Application Load Balancer.
4. Create an Auto Scaling Group.
5. Deploy your Node.js application.
6. Configure RDS in private subnets.
7. Use S3 for static assets.
8. Configure IAM roles.
9. Configure CloudWatch monitoring.
10. Configure backups.
11. Test failover and availability assumptions.
12. Document the complete architecture.

**Expected output\:** A production-style reference architecture demonstrating security, scalability and resilience.

**Security best practices\:**

- Database must not be publicly accessible.
- Use IAM roles instead of hard-coded AWS credentials.
- Store secrets in Secrets Manager.
- Use HTTPS.
- Use least-privilege permissions.
- Enable logging and monitoring.
- Keep application servers patched.

**Cost warning\:** This project can be expensive because it combines multiple continuously billed services. Build a simplified version first and delete resources after testing.

## Project completion standard

For every project, maintain\:

- Architecture diagram.
- README.md.
- AWS services used.
- Implementation steps.
- Screenshots of successful verification.
- Security decisions.
- Estimated monthly cost.
- Cleanup procedure.
- Lessons learned.

This documentation will form your GitHub portfolio.

---

# 6. Architecture diagram learning plan

You must learn to read architecture diagrams and explain why a service is placed in a particular location.

These are the eight architecture patterns you will master.

**1\. Three-tier architecture**

Presentation layer, application layer and database layer. Learn subnet separation and security boundaries.

---

**2\. Highly available web application**

ALB, Auto Scaling and multi-AZ deployment.

---

**3\. Auto Scaling architecture**

Dynamic capacity based on application demand.

---

**4\. Disaster recovery**

Backup and restore, pilot light, warm standby and multi-site strategies.

---

**5\. Secure VPC architecture**

Routing, subnet isolation, security groups and private database access.

---

**6\. Hybrid cloud architecture**

Connect on-premises data centres to AWS.

---

**7\. Serverless architecture**

Event-driven compute using Lambda and managed services.

---

**8\. Decoupled application architecture**

Independent services communicating through queues and events.

---

# 7. Certification examination preparation

## Current SAA-C03 examination structure

The following details are based on the AWS certification page and current official exam guide available in December 2026.

# SAA-C03 examination

# 65

Total questions

# 130

Minutes

# 720

Passing scaled score

# \$150

Published USD exam price

---

The exam contains 50 scored and 15 unscored questions. Unscored questions are not identified. AWS uses a scaled score between 100 and 1,000.  [Associate](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03.html?utm_source=chatgpt.com) [Associate](https://aws.amazon.com/certification/certified-solutions-architect-associate//?utm_source=chatgpt.com)

### Official exam domain weightings

**Domain 1 – Design Secure Architectures**

**30%**

**Domain 2 – Design Resilient Architectures**

**26%**

**Domain 3 – Design High-Performing Architectures**

**24%**

**Domain 4 – Design Cost-Optimized Architectures**

**20%**

Official percentages of scored exam content.  [Associate](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03.html?utm_source=chatgpt.com)

### Question types

**Multiple choice\:** One correct answer and three incorrect options.

**Multiple response\:** Two or more correct options from five or more choices.

There is no penalty for guessing, so answer every question.

### Registration process

1. Create or sign in to your AWS Certification account.
2. Locate AWS Certified Solutions Architect – Associate.
3. Choose Schedule Exam.
4. Select the available delivery provider and testing method.
5. Choose a date and location or online proctoring.
6. Complete payment and confirm your appointment.
7. Review the latest candidate policies and identification requirements.

Official registration: [AWS SAA certification page](https://aws.amazon.com/certification/certified-solutions-architect-associate/)\.

### Scenario-based question-solving method

When you see a long scenario, follow these steps\:

1. Identify the business problem.
2. Identify the technical requirement.
3. Identify constraints such as cost, latency or security.
4. Eliminate options that violate the constraints.
5. Compare the remaining services.
6. Choose the solution that best meets the stated requirement.

Example\:

A company needs to serve static files to customers worldwide with low latency.

- EC2 alone? Not the best fit.
- RDS? Not appropriate.
- CloudFront? Designed for content delivery.
- S3 with CloudFront? A common suitable architecture.

Remember: the exam often tests the best solution, not merely a technically possible solution.

## How to choose the correct architecture

| Requirement in question | Services/patterns to consider |
|--------|--------|
| Lowest operational overhead | Managed services, Lambda, Fargate |
| High availability | Multi-AZ, ALB, Auto Scaling |
| Object storage | S3 |
| Shared Linux file storage | EFS |
| Block storage | EBS |
| NoSQL at scale | DynamoDB |
| Relational managed database | RDS or Aurora |
| Global content delivery | CloudFront |
| Private AWS service connectivity | VPC Endpoints |
| Decouple application components | SQS |
| Publish notifications to subscribers | SNS |
| Event-based routing | EventBridge |
| Centralized audit trail | CloudTrail |
| Application metrics and alarms | CloudWatch |
| Encryption key management | KMS |

---

# 8. Weekly practice examination schedule

You will not simply watch courses. You will regularly test whether you can apply the concepts.

| Week | Assessment | Target |
|--------|--------|--------|
| 1 | Cloud fundamentals | 70% |
| 2 | Networking and IAM | 70% |
| 3 | EC2 and compute | 75% |
| 4 | Storage and compute | 75% |
| 5 | VPC fundamentals | 75% |
| 6 | Advanced networking | 75% |
| 7 | Database services | 75% |
| 8 | Application integration | 80% |
| 9 | Security | 80% |
| 10 | Monitoring and management | 80% |
| 11 | Architecture scenarios | 80% |
| 12 | Full-length mocks | 80–85% consistently |

These are preparation targets, not AWS-published passing thresholds.

## How we will conduct quizzes

Every weekly quiz will contain\:

- Multiple-choice questions.
- Multiple-response questions.
- Real-world architecture scenarios.
- Service comparisons.
- Troubleshooting situations.

I will explain\:

- Why the correct answer is correct.
- Why the alternatives are incorrect.
- Which exam domain is being tested.
- The important concept to remember.

## Five full-length mock exams

**Interactive exam rule\:** When I give you a mock examination, I will not reveal the answers immediately. You will submit your answers first. I will then evaluate your responses and explain every question.

---

# 9. Final seven-day revision plan

Use the last seven days before the actual examination for revision, not for learning completely new services.

| Day | Revision |
|--------|--------|
| \-7 | IAM, KMS, security groups, NACLs, WAF and Shield |
| \-6 | EC2, Auto Scaling, ELB, Lambda and containers |
| \-5 | S3, EBS, EFS, storage classes and backups |
| \-4 | VPC, NAT, endpoints, Route 53 and CloudFront |
| \-3 | RDS, Aurora, DynamoDB, SQS, SNS and EventBridge |
| \-2 | Disaster recovery, Well-Architected and cost optimization; full mock |
| \-1 | Review mistakes, flashcards and service comparisons; rest properly |

## Frequently confused AWS services

These comparisons deserve special attention\:

| Compare | Main difference |
|--------|--------|
| Security Group vs NACL | Stateful vs stateless |
| EBS vs EFS vs S3 | Block vs file vs object |
| Multi-AZ vs Read Replica | Availability vs read scaling |
| SQS vs SNS | Queue vs publish/subscribe |
| SNS vs EventBridge | Notification fan-out vs event routing |
| Internet Gateway vs NAT Gateway | Inbound/outbound internet routing vs private outbound access |
| VPC Peering vs Transit Gateway | Direct VPC connection vs central hub |
| CloudWatch vs CloudTrail | Monitoring vs API auditing |
| RDS vs DynamoDB | Relational vs NoSQL |
| ALB vs NLB | Layer 7 vs Layer 4 load balancing |
| Lambda vs EC2 | Managed serverless compute vs virtual servers |
| AWS Backup vs S3 Versioning | Backup orchestration vs object version history |

## Important terminology

| Term | Meaning |
|--------|--------|
| HA | High Availability |
| DR | Disaster Recovery |
| RTO | Maximum targeted recovery time |
| RPO | Maximum targeted data loss measured in time |
| SLA | Service Level Agreement |
| AZ | Availability Zone |
| CIDR | IP address range notation |
| IAM | Identity and Access Management |
| TLS | Transport Layer Security |
| IOPS | Input/output operations per second |
| Throughput | Amount of data transferred per unit time |
| Latency | Time taken for a response |
| Elasticity | Automatic adjustment of resources to demand |
| Fault tolerance | Ability to continue despite failures |

---

# 10. Certification readiness checklist

You should not book the examination simply because you have completed 84 days.

Use the following readiness standards.

**Certification readiness tracker** (/)

This is your local checklist for this conversation. It is a preparation aid, not an official AWS eligibility rule.

A good readiness target is consistently 80–85% on fresh mock exams, strong understanding across all four domains and the ability to explain your decisions. Do not rely on a single high score.

---

# 11. Fresher job preparation roadmap

Passing SAA-C03 is a good milestone, but your career preparation should continue alongside certification study.

## Skills required for an entry-level AWS Cloud Engineer

| Skill | Expected beginner competency |
|--------|--------|
| AWS | Deploy and troubleshoot basic infrastructure |
| Linux | Manage services, permissions, logs and packages |
| Networking | Understand IP, DNS, routing and ports |
| Git | Maintain and manage repositories |
| Node.js | Deploy a simple application |
| Nginx | Configure a reverse proxy |
| AWS CLI | Create and inspect AWS resources |
| Terraform | Provision basic infrastructure |
| Docker | Build and run containers |
| Security | Apply IAM least privilege and network restrictions |
| Monitoring | Interpret logs, metrics and alarms |

## AWS CLI learning examples

```bash
# Check the AWS CLI installation
aws --version

# Configure credentials locally
aws configure

# Check the current AWS identity
aws sts get-caller-identity

# List S3 buckets
aws s3 ls

# Describe EC2 instances
aws ec2 describe-instances

# List available AWS regions
aws ec2 describe-regions
```

For professional environments, prefer IAM Identity Center or role-based temporary credentials rather than storing long-lived access keys.

## Linux commands to master

```bash
pwd
ls -la
cd
mkdir
touch
cat
less
grep
find
chmod
chown
ps
top
df -h
free -m
systemctl
journalctl
curl
ssh
```

## Terraform basics

Learn these concepts after becoming comfortable with AWS Console operations\:

- Providers.
- Resources.
- Variables.
- Outputs.
- State.
- Data sources.
- Modules.
- Plan and apply.
- Destroy and cleanup.

Example\:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}
```

This is only a provider configuration; we will add infrastructure resources during the Terraform lessons.

## Fresher interview preparation

Some questions you should eventually be able to answer confidently\:

**AWS fundamentals**

1. What is AWS?
2. What is the difference between Region and Availability Zone?
3. What is the Shared Responsibility Model?
4. What is EC2?
5. What is an AMI?
6. What is an Auto Scaling Group?

**Networking**
7\. What is a VPC?
8\. What is a public subnet?
9\. What is the difference between NAT Gateway and Internet Gateway?
10\. What is the difference between Security Groups and NACLs?

**Storage and databases**
11\. What is the difference between S3 and EBS?
12\. What is S3 Versioning?
13\. What is RDS Multi-AZ?
14\. What is DynamoDB?

**Security**
15\. What is IAM?
16\. What is an IAM Role?
17\. What is least privilege?
18\. Why should AWS credentials not be hard-coded?

**Architecture**
19\. How would you design a highly available web application?
20\. How would you secure an application database?

We will practise answering these with real-world examples rather than memorized definitions.

## Suggested GitHub portfolio

Create one repository for each major project.

| Repository | What it demonstrates |
|--------|--------|
| `aws-ec2-linux-deployment` | EC2 and Linux |
| `aws-s3-static-website` | S3 hosting |
| `nodejs-ec2-nginx-deployment` | Application deployment |
| `aws-custom-vpc` | Networking |
| `aws-alb-auto-scaling` | High availability |
| `nodejs-rds-integration` | Database connectivity |
| `aws-backup-lifecycle` | Storage management |
| `aws-three-tier-architecture` | Complete architecture |

Your README should explain the problem, architecture, implementation, security, cost and verification.

## How to explain a project in an interview

Use this structure\:

1. **Problem\:** What were you trying to solve?
2. **Architecture\:** Which AWS services did you use?
3. **Implementation\:** How did you deploy the application?
4. **Security\:** How did you protect the resources?
5. **Availability\:** How did you handle failures?
6. **Cost\:** How did you avoid unnecessary spending?
7. **Troubleshooting\:** What issues did you encounter?
8. **Improvement\:** What would you change for production?

---

# 12. Recommended learning resources

Prioritize official AWS materials before purchasing external courses.

**AWS Skill Builder**

(Free and paid content)

Official AWS digital courses, certification preparation, labs and assessments.

[Explore AWS Skill Builder](https://skillbuilder.aws/)

---

**AWS Documentation**

(Free)

Official service documentation, user guides and implementation references.

[AWS Documentation](https://docs.aws.amazon.com/)

---

**AWS Workshops**

(Free resources)

Guided, practical exercises for AWS services.

[Explore AWS Workshops](https://workshops.aws/)

---

**AWS Well-Architected Framework**

(Free)

Learn how to evaluate secure, reliable and cost-efficient architecture.

[Read the framework](https://aws.amazon.com/architecture/well-architected/)

---

**Official SAA-C03 Exam Guide**

(Free)

The authoritative examination scope and service references.

[Read the exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03.html)

---

**AWS Architecture Center**

(Free)

Reference architectures, design patterns and architecture guidance.

[Explore AWS Architecture Center](https://aws.amazon.com/architecture/)

### Additional learning channels

| Resource | Best use | Cost |
|--------|--------|--------|
| AWS YouTube | Official service demonstrations | Free |
| freeCodeCamp | Beginner cloud and Linux tutorials | Free |
| TechWorld with Nana | DevOps and container fundamentals | Free content |
| Adrian Cantrill | Detailed AWS architecture training | Paid |
| Tutorials Dojo | Practice exams and explanations | Paid options |

For AWS's own current preparation path, use its SAA-C03 Exam Prep Plan. It includes exam-style questions, domain review and hands-on learning, with some activities requiring a subscription.  [AWS Skill Builder](https://skillbuilder.aws/category/exam-prep/solutions-architect-associate-SAA-C03?refid=ccd9a523-3c68-426c-99b0-7ecc7fd711c8&utm_source=chatgpt.com) [AWS Skill Builder](https://skillbuilder.aws/learning-plan/UYRXS2DF85/exam-prep-plan-aws-certified-solutions-architect--associate-saac03--english/U991QUF9C3?_sa=search&_si=dfddef38-ceba-4e23-b61b-bb5ea2f94f7a&_sq=0b3a26a9-2401-4250-af71-52d0de1e9541&utm_source=chatgpt.com)

---

# 13. Weekly progress tracker

Use this tracker to measure whether your knowledge and practical skills are improving.

**12-week learning tracker** (/12 completed)

[Copy progress report]

Tracker values are maintained in this interactive view. Keep a separate copy of your progress for long-term records.

---

# 14. What success looks like after 12 weeks

By the end of this roadmap, you should aim to be able to\:

## Your expected outcomes

- Understand cloud computing and AWS infrastructure.
- Launch and manage EC2 instances.
- Configure VPCs, subnets and network security.
- Build applications using S3, RDS and other AWS services.
- Design highly available and scalable AWS architectures.
- Understand IAM, encryption and monitoring.
- Use Linux and AWS CLI for basic operations.
- Explain your practical projects during interviews.
- Attempt the SAA-C03 exam with strong preparation.

One important distinction\:

**Certification-ready** means you can answer architecture and AWS service questions.

**Job-ready** means you can also deploy, configure, troubleshoot, secure, monitor and document real applications.

Our roadmap aims to develop both abilities, although 12 weeks is a foundation rather than a guarantee of employment.

# 15. Let's begin – Day 1 lesson

# Day 1: Introduction to Cloud Computing

(Start here)

Week 1 · Day 1 · Estimated duration: 2–2.5 hours

**Today's learning objectives**

By the end of today's lesson, you should be able to\:

1. Explain cloud computing in simple English.
2. Understand traditional IT infrastructure.
3. Understand why companies use cloud computing.
4. Explain the difference between on-premises and cloud infrastructure.
5. Understand the basic purpose of AWS.

## Lesson 1: What is cloud computing?

Imagine you want to start an online shopping website.

You need\:

- A computer to run the website.
- Storage to save product images.
- A database to store customer information.
- Networking to allow customers to access your website.
- Security to protect customer information.

Traditionally, you would purchase physical servers, install software and maintain the infrastructure yourself.

This approach requires money, hardware, electricity, networking and maintenance.

Cloud computing provides another approach.

**Cloud computing means accessing computing resources such as servers, storage, databases and networking over the internet, typically on a pay-as-you-go basis.**

For example, instead of purchasing a physical server, you can rent a virtual server from Amazon EC2.

## Lesson 2: Traditional infrastructure versus cloud infrastructure

| Traditional IT | Cloud computing |
|--------|--------|
| Purchase physical servers | Rent virtual servers |
| Purchase storage devices | Use cloud storage |
| Maintain physical hardware | AWS manages underlying infrastructure |
| Large upfront investment | Pay for consumed resources |
| Capacity planning required | Elastic capacity options |
| Hardware maintenance | Shared operational responsibilities |

### Real-world example

Suppose an e-commerce company experiences\:

- 1,000 website visitors per day normally.
- 100,000 visitors during a festival sale.

With traditional infrastructure, the company might need to purchase additional servers in advance.

With AWS, it can use Auto Scaling to increase and decrease its server capacity according to demand.

This is one of the major benefits of cloud computing.

## Lesson 3: How does AWS fit into cloud computing?

Amazon Web Services (AWS) is a cloud computing platform that provides services to build and operate applications.

Some examples\:

| Requirement | AWS service |
|--------|--------|
| Virtual server | EC2 |
| File and object storage | S3 |
| Relational database | RDS |
| Virtual network | VPC |
| User permissions | IAM |
| Content delivery | CloudFront |
| Application monitoring | CloudWatch |

Think of AWS as a large collection of infrastructure and managed services that you can use to build applications.

## Lesson 4: Understand this real-world architecture

Imagine you build an online shopping website.

```mermaid

flowchart TD
    C["Customer Browser"] --> I["Internet"]
    I --> EC2["AWS EC2 - Website"]
    EC2 --> S3["Amazon S3 - Product Images"]
    EC2 --> RDS["Amazon RDS - Customer Database"]
    IAM["AWS IAM - Access Control"] -.-> EC2
    CW["CloudWatch - Monitoring"] -.-> EC2
```

Understand the communication\:

1. Customer opens the website.
2. The request reaches the EC2 application.
3. EC2 processes the request.
4. Product images are retrieved from S3.
5. Customer information is retrieved from RDS.
6. CloudWatch monitors the application.
7. IAM controls access to AWS resources.

You will learn each of these services individually in upcoming lessons.

## Day 1 practical exercise

You do not need to create paid AWS resources today.

Complete these activities\:

- [ ] Understand the difference between physical and virtual servers.
- [ ] Identify five examples of cloud computing you use in daily life.
- [ ] Visit the [AWS official website](https://aws.amazon.com/)\.
- [ ] Explore the AWS Products section.
- [ ] Identify EC2, S3, RDS, VPC and IAM.
- [ ] Draw the simple e-commerce architecture shown above.
- [ ] Write a five-line explanation of cloud computing in your own words.

---

## Your first assignment

Before we move to Day 2, answer this question in your own words\:

**Imagine you are starting an online shopping company. Why would you choose AWS cloud computing instead of purchasing and maintaining your own physical servers?**

I will review your answer, correct any misunderstandings and evaluate your Day 1 knowledge.

**We will move to Day 2 – IaaS, PaaS and SaaS – only after you confirm that you are ready.**

![Amazon Web Services AWS Guide](https://images.openai.com/static-rsc-4/PGvcgX4zHWZcduDnUv6ZSsKplg2ZZvt3SL737P8TrfZ67q3t8h6Qi0QbUphIzs8HL8rAEozDA6BIp4hlTmNG7oaSk7N6XolyzvZHSkcJIkAi5hLyBWL9iJSMWmcIcjHKxmkhEdPtC8BQyZF-cHuU3kW2zT3xD1c_JLmonnNAMhgy1PChA4MnEYBXmTsNoIwj?purpose=fullsize)

![Cloud Icons | AWS Management Console](https://images.openai.com/static-rsc-4/TsZDfEvNCp5Gj7VY5Oub4LFKfJ2L4BQCj5XABm5_tokAaRjFeRViKnYN1Qkl76pJE0nuysrhxxkjErss6jW1sdeWurnKEaqd8-tjcZXhP2Tvu9GlOydeo4U7vq4zBBDutF5ehwLPnioPjXIB3Q66PmpMMrj6p7sNb7RRRLpSmmsUrXZ2OaiHJTfMt62xcTt5?purpose=fullsize)

![Cos'è Ubuntu e a cosa serve](https://images.openai.com/static-rsc-4/JrEkRr3hpWDXOZi-eMRwkBJ78GicDO6nqlBE7gqc0faevrvY5lNWfRycQxuh_t6LkB_Fwj6h9s3xdz4N492weCvFBYVLbVgsIadHETRyHEofI2XLLofrZv5H7oPX8E5S0g5P3GL3Sg7sotFk19yYBBRm14KK4apgL4_4rb7beujCmtMRYMq6xLK7wyHKyODY?purpose=fullsize)

![Nate Herk | AI Automation - Data Science YouTube Channel | Developer Educators](https://images.openai.com/static-rsc-4/IfjYFGntzpb0DLnagP1j8t3IMDWLIZxKEBQCtgDiEuUo-4AmK3nfi6HJY-797n621HrmlniYlvWN_ei6lNmbC342XXKezbG_lNzez1dTfCfn95eDzO9qPIRXEdUCZlKIAZf3jhSKlwbDmFMkFTeU3qO1h6HHb21MVfQPIei4-BpWdWHBHMPEIU9vR5K3am92?purpose=fullsize)

![Icon Github at Vectorified.com | Collection of Icon Github free for personal use](https://images.openai.com/static-rsc-4/DcZU2hxKj5onFS4i6AhZLREb9nqMr_-BobZ9zdrhh460QNiyfEL46d6fbBJRN8ly8lgSOtfLwJQSCGlnQkIXtp4p70mbDoo-eT7ADxdD4PWQ7lpan3LXEjdrGOlA3i3yIOMmGkUYd917-JSTX9Tu2xvFW9qzfSHsgqWeTyrlbDeflBUw1KHCVCw5rsdxJ6yi?purpose=fullsize)

![Automate your Public Cloud deployments](https://images.openai.com/static-rsc-4/x5l5uJGakQe399lH4LKpeuNFJfnBFG281Z-ZWzmgFBW6QtlbDV9ZkRlBeHDYuE8GIJqkpq5QXk_lxrJQmblaS6Ne_Dy8wfKyFM7qFd2Kecgy_Du0RC-xP36-Y3LG_wF8-hShe5X3THHaEVmi10mxmgjPVLrC2NTRjXQEZf85qeUQntL6ZDkysx_e8xvUAtux?purpose=fullsize)

![Tutorial 2: Lanzamiento de una instancia de EC2 de prueba y conexión a ella - Amazon Elastic Compute Cloud](https://images.openai.com/static-rsc-4/_r6G729TNBSoOGZ7TAxCCQZeWjCRviWSf86ZAeJhtjg4e5nPn7fuye0W9yYQfBH0Sd7BTAndXK4rZlzhTAPUXNW0fhBYg46eQ7guHJintJS9ARgiAZU35Jv5e42MpC-v5t0jEiU59DBNLztjsVCh_wVWF2IEglv7qhEobDPlDVxcKNTkin8Oi-qaIa_LXSJR?purpose=fullsize)

![Day 9 — AWS S3 - DEV Community](https://images.openai.com/static-rsc-4/yaREwqEJsdq90qNIQdFhKrFQTAExjbcMF1W6p1nu6ERVaS8BjrLDw5xH3V1Irkvbikau3Mwve-_jAFOB9X5uY6pLlhVwwq9FXhZmnobnNutx0enziHa-HODsHStksrDhX9JiVCLdMq92xk83AvgFzgE4eRZiR2Fzdob_n0YqVLVtyCfeVTpG2JlErQdrYj-X?purpose=fullsize)

![Deploying a Node.js Application on AWS EC2 with Nginx Reverse Proxy | by Ghondage Patik | Jan, 2026 | Medium](https://images.openai.com/static-rsc-4/Kx4vUGq1mnuwoICNzpOiRb1wMcZw5MC2DhZO6vp5C4fpzuHBzTEIbcXuEVR2njy0qvNWjtO2qUn46IESQ-yCgbgjsOyyfoIZ-n6q6RjuFwrYEEblkDx4PNOHnHMZElPrYBpXBDmQyfHqhv6EXAOfLmFJd2br1kV8s5_cLdXAh3_7d9EaL5pgpl0Eu2o5j6aa?purpose=fullsize)

![AWS Networking Essentials](https://images.openai.com/static-rsc-4/tfBSNchHqaDKRU5vsgn4jFH9gOmXupzY35XefDq95SwgBnH0iLos2eUtDteHV2lxQHdvcd-3ue0z1g-ICuaOmYuXJM6gZ5DQ1lSWLht3Gl-oQy_Tur5cHAl1BtgqZUHe6ptgUOPPKg9S-WsE3Pi3lAceGn236ULmqL0Y9fi8bf-JQQBmyjMTKcUgBTW4aP9h?purpose=fullsize)

![How-to Use Static Stability to Design a Resilient Architecture | Element7](https://images.openai.com/static-rsc-4/GyyiqQByNFmthbO3Brc64C4jTzj00dqcn4LAiZomkF1pQlDp_V8J_O-u5yiPx1gPGC7fskwXjFFuvLvYrj6z47Ov0KUV1y-WEL5inDunnZhyZryerN6rws-PkYyzD6CMTNMzrvAe3OaMZkncwOw-NLw7SzAfXrwag16twLk7G-wf1sVqGwfvR15urYOpAoaR?purpose=fullsize)

![Deploying 3-Tier Web Architecture for GoGreen Insurance Company with AWS CDK | by Lock.S | Medium](https://images.openai.com/static-rsc-4/IlYjcGVFUlgngM0dVihUXVr5fn0xip-JESFMOR1R-Z0DwYYLPMggekDV6l9j5cUzaAvDtzFSK7PmlaMnkF_S8bdRtpkJmEzyiOJl7pGoP7ldIkqvkM70FYmf0ATYcdVGnCTjPxxwt3z-8KHeoW4T6o_a6W8z5AvAgrQP6kjmvnK1XAe26ETPNkJ76P-X5Qfr?purpose=fullsize)

![How to Create a Highly Available 3-Tier Architecture | by Chanel | Nerd For Tech | Medium](https://images.openai.com/static-rsc-4/5wszxOQHfDdomJAR4WAFvmwFu1biPia0TT05lktU1eVz50ChWev6m4M230Va5dVD5NFZxl6n3WkVanYfXmthTNyPLOgsMclfXw81ibVhSFeqK9uNhkjgPvEeQT_MIuvmGTI4Xj8Qg1vG_ieG_1RFKdMEfQlKrT9lyGXUXlBap6_A90_yg-Fq7lM9fvEyWkwB?purpose=fullsize)

![Classic 3-Tier Architecture on AWS – Scalable, Resilient, and Production-Ready | Remus Kalathil](https://images.openai.com/static-rsc-4/BpzyZRsX7g0btVxz17bnHr38gjEndO_LBKFnXzh-lKbcdFa5waAYZbg9-l9axLWkOM7940pHF6jrOaPqORqRhhHtNBPu-d82eWkjjyQoAxaM_KV4ClQemDLPfOvNsA4niBD_eYax0__06cH6tv_gRu2dr94Z_s2E6sppd23X4FjPM7cRgpqeDMJ8NV7xjUFf?purpose=fullsize)

![How to Setup an Auto Scaling Group in Amazon Web Services | by Armond Holman | Medium](https://images.openai.com/static-rsc-4/5QhIHYlirsOQDRQmCX57qBDTxPDTqXVFjtWbkuXIGST9akw-911v5ZVzgQ-lmSUHdKIp46H8E9JKIKIbetXATZQD79LLUIYeFHZraOOl7BLIxgi-G3MYobhoTFOGE9EJclnvm7k_KrqvZRKa9Z6QdXkBAdnUaHpC0ecs-V9smdxgUMnu9mmjXE9pZWdvkExq?purpose=fullsize)

---