# Day 5 – AWS Identity and Access Management (IAM)

(AWS SAA-C03 preparation) (Beginner level)

**Today's goal\:** Learn how AWS controls access to resources, how to create secure permissions, and how to protect your AWS account.

IAM is one of the most important AWS topics. Almost every AWS service uses IAM permissions in some way.

**12-week learning roadmap** Day 5 of 84

## 1. What is AWS IAM?
**IAM stands for Identity and Access Management.**

It is an AWS service that helps you control\:

- Who can access your AWS account?
- Which AWS resources can they access?
- What actions can they perform?
- Under what conditions can they access resources?

### Real-world example

Imagine you work in a company with three employees\:

| Employee | Responsibility |
|--------|--------|
| Developer | Deploy applications |
| Database administrator | Manage databases |
| Security administrator | Manage security settings |

Should all three employees have full administrator access?

No.

The developer needs application deployment permissions, the database administrator needs database permissions, and the security administrator needs security management permissions.

IAM helps enforce these permissions.

## 2. Important IAM components

There are five key concepts you must understand\:

1. IAM Users
2. IAM Groups
3. IAM Roles
4. IAM Policies
5. IAM Permissions

### A. IAM Users

An IAM user represents an identity that can access AWS.

For example\:

- `developer-user`
- `database-admin`
- `security-admin`

An IAM user can have\:

- Console password access.
- Programmatic access through access keys, when needed.

**Example\:** A developer uses an IAM user to sign in to the AWS Management Console.

**IAM User: developer-user**

Identity with permissions assigned directly or through groups and policies.

### B. IAM Groups

An IAM group is a collection of IAM users.

Instead of assigning the same permissions to every employee individually, you can assign permissions to a group.

Example\:

**Developers Group**

Contains shared permissions

All members receive the permissions attached to the group.

**Important\:** IAM groups contain users, not roles or other groups.

### C. IAM Roles

An IAM role is an identity with permissions that can be assumed by a trusted entity.

Roles are commonly used by\:

- EC2 instances.
- Lambda functions.
- Applications.
- Users from another AWS account.
- Federated identities.

**Example\:**

Suppose your Node.js application runs on an EC2 instance and needs to read files from an S3 bucket.

You should not hardcode AWS access keys in your Node.js application.

Instead\:

1. Create an IAM role.
2. Attach the required S3 permissions.
3. Allow EC2 to assume that role.
4. Attach the role to your EC2 instance.
5. Your application obtains temporary credentials automatically through the AWS SDK.

## EC2 accessing S3 using an IAM role

**EC2 instance**

Node.js application

Assumes IAM role

**IAM Role**

Allows required S3 actions

**Amazon S3**

Application reads authorized objects

**Interview tip\:** When asked how an EC2 instance securely accesses S3, a common answer is: use an IAM role attached to the EC2 instance.

### D. IAM Policies

An IAM policy is a document that defines permissions.

It specifies\:

- Effect: Allow or Deny.
- Action: What operation is permitted or denied.
- Resource: Which AWS resource is affected.
- Condition: Optional circumstances under which the permission applies.

Example policy\:

```json

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::company-files",
        "arn:aws:s3:::company-files/*"
      ]
    }
  ]
}
```

Let's understand this policy\:

| Policy field | Meaning |
|--------|--------|
| Version | Policy language version |
| Effect | Allow or Deny |
| Action | S3 operations |
| Resource | Specific S3 bucket and objects |
| Condition | Optional additional restrictions |

This policy allows listing the `company-files` bucket and reading its objects.

It does not grant permission to upload or delete objects.

### E. IAM Permissions

Permissions determine what an identity is allowed or denied to do.

For example\:

- `s3:GetObject` – read an S3 object.
- `s3:PutObject` – upload an S3 object.
- `s3:DeleteObject` – delete an S3 object.
- `ec2:StartInstances` – start EC2 instances.
- `ec2:StopInstances` – stop EC2 instances.

Remember: IAM policies define permissions; IAM evaluates those policies when access is requested.

## 3. IAM User vs Group vs Role vs Policy

This comparison is important for interviews.

| Component | Purpose |
|--------|--------|
| User | Represents an IAM identity |
| Group | Organizes IAM users |
| Role | Provides assumable permissions |
| Policy | Defines permissions |
| Permission | Defines allowed or denied actions |

A simple way to remember\:

- User = Person or identity.
- Group = Collection of users.
- Role = Identity that can be assumed.
- Policy = Permission rules.

## 4. AWS IAM security best practices

These are important both for the certification exam and real-world AWS engineering.

### 1. Follow the principle of least privilege

Give users and applications only the permissions they actually need.

For example\:

