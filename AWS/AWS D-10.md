# Day 10 – AWS Storage Services

Welcome to Day 10 of your AWS learning roadmap\!

Today, we'll study one of the most important AWS topics: **storage services**\.

You'll learn how to choose the right storage service for different workloads, configure S3 securely, and understand the differences between S3, EBS, and EFS.

These topics are important for both the AWS Solutions Architect Associate (SAA-C03) exam and entry-level Cloud Engineer interviews.

## Today's learning objectives

By the end of this lesson, you should be able to\:

1. Explain Amazon S3 and its architecture.
2. Understand S3 buckets, objects, and storage classes.
3. Configure versioning, lifecycle policies, and replication.
4. Understand S3 encryption and access control.
5. Compare EBS, EFS, and S3.
6. Choose the right storage service for a real-world application.

---

## 1. What is Amazon S3?

Amazon S3 stands for **Amazon Simple Storage Service**\.

It is an object storage service used to store and retrieve data over the internet or through AWS services.

You can store\:

- Images and videos.
- Documents and PDF files.
- Application backups.
- Log files.
- Static website files.
- Data lake files.
- Application uploads.

**Real-world example\:**

Imagine you have an e-commerce application built using Node.js.

Users upload product images to your application.

Instead of storing these images on the EC2 instance, you can store them in Amazon S3.

```text
          User
            |
            v
      Node.js Application
          (EC2)
            |
            v
        Amazon S3
            |
      ----------------
      |      |       |
    Image  Image   Image
     1      2       3
```

Benefits\:

- Highly durable object storage.
- Scalable storage capacity.
- Integration with many AWS services.
- Multiple storage classes for different access patterns.
- Access control and encryption features.

## 2. S3 Core Concepts

Understand these three terms first.

**Bucket**

A bucket is a container for storing objects.

Example: `my-company-images`

---

**Object**

An object is an individual file stored in a bucket.

Example: `product1.jpg`

---

**Key**

A key is the unique name used to identify an object inside a bucket.

Example: `products/electronics/product1.jpg`

Important points\:

- S3 bucket names must be globally unique within the AWS partition.
- An object consists of its data, key, and metadata.
- S3 uses a flat object namespace; folder-like paths are generally created using prefixes.
- S3 is an object storage service, not a traditional file system.

## 3. S3 Storage Classes

Not every file needs to be accessed frequently.

For example\:

- Product images may be accessed every day.
- Monthly backups may rarely be accessed.
- Old compliance records may need to be retained for years.

S3 offers different storage classes to optimize storage costs and access requirements.

### Important storage classes

| Storage class | Best use |
|--------|--------|
| S3 Standard | Frequently accessed data |
| S3 Intelligent-Tiering | Changing or unpredictable access patterns |
| S3 Standard-IA | Infrequently accessed data requiring multi-AZ resilience |
| S3 One Zone-IA | Infrequently accessed, recreatable data stored in one AZ |
| S3 Glacier Instant Retrieval | Archive data needing millisecond retrieval |
| S3 Glacier Flexible Retrieval | Archive data with minutes-to-hours retrieval |
| S3 Glacier Deep Archive | Long-term archive with typically hours-long retrieval |

### Easy way to remember

**Frequent access** (S3 Standard)

**Unknown access pattern** (Intelligent-Tiering)

**Infrequent access** (Standard-IA)

**Archive, fast retrieval** (Glacier Instant)

**Archive, slower retrieval** (Glacier Flexible)

**Very long-term archive** (Glacier Deep Archive)

**Exam tip\:** Consider retrieval time, storage cost, retrieval cost, minimum storage duration, and availability requirements before choosing a storage class.

## 4. S3 Versioning

What happens if someone accidentally deletes an important file?

Without versioning, you may not be able to recover the previous version.

S3 Versioning maintains multiple versions of an object in a bucket.

Example\:

```text
Bucket: company-documents

report.pdf
  |
  |-- Version 1
  |-- Version 2
  |-- Version 3
```

Benefits\:

- Recover previous object versions.
- Recover from accidental overwrites.
- Recover from accidental deletions.
- Support data protection workflows.

Important points\:

- Versioning is configured at the bucket level.
- When enabled, new versions receive version IDs.
- Deleting an object normally creates a delete marker rather than permanently removing earlier versions.
- Permanently deleting a specific version requires specifying its version ID.
- Versioning can increase storage costs because multiple versions are retained.

**Interview question\:** How can you recover an accidentally deleted S3 object?

**Answer\:** If versioning was enabled before deletion, remove the delete marker or restore an earlier version of the object.

## 5. S3 Lifecycle Policies

Imagine your application generates thousands of log files.

Initially, users need these logs frequently. After several months, they are rarely accessed. After a few years, they may only need to be retained for compliance.

Instead of manually moving files, use an S3 Lifecycle Policy.

Example lifecycle configuration\:

