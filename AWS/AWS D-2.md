# Day 2 – Cloud Service Models: IaaS, PaaS and SaaS

(Week 1 · Day 2) (Beginner level)

# Understand IaaS, PaaS and SaaS

**Today's target\:** Understand the three major cloud service models, how they differ, and when businesses use each one.

**Study time**

# 2–2.5 hrs

**Quiz**

# 10 MCQs

## 1. First understand the problem

Imagine you want to build an online shopping application.

You need\:

- Servers to run your application.
- An operating system.
- A runtime environment such as Node.js.
- An application.
- A database.
- Networking and security.
- Monitoring and maintenance.

But who manages these things?

This is where IaaS, PaaS and SaaS come into the picture.

They represent different levels of responsibility between the cloud provider and the customer.

## 2. IaaS – Infrastructure as a Service

(IaaS)

**Definition\:** IaaS provides basic computing infrastructure such as virtual machines, storage and networking over the internet.

Think of it as renting a computer from AWS instead of purchasing a physical computer.

### Real-world example

Suppose you want to deploy your Node.js application.

Using IaaS\:

1. Create an EC2 virtual machine.
2. Install Ubuntu.
3. Install Node.js.
4. Install Nginx.
5. Deploy your application.
6. Configure security.
7. Monitor the server.

AWS provides the underlying infrastructure, but you manage much of the software stack.

### Architecture

```mermaid

flowchart TB
    U["Customer"] --> EC2["Amazon EC2"]
    EC2 --> OS["Ubuntu Operating System"]
    OS --> RT["Node.js Runtime"]
    RT --> APP["Node.js Application"]
    APP --> DB["Database"]
```

### Who manages what?

| Responsibility | AWS | Customer |
|--------|--------|--------|
| Physical data centre |  |  |
| Physical servers |  |  |
| Virtualization |  |  |
| Guest operating system |  |  |
| Application runtime |  |  |
| Application code |  |  |
| Application data |  |  |

*This is a simplified EC2 responsibility example. Exact responsibilities depend on the service and configuration.*

### AWS IaaS examples

- Amazon EC2 – Virtual servers.
- Amazon EBS – Block storage.
- Amazon VPC – Virtual networking.

### When should you use IaaS?

- You need full operating system control.
- You want to configure server software.
- You need custom application environments.
- You want to migrate traditional applications to the cloud.

**Certification tip\:** If a question requires control over the operating system and server configuration, consider EC2.

---

## 3. PaaS – Platform as a Service

(PaaS)

**Definition\:** PaaS provides a managed platform where developers can build and deploy applications without managing the underlying infrastructure and operating system.

Imagine you want to deploy your Node.js application.

With a platform service, you provide your application code and configuration, while the provider manages more of the underlying environment.

### Real-world example

You have developed a Node.js application.

Instead of manually\:

- Installing an operating system.
- Installing Node.js.
- Configuring server software.
- Managing deployment infrastructure.

You use a managed application platform.

### AWS example: Elastic Beanstalk

AWS Elastic Beanstalk

Elastic Beanstalk allows you to deploy applications while AWS handles much of the infrastructure provisioning and application environment management.

### Architecture

```mermaid

flowchart TB
    Dev["Developer"] --> Code["Node.js Application"]
    Code --> EB["Elastic Beanstalk"]
    EB --> EC2["Managed EC2 Environment"]
    EB --> ALB["Load Balancer"]
    EB --> ASG["Auto Scaling"]
```

Elastic Beanstalk can provision and manage supporting AWS resources, but the underlying resources still exist.

### Who manages what?

| Responsibility | Provider | Customer |
|--------|--------|--------|
| Physical infrastructure |  |  |
| Virtualization |  |  |
| Operating system management | Mostly | Some configuration |
| Runtime environment | Mostly | Application compatibility |
| Application code |  |  |
| Application data |  |  |

### AWS examples and exam relevance

- AWS Elastic Beanstalk – Managed application platform.
- AWS App Runner – Managed application deployment service.
- AWS Lambda – Serverless compute; it shares some platform characteristics but is more accurately classified as serverless compute rather than a traditional PaaS offering.

### When should you use PaaS?

- You want to focus on application development.
- You do not want to manage operating systems.
- You want simplified application deployment.
- You need managed application environments.

**Certification tip\:** If a question asks for application deployment with minimal infrastructure management, consider Elastic Beanstalk or another suitable managed service.

---

## 4. SaaS – Software as a Service

(SaaS)

**Definition\:** SaaS provides ready-to-use software applications over the internet.

You simply use the application. You do not manage the underlying servers, operating system or runtime.

### Real-world examples

You probably already use SaaS applications\:

- Gmail – Email.
- Microsoft 365 – Office applications.
- Salesforce – CRM.
- Zoom – Video conferencing.

For example, when you use Gmail\:

1. Open your browser.
2. Sign in.
3. Send or receive emails.
4. Google manages the application infrastructure.

You do not install or manage Gmail's underlying servers.

### Architecture

```mermaid

flowchart TB
    User["User"] --> Browser["Web Browser"]
    Browser --> SaaS["Ready-to-use SaaS Application"]
    SaaS --> Provider["Provider-managed Infrastructure"]
```

