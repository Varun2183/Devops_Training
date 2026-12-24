# Day 4 – AWS Global Infrastructure

(AWS SAA-C03 preparation) (Beginner level)

**Today's goal\:** Understand how AWS operates globally, how Regions and Availability Zones work, and how to design highly available applications.

These concepts are extremely important for the AWS Solutions Architect Associate exam.

**12-week learning roadmap** Day 4 of 84

## 1. What is AWS Global Infrastructure?

AWS operates data centers across different geographical locations around the world.

This infrastructure allows customers to\:

- Deploy applications closer to their users.
- Improve application availability.
- Reduce latency.
- Recover from infrastructure failures.
- Serve customers globally.

There are four important concepts to understand\:

1. Regions
2. Availability Zones
3. Data Centers
4. Edge Locations

## 2. AWS Regions
![AWS DevOps | Tools and Services](https://images.openai.com/static-rsc-4/wUOIeqLuNq4rEJnOdSxXMkJ1oUKVi2a64mXlmSOwWnAzakyz_Jkq-FWdrLdQ2aql5NB_mV_7hFk6C5aQ-ra5QhMs1-H_CsY773N9nUJh3DUyy2YF0aDAbI1x7YEA8ZBa-jOebkjlfKLVgAo93KQt4qKMs5Tx80kC2AjJHzZ3OHnvavriXYhPeSZI9gHXaepq?purpose=fullsize)
An AWS Region is a separate geographical area where AWS operates its cloud infrastructure.

Examples\:

- Asia Pacific (Mumbai) – `ap-south-1`
- Asia Pacific (Hyderabad) – `ap-south-2`
- Asia Pacific (Singapore) – `ap-southeast-1`
- Asia Pacific (Sydney) – `ap-southeast-2`
- US East (N. Virginia) – `us-east-1`
- Europe (Ireland) – `eu-west-1`

**Example\:**

Imagine you are building an e-commerce application for customers in India.

You might choose the Mumbai Region (`ap-south-1`\) to host your application.

Why?

- Lower latency for many Indian customers.
- Data residency considerations.
- Ability to serve customers in the region.

However, the best Region also depends on service availability, cost, compliance, and disaster recovery requirements.

**Example AWS Region**

# ap-south-1

Asia Pacific (Mumbai)

Region codes help identify where your AWS resources are deployed.

![AWS Global Infrastructure — A Fresh Learner’s Exploration (Part1) | by Rosie-Hong Nguyen | Medium](https://images.openai.com/static-rsc-4/2TksPueUva3PqgbBxz5-H6lWl1d98J4FhVNF8YdxxMzjAxX7SVlNQL0FKAi8P4024ziSq0MXZ8JnLQOPvlI5oJsimPXroCVVxeBKdmTYkbyNPdel5q3zx7P3EF8tNSUcDD21eZ_z74d3EBF4pAFle6oKKqcXIi8d1ZiTNlc1nv6N-oQhIutQo1-Z4aiLj9gs?purpose=fullsize)

## 3. Availability Zones (AZs)
An Availability Zone is one or more discrete data centers with independent infrastructure within an AWS Region.

A Region contains multiple Availability Zones.

For example, a Region may contain\:

- Availability Zone A
- Availability Zone B
- Availability Zone C

Each AZ has independent power, networking, and connectivity infrastructure.

They are connected through high-bandwidth, low-latency networking.

**Why are AZs important?**

Suppose your application runs only in one AZ.

If that AZ experiences an outage, your application may become unavailable.

Instead, deploy your application across multiple AZs.

For example\:


## Multi-AZ application architecture

**AWS Region – Mumbai**

**Availability Zone A**

(Healthy)

EC2 instance

**Availability Zone B**

(Healthy)

EC2 instance

**Application Load Balancer**

Distributes requests across healthy targets

Requests reach healthy application instances in either AZ.

If one AZ becomes unavailable, the load balancer can route traffic to healthy targets in another AZ, provided the application and dependencies are designed for it.

**Exam tip\:** Multi-AZ architecture is a common way to improve high availability.

## 4. Data Centers
A data center is a physical facility containing\:

- Servers
- Storage systems
- Networking equipment
- Power infrastructure
- Cooling systems
- Physical security systems

AWS Availability Zones consist of one or more data centers.

**Remember\:**

- Region = geographical area.
- Availability Zone = isolated infrastructure location within a Region.
- Data center = physical facility containing IT infrastructure.

## 5. Edge Locations
![Amazon S3 + Amazon CloudFront: A Match Made in the Cloud | Networking & Content Delivery](https://images.openai.com/static-rsc-4/_vMb79dPY7DukE3JaD7C3yLBsgG-cxi5g0B_sd3FOjS77RPnRSyVSgRSvvRzewPTLtFuXR_jXT0K62qG_XFr6xpyHo0MA6V19gzmNrkjT1dxvvyMw-0pnWCOSQ6UC6-KkIaXaO_YZJl-4joHJElnoaL17rFLOunz_qziQRpr0s12BMIC5BNSN6hhxH2LXf63?purpose=fullsize)
An Edge Location is a site in the AWS content delivery network where content can be cached closer to users.

AWS CloudFront uses its global edge network to deliver content with lower latency.

**Example\:**

Imagine your website is hosted in Mumbai.

A customer in London requests an image from your website.

Without caching, the request may need to retrieve the image from your origin in Mumbai.

With CloudFront\:

- The image can be cached at an appropriate edge location.
- The London customer can receive cached content from a nearby edge location.
- Repeated requests can avoid fetching the same content from the origin.

**Important AWS services\:**

- Amazon CloudFront – content delivery network.
- AWS Global Accelerator – improves application availability and performance using the AWS global network.

## 6. Understand the differences

| Concept | Meaning | Main purpose |
|--------|--------|--------|
| Region | Geographical area | Geographic deployment |
| Availability Zone | Isolated infrastructure within a Region | High availability |
| Data Center | Physical facility | Hosts infrastructure |
| Edge Location | Content delivery site | Low-latency content delivery |

Memorize this hierarchy\:

**AWS Region**

Example: Mumbai

**AZ A**

Data centers

**AZ B**

Data centers

CloudFront edge locations are distributed separately across the global network.

## 7. High Availability vs Fault Tolerance vs Disaster Recovery

These three concepts are frequently tested in SAA-C03.

### High Availability (HA)

High availability means designing systems to remain accessible with minimal downtime.

Example\:

- Deploy EC2 instances in two Availability Zones.
- Use an Application Load Balancer.
- Route traffic to healthy instances.

### Fault Tolerance

Fault tolerance means a system can continue operating even when a component fails, with little or no interruption.

Example\:

\- A critical system has redundant components and can continue processing despite a component failure.

### Disaster Recovery (DR)

Disaster recovery is the strategy for restoring applications and data after a major disruption.

Example\:

- Your primary application runs in Mumbai.
- Backups and recovery infrastructure are maintained in another Region.
- If the primary Region experiences a major disaster, you recover in the secondary Region.

**Important distinction\:**

| Concept | Main focus |
|--------|--------|
| High Availability | Minimize downtime |
| Fault Tolerance | Continue operating despite failures |
| Disaster Recovery | Recover after a major disruption |

## 8. AWS architecture scenarios

**Scenario 1\:** A company wants its application to continue running if one Availability Zone fails.

Recommended architecture\:

- EC2 in multiple AZs.
- Application Load Balancer.
- Auto Scaling Group.

**Scenario 2\:** A company wants to deliver images and videos quickly to global users.

Recommended service\:

\- Amazon CloudFront.

**Scenario 3\:** A company wants disaster recovery if an entire AWS Region becomes unavailable.

Recommended approach\:

- Backups replicated to another Region.
- Cross-Region recovery architecture.

**Scenario 4\:** A company wants to reduce latency for users in India.

Recommended approach\:

\- Evaluate an appropriate nearby AWS Region, such as Mumbai or Hyderabad, based on service availability and requirements.

## 9. Practical AWS Console activity

Today, explore these services without launching billable infrastructure.

1. Open AWS Management Console.
2. Look at the Region selector in the top navigation.
3. Switch between Mumbai and Singapore, then return to Mumbai.
4. Open EC2.
5. Explore the Availability Zone options under instance launch settings, without launching an instance.
6. Search for CloudFront and explore its purpose.
7. Search for AWS Global Accelerator.

**AWS documentation**

- [AWS Regions and Availability Zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html)
- [Amazon CloudFront](https://aws.amazon.com/cloudfront/)
- [AWS Global Accelerator](https://aws.amazon.com/global-accelerator/)


## 10. Interview question

Imagine you are working as an AWS Cloud Engineer.

A company hosts its Node.js application on a single EC2 instance in the Mumbai Region.

The company wants\:

- The application to remain available if one Availability Zone fails.
- Traffic to be distributed automatically.
- The application to scale when traffic increases.

**Explain which AWS services you would use and how you would design this architecture.**

---

**Coming up: Day 5 – AWS Identity and Access Management (IAM)**

You will learn\:

- IAM users, groups, and roles.
- Policies and permissions.
- Root user security.
- Least privilege principle.
- IAM practical exercises.
- Common IAM SAA-C03 exam questions.

---