# Day 3 – Cloud Deployment Models

(AWS SAA-C03 preparation) (Beginner level)

**Today's goal\:** Understand the different ways organizations deploy cloud infrastructure, when to use each model, and how AWS exam questions test this topic.

**12-week learning roadmap** Day 3 of 84

## 1. What is a cloud deployment model?

A cloud deployment model describes **where your infrastructure runs and who owns or manages it**\.

There are four important models\:

1. Public Cloud
2. Private Cloud
3. Hybrid Cloud
4. Multi-cloud

## 2. Public Cloud
In a public cloud, a cloud provider owns and manages the infrastructure, and multiple customers use the provider's infrastructure with logical isolation.

**Example\:** AWS, Microsoft Azure, and Google Cloud.

Imagine you launch an EC2 instance on AWS. AWS manages the physical server, data center, and underlying hardware. You manage your instance's operating system and applications.

**Advantages**

- No need to purchase physical servers.
- Pay-as-you-go pricing.
- Easy scalability.
- Global infrastructure.

**Real-world scenario\:** A startup wants to launch an e-commerce website without purchasing servers. It chooses AWS.

**AWS services\:** EC2, S3, RDS, Lambda.

## 3. Private Cloud
A private cloud is cloud infrastructure dedicated to a single organization.

It may run in the organization's own data center or be hosted by a third party.

**Advantages**

- Greater control over infrastructure.
- Custom security and governance.
- Can support specific regulatory requirements.

**Disadvantages**

- Higher setup and maintenance costs.
- Requires infrastructure management.
- Scaling may be more complex.

**Real-world scenario\:** A large financial organization wants dedicated infrastructure to meet strict internal requirements.

**Important\:** Private cloud does not automatically mean more secure. Security depends on how the environment is designed and operated.

## 4. Hybrid Cloud
Hybrid cloud combines private infrastructure with public cloud services.

For example\:

- A company stores sensitive business data in its on-premises data center.
- It runs its customer-facing application on AWS.
- Both environments communicate over a secure network connection.

**Advantages**

- Flexibility.
- Gradual migration to the cloud.
- Can retain existing infrastructure.
- Supports specific data and regulatory requirements.

**AWS services and technologies to know\:**

- AWS Direct Connect – dedicated network connection between your data center and AWS.
- AWS Site-to-Site VPN – encrypted connection between your network and AWS.
- AWS Storage Gateway – connects on-premises environments with AWS storage.

**Exam clue\:** If a question says an organization wants to keep some workloads on-premises while moving others to AWS, think **Hybrid Cloud**\.

## 5. Multi-cloud
Multi-cloud means using services from multiple cloud providers.

For example\:

- AWS for application hosting.
- Microsoft Azure for certain enterprise services.
- Google Cloud for analytics.

**Why organizations use it**

- Avoid dependence on a single cloud provider.
- Use specialized services from different providers.
- Meet business or geographic requirements.

**Important exam distinction\:**

| Model | Meaning |
|--------|--------|
| Public cloud | Uses a cloud provider's shared infrastructure |
| Private cloud | Dedicated cloud environment for one organization |
| Hybrid cloud | Combines private/on-premises infrastructure and public cloud |
| Multi-cloud | Uses multiple cloud providers |

## 6. Understand the difference with a real-world example

Imagine a banking company.

**Public cloud**

(AWS)

Customer-facing mobile application hosted on AWS.

---

**Private cloud**

(Dedicated infrastructure)

Internal systems hosted in a dedicated private environment.

---

**Hybrid cloud**

(Both environments)

Banking systems remain on-premises while customer applications run on AWS.

---

**Multi-cloud**

(Multiple providers)

AWS hosts applications while Azure provides other cloud services.

## 7. AWS Solutions Architect exam preparation

Remember these keywords\:

| Question keyword | Likely answer |
|--------|--------|
| No physical infrastructure to purchase | Public cloud |
| Dedicated infrastructure for one organization | Private cloud |
| Keep existing data center and use AWS | Hybrid cloud |
| Use AWS and Azure together | Multi-cloud |
| Connect on-premises to AWS privately | Direct Connect |
| Encrypted connection between on-premises and AWS | Site-to-Site VPN |

**Exam tip\:** Read the business requirement carefully. The question is often testing your ability to identify the right architecture, not just memorize definitions.

## 8. Practical activity – AWS Console exploration

Today, explore these AWS services without creating resources\:

1. Open the AWS Management Console.
2. Search for **Direct Connect**\.
3. Explore its purpose and connection options.
4. Search for **Site-to-Site VPN**\.
5. Explore how it connects an on-premises network to an AWS VPC.
6. Search for **Storage Gateway** and understand its hybrid-cloud use case.

Do not create resources today; some configurations can incur charges.

## 9. Interview question

Imagine you are an AWS Cloud Engineer.

A company currently has its own data center. It wants to migrate some applications to AWS but must keep its existing database infrastructure on-premises.

**Answer these questions\:**

1. Which cloud deployment model would you recommend?
2. Which AWS service would you use to establish a dedicated connection between the data center and AWS?
3. Why would this architecture be useful?


---

**Next lesson: Day 4 – AWS Global Infrastructure**

You will learn\:

- AWS Regions
- Availability Zones
- Edge Locations
- AWS data center architecture
- High availability and fault tolerance
- SAA-C03 exam scenarios

**Answer the interview question.** I'll review your answers, explain any mistakes, and wait for your confirmation before starting Day 4.

---