### Who manages what?

| Responsibility | Provider | Customer |
|--------|--------|--------|
| Physical infrastructure |  |  |
| Servers and operating systems |  |  |
| Application software |  |  |
| Application maintenance |  |  |
| User access and configuration | Shared | Shared |
| Customer data and usage decisions | Shared | Shared |

The provider operates the application, but customers still have responsibilities such as managing access, protecting credentials and handling their data appropriately.

### When should you use SaaS?

- You want ready-made software.
- You do not want to build the application yourself.
- You want to access software through a browser or application.
- You need software with minimal infrastructure management.

**Certification tip\:** If a business wants to consume ready-to-use software without managing its underlying application infrastructure, SaaS is the answer.

---

# 5. IaaS vs PaaS vs SaaS – Complete comparison

This is one of the most important tables from today's lesson.

| Feature | IaaS | PaaS | SaaS |
|--------|--------|--------|--------|
| Full form | Infrastructure as a Service | Platform as a Service | Software as a Service |
| Provides | Infrastructure | Application platform | Ready-made software |
| Server management | Customer | Provider | Provider |
| OS management | Customer | Mostly provider | Provider |
| Application development | Customer | Customer | Provider |
| Usage | Build infrastructure | Build applications | Use applications |
| Control | High | Medium | Low |

## The easiest way to remember

# IaaS = Rent a computer

You install and configure most of the software.

---

# PaaS = Rent a development platform

You focus on developing and deploying your application.

---

# SaaS = Use ready-made software

You simply use the application.

## 6. Understand the responsibility model visually

Imagine a software stack with six layers.

The general principle\:

- IaaS: Customer manages more layers.
- PaaS: Provider manages more infrastructure and platform layers.
- SaaS: Provider manages the application stack.

This is an important concept because it connects directly to the AWS Shared Responsibility Model from Day 1's roadmap.

---

# 7. Practical AWS Console activity

Today's practical activity is to explore an actual AWS managed application platform.

**Activity: Explore AWS Elastic Beanstalk**

Steps\:

1. Open [AWS Elastic Beanstalk Console](https://console.aws.amazon.com/elasticbeanstalk/)\.
2. Sign in to your AWS account.
3. Explore the Elastic Beanstalk dashboard.
4. Look at the supported platforms.
5. Find the Node.js platform.
6. Explore the application and environment concepts.
7. Observe the deployment options.

You do not need to create an environment today.

(Cost warning) Creating an Elastic Beanstalk environment can provision EC2 instances, load balancers and other billable resources. Just explore the console for now.

---

# 8. SAA-C03 examination concepts

Remember these scenario patterns\:

| Scenario | Best concept |
|--------|--------|
| Need full OS control | IaaS |
| Deploy application without managing servers and OS | PaaS-style managed platform |
| Use ready-made software | SaaS |
| Want maximum infrastructure control | IaaS |
| Want to focus on application development | PaaS |
| Want to consume existing software | SaaS |

**Important\:** The SAA-C03 exam primarily tests architectural decisions, not simply memorizing the definitions of IaaS, PaaS and SaaS. Understand the responsibility and operational differences.

---

## Before moving to Day 3

Answer this interview-style question\:

**A company wants to deploy a Node.js application. It does not want to manage operating systems, install software or maintain servers. It only wants to upload its application and focus on development. Which cloud service model would you recommend, and which AWS service could help? Explain why.**

Once you submit your quiz and answer this question, I'll review your understanding and continue with\:

(Next lesson)

# Day 3 – Cloud Deployment Models

**Topics\:**

- Public Cloud.
- Private Cloud.
- Hybrid Cloud.
- Multi-cloud.
- Real-world business scenarios.
- AWS deployment architecture.
- SAA-C03 scenario questions.

**Remember\:** We are building your understanding step by step. Focus on understanding why a service is used, not just memorizing its name.

![Cloud Computing: Why Businesses Need It | Faye](https://images.openai.com/static-rsc-4/D5uBQysH758iVQbvpjFJGQW4DSVDuxEKsEKqxgwF-AmxS2slBmiE0nvd6UxA3-a9S5tgLJRRLoHPMLVbI_5IHaZuJffRTyoiCwWIDGcvzpnwEU7OWdNFhQVVrkIy4DwuMJjQVXbloqNvgmawjW92FUBvd34BqQWS6BqkjefoAx_4jV6KJHv_9FfOGYgzbSsw?purpose=fullsize)

![Ultimate Guide to Shared Responsibility Model: Benefits, Types & Features](https://images.openai.com/static-rsc-4/pSJxFMnLCF9Qq3iEard6O9U3FuttIYa_pGJcABRM0OHds9zHG8YrhK2b3C56sY90EQ1e8mnciPRFoP3VyjdpcYxI7XRDAT1uNXQnaPr_LhFENpC8GlcYvBf-8sSvpwg_-niSaXD1slhXNWIrYe_dJo9Wf98pfMeB08Gqsd6K_wU2faqWIS0IdVXRrR4Q5Kuc?purpose=fullsize)

---