| Object age | Action |
|--------|--------|
| Day 0 | Store in S3 Standard |
| After 30 days | Transition to Standard-IA |
| After 90 days | Transition to Glacier Flexible Retrieval |
| After 365 days | Expire objects, if retention rules allow |

A lifecycle policy can perform\:

1. Transition – move objects to another storage class.
2. Expiration – delete eligible objects.
3. Noncurrent version transition – move older object versions to cheaper storage.
4. Noncurrent version expiration – delete eligible old versions.

**Important\:** Lifecycle transitions and expiration must be designed around minimum storage durations, retrieval needs, and compliance retention requirements.

## 6. S3 Replication

Replication automatically copies objects from one S3 bucket to another.

There are two important types.

**1\. Same-Region Replication (SRR)**

(Same AWS Region)

Example: Copy objects between two buckets in `ap-south-1`\.

**2\. Cross-Region Replication (CRR)**

(Different AWS Regions)

Example: Replicate objects from Mumbai (`ap-south-1`\) to Singapore (`ap-southeast-1`\).

### Common use cases

| Requirement | Replication type |
|--------|--------|
| Copy objects within the same Region | SRR |
| Disaster recovery in another Region | CRR |
| Maintain copies for compliance | SRR or CRR, depending on requirements |
| Reduce latency for users in different Regions | CRR may help |

Important replication requirements\:

- Enable versioning on both source and destination buckets.
- Configure replication rules.
- Provide the required IAM permissions.
- Existing objects are not automatically replicated by default when you first enable replication; use S3 Batch Replication if you need to replicate existing objects.

**Remember\:** Replication is not the same as backup. If an object deletion or unwanted change is replicated, it can affect the destination depending on the replication configuration. Design protection accordingly.

## 7. S3 Security – Encryption and Access Control

S3 security is an important exam topic.

You should understand three main areas\:

1. Encryption.
2. Bucket policies and IAM policies.
3. Block Public Access.

### A. S3 Encryption

Encryption protects data so unauthorized people cannot read it.

S3 supports server-side encryption options.

| Encryption type | Explanation |
|--------|--------|
| SSE-S3 | S3 manages encryption keys |
| SSE-KMS | Uses AWS Key Management Service (KMS) keys |
| DSSE-KMS | Uses two layers of server-side encryption with KMS |
| SSE-C | Customer provides encryption keys with requests |

**For beginners, remember\:**

- SSE-S3: AWS manages the keys.
- SSE-KMS: KMS provides key management and additional control over key usage.
- SSE-C: You manage and provide the encryption key.

S3 encrypts new object uploads by default with SSE-S3 unless you configure a different encryption approach.

### B. Bucket Policy

A bucket policy is a resource-based policy attached directly to an S3 bucket.

It controls who can access the bucket and what actions they can perform.

Example use cases\:

- Allow a specific IAM role to upload files.
- Deny access unless requests use HTTPS.
- Allow access from a particular AWS account.

### C. Block Public Access

S3 Block Public Access helps prevent buckets and objects from becoming publicly accessible.

For most private application buckets, keep all four Block Public Access settings enabled unless you have a carefully reviewed reason to change them.

### D. IAM Policy vs Bucket Policy

| IAM policy | Bucket policy |
|--------|--------|
| Attached to an IAM identity | Attached to an S3 bucket |
| Controls what an identity can do | Controls access to that bucket |
| Identity-based policy | Resource-based policy |

**Production best practices\:**

- Keep application buckets private.
- Use IAM roles for EC2 applications.
- Enable encryption.
- Enable versioning for important data.
- Restrict permissions using least privilege.
- Use CloudTrail data events when you need auditing of S3 object-level API activity.
- Consider S3 server access logging or CloudTrail depending on your audit requirements.

### E. S3 Access Points

An S3 Access Point provides a dedicated access endpoint with its own access policy for a bucket.

This is useful when many teams or applications need different access permissions to the same bucket.

For example\:

- Finance team accesses finance reports.
- Marketing team accesses marketing assets.
- Application role uploads user documents.

Each can use a separate access point with a different policy.

---

## 8. EBS vs EFS vs S3

This is one of the most important storage comparisons for the SAA-C03 exam.

AWS provides different storage types for different requirements.

**Amazon EBS – Block Storage**

Think of EBS as a hard disk attached to an EC2 instance.

- Suitable for operating systems and databases.
- Provides persistent block storage.
- Volumes are associated with an Availability Zone.
- Supports snapshots.

---

**Amazon EFS – File Storage**

Think of EFS as a shared network file system.

- Multiple Linux EC2 instances can access shared files.
- Automatically grows and shrinks as data changes.
- Suitable for shared application files.
- Regional EFS file systems are designed for multi-AZ availability.

---

**Amazon S3 – Object Storage**

Think of S3 as an object storage service for files and data.

- Suitable for images, videos, backups and logs.
- Accessed through APIs and HTTP-based interfaces.
- Highly scalable.
- Offers multiple storage classes.