A developer who only needs to read S3 files should not receive full S3 administrator access.

### 2. Protect the root user

The AWS root user has extensive account-level privileges.

Best practices\:

- Enable MFA.
- Do not use root credentials for routine work.
- Do not create root access keys.
- Keep root credentials secure.

### 3. Enable MFA
MFA stands for Multi-Factor Authentication.

It adds another verification step beyond a password.

For example\:

1. Enter your password.
2. Enter a code from an authenticator app or use another supported MFA method.

This helps protect your account if your password is compromised.

### 4. Avoid hardcoded access keys

Never store AWS access keys directly inside\:

- Source code.
- GitHub repositories.
- Public configuration files.
- Application images.

Use IAM roles and temporary credentials wherever possible.

### 5. Rotate credentials when required

Manage credentials securely, rotate long-lived credentials according to your organization's security requirements, and remove unused credentials.

### 6. Use IAM Access Analyzer

IAM Access Analyzer helps identify resources that are shared externally and supports policy validation and access analysis.

## 5. How AWS evaluates permissions

A very important exam concept\:

**Explicit Deny overrides Allow.**

A simplified permission evaluation\:

**An AWS API request is made**

**Evaluate applicable policies**

**Explicit Deny**

(Denied)

**Applicable Allow**

(Allowed\*)

\*An Allow is effective only when all applicable policy requirements and other access controls permit the request. By default, access is denied.

Remember these rules\:

- Explicit Deny overrides an Allow.
- An explicit Allow is generally required.
- If no applicable Allow exists, access is denied by default.
- Other policy types, such as permissions boundaries, SCPs, and resource-based policies, can affect the final decision.

## 6. Important IAM policy types

| Policy type | Purpose |
|--------|--------|
| Identity-based policy | Attached to users, groups, or roles |
| Resource-based policy | Attached to resources, such as S3 buckets |
| Permissions boundary | Sets maximum permissions for an IAM identity |
| Service Control Policy (SCP) | Sets maximum available permissions for accounts in AWS Organizations |
| Session policy | Limits permissions for a particular role session |

**Exam tip\:** An SCP does not grant permissions. It defines the maximum permissions available within an AWS Organizations account.

## 7. Practical lab – Explore IAM in AWS Console

(Hands-on exercise)

Let's explore IAM.

**Step 1 – Open IAM**

Go to AWS Management Console and search for IAM.

**Step 2 – Explore Users**

- Click Users.
- Check whether IAM users exist.
- Open a user to explore its permissions.

Do not modify existing users.

**Step 3 – Explore Groups**

- Click User groups.
- Explore how groups organize users.
- Look at policies attached to groups.

**Step 4 – Explore Roles**

- Click Roles.
- Search for EC2-related roles.
- Explore their trust relationships and permissions.

**Step 5 – Explore Policies**

- Click Policies.
- Search for `AmazonS3ReadOnlyAccess`\.
- Open it and examine its JSON permissions.

**Step 6 – Explore MFA**

- Open your account's security credentials section.
- Explore MFA options.
- Enable MFA for your root user if it is not already enabled and you are authorized to do so.

**AWS official documentation**

- [Introduction to AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [IAM policies and permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)

## 8. Real-world scenario – Node.js application on EC2

Let's connect IAM with your previous Node.js deployment learning.

Imagine\:

- Your Node.js application runs on EC2.
- It needs to download configuration files from S3.
- You want to avoid storing access keys in the application.

Recommended design\:

1. Create an IAM role for EC2.
2. Configure the role's trust policy to allow the EC2 service to assume it.
3. Attach a least-privilege policy granting `s3:GetObject` on the required bucket objects.
4. Attach the role to the EC2 instance through an instance profile.
5. Use the AWS SDK's default credential provider chain to obtain temporary credentials.

**Production security recommendation\:** Do not grant `s3:*` or `AdministratorAccess` when the application only needs to read specific files.

---

## 9. Interview question

Imagine you are an AWS Cloud Engineer.

Your company has deployed a Node.js application on an EC2 instance.

The application needs to upload and download files from an S3 bucket.

Your senior engineer asks\:

1. Which IAM component should you create for the EC2 instance?
2. Why should you not hardcode AWS access keys in the Node.js application?
3. Which S3 permissions would you grant if the application only needs to upload and download files?
4. How would you follow the principle of least privilege?

---

## Coming up: Day 6 – AWS Networking Fundamentals

You will learn\:

- What is a VPC?
- Public and private IP addresses.
- Subnets.
- Internet Gateway.
- Route Tables.
- NAT Gateway.
- Security Groups and Network ACLs.

Networking is one of the biggest topics in AWS Solutions Architect interviews and certification exams.

---