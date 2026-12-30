# Day 7 – AWS Networking: Advanced Concepts

(AWS SAA-C03 preparation) (Beginner level)

**Today's goal\:** Learn how multiple VPCs communicate, how AWS resources access services privately, and how to monitor network traffic.

Day 6 covered the fundamentals of VPCs, subnets, Internet Gateways, NAT Gateways, Route Tables, Security Groups, and Network ACLs.

Today, we'll build on those concepts and look at networking architectures used in production environments.

**12-week learning roadmap** Day 7 of 84

## 1. What is VPC Peering?
VPC Peering allows two VPCs to communicate with each other using private IP addresses.

Imagine you have two VPCs\:

- VPC A: Hosts your Node.js application.
- VPC B: Hosts your database.

You want the application in VPC A to communicate with the database in VPC B without using the public internet.

VPC Peering can establish this private connection.

### Example architecture

| VPC | CIDR | Purpose |
|--------|--------|--------|
| VPC A | `10.0.0.0/16` | Application |
| VPC B | `10.1.0.0/16` | Database |

After establishing VPC Peering\:

1. Create a peering connection request.
2. Accept the request from the other VPC.
3. Update the route tables on both sides.
4. Configure Security Groups and NACLs to allow required traffic.

### Important VPC Peering limitations

- VPC CIDR ranges must not overlap.
- Peering is not transitive.
- Each VPC must have appropriate routes.
- Security rules must permit communication.

**Very important exam concept: VPC Peering is non-transitive.**

For example\:

- VPC A is peered with VPC B.
- VPC B is peered with VPC C.
- VPC A cannot automatically communicate with VPC C through VPC B.

## 2. What is AWS Transit Gateway?
Transit Gateway acts as a central networking hub that connects multiple VPCs and on-premises networks.

Imagine a company has 20 VPCs.

Connecting every VPC individually using peering would create a complicated network.

Transit Gateway simplifies this architecture.

### Hub-and-spoke architecture

## Transit Gateway architecture

**AWS Transit Gateway**

Central networking hub

Conceptual hub-and-spoke view. Each network connects through a Transit Gateway attachment.

### VPC Peering vs Transit Gateway

| Feature | VPC Peering | Transit Gateway |
|--------|--------|--------|
| Architecture | Direct connection | Hub-and-spoke |
| Best for | A small number of VPCs | Many VPCs and networks |
| Transitive routing | No | Yes, when routing and attachments are configured |
| Scalability | More manual connections | Centralized connectivity |
| Cost | Data transfer charges | Attachment and data processing charges may apply |

**Exam clue\:** If a question describes connecting many VPCs through one central hub, think AWS Transit Gateway.

## 3. What are VPC Endpoints?
VPC Endpoints allow resources in a VPC to connect to supported AWS services without requiring an Internet Gateway or NAT Gateway for that service connection.

### Real-world example

Suppose your Node.js application runs on an EC2 instance in a private subnet.

It needs to access an S3 bucket.

Without an appropriate private endpoint, you might route the traffic through a NAT Gateway to reach S3's public service endpoint.

With an S3 Gateway Endpoint\:

- Your VPC can route S3 traffic privately through the AWS network.
- Your EC2 instance does not need a public IP.
- You may avoid NAT Gateway data processing charges for that S3 traffic.

### Types of VPC Endpoints

There are two important types.

**A. Gateway Endpoint**

Used for\:

- Amazon S3
- Amazon DynamoDB

Characteristics\:

- Configured through route tables.
- No hourly endpoint charge.
- No endpoint network interface is created.

**B. Interface Endpoint**

Uses AWS PrivateLink and creates elastic network interfaces (ENIs) in your subnets.

Used for many AWS services, such as\:

- AWS Systems Manager.
- AWS Secrets Manager.
- Amazon CloudWatch.
- Other supported services and endpoint services.

Characteristics\:

- Uses private IP addresses.
- Associated with Security Groups.
- Generally incurs hourly and data processing charges.

### Gateway vs Interface Endpoint

| Feature | Gateway | Interface |
|--------|--------|--------|
| Technology | Route-table target | AWS PrivateLink |
| Services | S3 and DynamoDB | Many supported AWS services |
| ENI | No | Yes |
| Security Group | Not attached to endpoint | Can be attached |
| Pricing | No hourly endpoint charge | Hourly and data processing charges generally apply |

**Exam tip\:** If a private EC2 instance needs to access S3 without using a NAT Gateway, consider an S3 Gateway Endpoint.

## 4. What is AWS PrivateLink?

AWS PrivateLink provides private connectivity between VPCs and supported services without requiring public internet access or VPC peering.

It is commonly used when\:

- A company provides an application as a service to other AWS customers.
- A consumer VPC needs private access to a service in another VPC.
- Organizations want to expose a specific service rather than connect entire networks.

**Simple distinction\:**

- VPC Peering connects two VPC networks.
- PrivateLink provides private access to a particular service.
- Transit Gateway connects multiple networks through a central hub.