### Comparison table

| Feature | EBS | EFS | S3 |
|--------|--------|--------|--------|
| Storage type | Block | File | Object |
| Typical access | EC2 block device | Network file system | API/HTTP |
| Multiple EC2 access | Limited; special configurations for supported multi-attach volumes | Yes | Via APIs |
| Common use | OS and databases | Shared files | Images and backups |
| Capacity management | Provisioned volume | Elastic | Elastic |
| Snapshot/backup | EBS snapshots | AWS Backup or other backup methods | Versioning and replication |

### Which one should you choose?

| Requirement | Recommended service |
|--------|--------|
| EC2 operating system disk | EBS |
| Database storage on EC2 | EBS |
| Shared files for multiple Linux EC2 instances | EFS |
| Product images and videos | S3 |
| Application backups | S3 |
| Static website assets | S3 |
| Shared file storage across multiple AZs | Regional EFS |

**Exam tip\:** If a question says multiple EC2 instances need to access the same shared file system, think about EFS.

---

## 9. Practical Lab – Create an S3 Bucket

Let's explore S3 using the AWS Console.

(Recommended beginner lab)

### Step 1: Open S3

1. Log in to the AWS Management Console.
2. Search for **S3**\.
3. Open Amazon S3.
4. Select **Create bucket**\.

### Step 2: Configure the bucket

Use these example settings\:

| Setting | Value |
|--------|--------|
| Bucket name | A globally unique name, such as `my-demo-bucket-2026-unique` |
| AWS Region | Asia Pacific (Mumbai), if desired |
| Object Ownership | ACLs disabled |
| Block Public Access | Keep all settings enabled |
| Bucket Versioning | Enable |
| Default encryption | SSE-S3 |

Remember that the example bucket name may already be taken. S3 bucket names must be globally unique.

### Step 3: Create the bucket

Click **Create bucket**\.

### Step 4: Upload a file

1. Open the bucket.
2. Select **Upload**\.
3. Add a test file, such as `hello.txt`\.
4. Select **Upload**\.

### Step 5: Test versioning

1. Open the bucket.
2. Upload `hello.txt` again with different content.
3. Open the object list.
4. Enable **Show versions** if necessary.
5. Observe the different versions.

### Step 6: Explore lifecycle policies

1. Open the bucket.
2. Select **Management**\.
3. Find **Lifecycle rules**\.
4. Explore the options for transitions and expiration.

You do not need to create a lifecycle rule for this exercise.

### Step 7: Clean up

To avoid unnecessary storage charges\:

1. Delete the test objects and all their versions.
2. Delete the bucket after it is empty.

**Cost reminder\:** S3 storage, requests, retrievals and data transfer can incur charges. Some storage classes also have minimum storage durations and retrieval fees. Keep your lab small.

---

## 10. Production Example – Node.js Application Using S3

Let's connect this lesson to your Node.js deployment practice.

Suppose users upload profile images to your application.

A production-style flow could be\:

1. User requests to upload a profile image.
2. Node.js application generates a pre-signed S3 upload URL.
3. The browser uploads the image directly to S3 using that URL.
4. S3 stores the image in a private bucket.
5. The application stores the object key in its database.
6. The application can generate a pre-signed download URL when authorized users need access.

### Why use pre-signed URLs?

A pre-signed URL provides temporary access to a specific S3 operation.

Benefits\:

- The bucket can remain private.
- Users do not need AWS credentials.
- Upload and download access can expire.
- Large files can be uploaded without passing all file data through your EC2 application.

**Security considerations\:**

- Use an EC2 IAM role for the application.
- Grant only the required S3 permissions.
- Set short, appropriate URL expiration times.
- Validate file types and file sizes in your application.
- Do not trust the filename or content type supplied by a user.
- Keep sensitive uploaded files private.
- Consider malware scanning and content validation for user uploads.

---

## 11. Day 10 Interview Scenario

**Scenario\:**

A company runs an e-commerce application on EC2 using Node.js.

It needs to\:

- Store thousands of product images.
- Allow multiple EC2 instances to access shared application files.
- Store application and database files persistently.
- Keep older backups for several years.
- Recover accidentally deleted files.
- Keep uploaded files private.

**Your task\:** Recommend the appropriate AWS storage services and features.

Try to explain\:

1. Which service would you use for product images?
2. Which service would provide shared file storage?
3. Which service would provide persistent block storage for EC2?
4. How would you archive older backups?
5. How would you recover deleted objects?
6. How would you secure uploaded files?

Write your answer as if you were explaining your design to an interviewer.

---

## Coming next: Day 11 – AWS Database Services

We'll cover\:

- Amazon RDS.
- Amazon Aurora.
- Amazon DynamoDB.
- Read Replicas.
- Multi-AZ deployments.
- Database backups and encryption.
- RDS vs DynamoDB.
- Choosing databases for real-world applications.

---