## 5. What are VPC Flow Logs?
VPC Flow Logs capture information about IP traffic going to and from network interfaces in a VPC.

They help engineers troubleshoot networking problems and investigate traffic patterns.

For example, imagine your EC2 instance cannot connect to a database.

Flow Logs can help you investigate\:

- Source IP.
- Destination IP.
- Source port.
- Destination port.
- Protocol.
- Traffic acceptance or rejection status.

### Where can you publish Flow Logs?

- Amazon CloudWatch Logs.
- Amazon S3.
- Amazon Data Firehose.

### Example

Suppose your application tries to connect to an RDS database on port 3306.

The Security Group does not permit the traffic.

Flow Logs may show a rejected traffic record, helping you investigate the problem.

**Important\:** Flow Logs do not capture packet contents. They record network traffic metadata.

## 6. What is a Bastion Host?
A Bastion Host is a server used as a controlled entry point for administrators to access instances in private networks.

Example\:

- An EC2 instance is deployed in a private subnet.
- It does not have a public IP.
- An administrator needs to connect to it using SSH.
- A Bastion Host in a public subnet acts as an intermediate access point.

### Traditional access flow

`Administrator → Bastion Host → Private EC2`

Security best practices\:

- Restrict SSH access to trusted IP addresses.
- Use strong authentication.
- Avoid exposing SSH to everyone.
- Log administrative access.
- Keep the bastion host patched.

**Modern alternative\:** AWS Systems Manager Session Manager can provide managed access to EC2 instances without opening inbound SSH ports or maintaining a bastion host, when configured with the necessary IAM permissions and connectivity.

## 7. Important networking comparison

| Requirement | AWS solution |
|--------|--------|
| Connect two VPCs directly | VPC Peering |
| Connect many VPCs centrally | Transit Gateway |
| Access S3 privately from a VPC | S3 Gateway Endpoint |
| Private access to supported AWS services | Interface Endpoint |
| Provide private access to a specific service | PrivateLink |
| Analyze network traffic metadata | VPC Flow Logs |
| Traditional SSH entry into private instances | Bastion Host |
| Managed EC2 shell access without inbound SSH | Systems Manager Session Manager |

## 8. Real-world production architecture

Let's combine what you learned over Days 6 and 7.

Imagine a company runs three environments\:

- Production VPC.
- Development VPC.
- Shared services VPC.

The company also runs a Node.js application on EC2 and stores files in S3.

A possible architecture\:

## Production networking architecture

**AWS Transit Gateway**

Central network connectivity

**Production VPC**

(Production)

Node.js EC2

RDS

**Development VPC**

(Development)

Dev EC2

**Shared Services VPC**

Security services

**AWS Services**

S3 via Gateway Endpoint

Simplified conceptual diagram. Actual routing, attachments, endpoint policies, and security rules must be configured separately.

Why is this architecture useful?

- Transit Gateway centralizes network connectivity.
- VPC Endpoints provide private service access.
- VPC Flow Logs help troubleshoot traffic.
- Security Groups control application and database communication.
- Session Manager can provide secure administrative access.

## 9. Practical lab – Explore advanced VPC networking

(Hands-on exercise)

Open the AWS Management Console and search for **VPC**\.

Explore the following sections without creating resources\:

| Step | AWS console section | What to explore |
|--------|--------|--------|
| 1 | Peering connections | How VPCs connect |
| 2 | Transit Gateways | Centralized network connectivity |
| 3 | Endpoints | Gateway and Interface endpoints |
| 4 | Flow Logs | Network traffic monitoring |
| 5 | Route Tables | Routes to peering and endpoints |

Then search for **Systems Manager** and explore Session Manager.

**Do not create a Transit Gateway, NAT Gateway, or paid Interface Endpoint just for practice.** These can incur charges.

Official documentation\:

- [VPC Peering](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)
- [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
- [VPC Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
- [VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
- [Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)


## 10. Interview question – Production networking scenario

Imagine you are an AWS Cloud Engineer.

Your company has three VPCs\:

- Production VPC.
- Development VPC.
- Shared Services VPC.

The company wants\:

- All three VPCs to communicate privately.
- EC2 instances to access S3 without using a NAT Gateway for S3 traffic.
- Engineers to investigate rejected network traffic.
- Administrators to connect to private EC2 instances securely without exposing SSH to the internet.

**Answer these four questions\:**

1. Which AWS service would you use to connect all three VPCs?
2. Which endpoint would you use for private S3 access?
3. Which service would help investigate rejected network traffic?
4. Which AWS service would you use instead of a traditional Bastion Host for managed EC2 access?

Try to explain why you selected each service.

---

## Next lesson: Day 8 – Amazon EC2 Fundamentals

You'll learn\:

- What is Amazon EC2?
- EC2 instance types and families.
- AMIs (Amazon Machine Images).
- Key pairs.
- EBS volumes.
- EC2 pricing models.
- Launching and connecting to an EC2 instance.
- SAA-C03 EC2 scenarios.

---