
# AWS Critical Thinking — Cloud Storage Solutions and S3

**Author:** Abayomi  
**Date:** 2025-11-09

---

## Table of Contents

1. [Introduction to Cloud Storage](#introduction-to-cloud-storage)  
2. [Storage Solution for Large E-Commerce Website Assets](#storage-solution-for-large-e-commerce-website-assets)  
3. [Security Strategy for Object Storage (30 internal videos)](#security-strategy-for-object-storage-30-internal-videos)  
4. [Disaster Recovery Plan for a Cloud-Based Application](#disaster-recovery-plan-for-a-cloud-based-application)  
5. [Best Practices & Operational Checklist](#best-practices--operational-checklist)  
6. [Implementation Samples (policies, IAM, lifecycle)](#implementation-samples-policies-iam-lifecycle)  
7. [Documentation & GitHub Repo Steps](#documentation--github-repo-steps)  
8. [Appendix — Commands and Useful Links](#appendix--commands-and-useful-links)

---

## 1. Introduction to Cloud Storage

### 1.1 Types of cloud storage
- **Block storage**  
  - Presents raw block devices to an OS (like EBS on AWS). Suitable for boot volumes, databases, and workloads requiring low-latency random I/O.
- **File storage**  
  - Exposes a hierarchical file system (like Amazon EFS, Azure Files). Good for shared file systems, home directories, or lift-and-shift apps expecting NFS/SMB.
- **Object storage**  
  - Stores data as objects with metadata and unique IDs (like Amazon S3, Google Cloud Storage, Azure Blob Storage). Excellent for static assets, backups, logs, archives, and large media files.

**Which type is Amazon S3?**  
Amazon S3 is **object storage**.

### 1.2 Key features of Amazon S3
- **Durability:** Designed for 99.999999999% (11 nines) durability for objects stored across multiple devices and facilities.  
- **Availability:** Multiple storage classes with differing availability SLAs (S3 Standard, S3-IA, S3 One Zone-IA, etc.).  
- **Scalability:** Virtually unlimited capacity; automatically scales to handle massive numbers of objects and requests.  
- **Security:** Integrated access control (IAM, bucket policies, ACLs), encryption at rest and in transit, logging, and audit features.

### 1.3 How S3 differs from Google Cloud Storage and Azure Blob
- **Terminology & integrations:** Core object-store semantics are similar across providers, but APIs, integration points, and advanced features differ (e.g., AWS S3 features like S3 Access Points, S3 Object Lambda, strong integration with CloudFront and AWS IAM).  
- **Ecosystem:** S3 benefits from deeper, native integrations across AWS services (Lambda triggers, Athena for querying, Glacier/Glacier Instant Retrieval, S3 Object Lock for WORM, etc.).  
- **Global services & features:** Features such as S3 Transfer Acceleration, Object Lock, and S3 Intelligent-Tiering are AWS-specific. GCP and Azure offer comparable features but with different pricing and operational models.

### 1.4 Benefits of using S3
- **Cost-effectiveness:** Multiple storage classes for hot, warm, cold, and archive data to optimize cost.  
- **Ease of use:** Simple object API, SDK support across languages, static website hosting, lifecycle rules.  
- **Flexibility:** Versioning, lifecycle policies, cross-region replication, and strong event-driven integrations.

### 1.5 Integration with other AWS services
- **S3 bucket policies & IAM roles:** Fine-grained access control using policies, resource-based policies, and condition keys.  
- **EC2:** EC2 instances can access S3 via IAM roles (Instance Profile) without embedding credentials.  
- **CloudFront:** Use CloudFront as CDN in front of S3 to reduce latency and improve performance globally.  
- **Lambda / Lambda@Edge:** Respond to S3 events with Lambda functions (e.g., image processing). Lambda@Edge can run logic at the CDN edge.  
- **Other integrations:** Athena (query S3), Glue (ETL), Macie (data discovery), CloudTrail (audit logs), S3 Object Lambda (modify object responses), and more.

### 1.6 Best practices (summary)
- Always encrypt data in transit (TLS) and at rest (SSE-S3 / SSE-KMS / client-side encryption).
- Use least-privilege IAM and bucket policies; prefer roles and short-lived credentials.
- Enable S3 Versioning and use lifecycle policies to transition older versions to cheaper classes.
- Use logging and monitoring (CloudTrail + S3 access logs + CloudWatch metrics).
- Use VPC endpoints (Gateway VPC Endpoint for S3) to keep traffic on AWS network.
- Use MFA Delete for critical buckets (where appropriate).

---

## 2. Storage Solution for Large E-Commerce Website Assets

### Problem summary
An e-commerce site stores many large assets (product images, archived videos, high-resolution banners) directly on application servers or in a non-optimized storage layer, causing performance and cost issues.

### Recommendation (high level)
**Use Amazon S3 (for object storage) + Amazon CloudFront (CDN) + origin optimizations**.

### Architecture & rationale
1. **S3 as origin storage**  
   - Store all static assets in S3 buckets organized by environment and content type (e.g., `prod-images`, `prod-media`, `prod-banners`). Benefits: scalability, durability, and reduced load on app servers.
2. **CloudFront CDN in front of S3**  
   - Configure CloudFront distribution with S3 origin to deliver cached assets from edge locations globally; reduces latency for users and offloads read traffic from S3.
3. **Use S3 Transfer Acceleration / multipart upload for large uploads**  
   - For large direct uploads from clients (e.g., vendor uploads), use multipart upload or presigned URLs to upload directly to S3. Consider S3 Transfer Acceleration for geographically distant clients.
4. **Image & video optimization pipeline**  
   - Use Lambda (or Step Functions) triggered by S3 events to generate thumbnails, transcode videos (or call Elastic Transcoder / MediaConvert), and write optimized derivatives back to S3. Optionally use S3 Object Lambda to transform objects on the fly.
5. **Cache control and versioning**  
   - Add long-lived `Cache-Control` headers for static immutable assets and use content hashing in file names to allow infinite caching. Use versioning for immutability and safe rollbacks.
6. **Cost controls**  
   - Use S3 Intelligent-Tiering or lifecycle policies to move infrequently accessed assets to S3 Standard-IA or Glacier, but keep CDN-cached copies for hot assets.

### Performance considerations
- CloudFront reduces latency and improves throughput.  
- Use origin shield (a centralized cache for the origin) in CloudFront for additional protection during traffic spikes.  
- Use multipart upload for faster, resilient large-file uploads.

### Security & access
- Serve assets through CloudFront with OAI/Origin Access Control (OAC) so S3 buckets are not public. Use signed URLs/cookies for expiring access to private assets.

### Operational & management ease
- Centralized management in S3 + IaC (CloudFormation / Terraform) for reproducible buckets and CloudFront distributions.  
- Monitoring via CloudWatch and CloudFront metrics; set alarms for 4xx/5xx or origin errors.

---

## 3. Security Strategy for Object Storage (30 internal videos)

### Goal
Protect 30 internal videos stored in object storage from unauthorized access while preserving usability for authorized employees.

### Requirements summary
- Confidentiality: Only authorized staff can access videos.
- Integrity: Ensure videos are not tampered with.
- Availability: Authorized users can access videos when needed.
- Auditability: Track access and changes.

### Recommended controls

#### 3.1 Encryption
- **In transit:** Enforce TLS (HTTPS) for any access to S3/CloudFront. Use CloudFront HTTPS-only policies.  
- **At rest:** Use **SSE-KMS** (Server-Side Encryption with AWS KMS) with a customer-managed CMK to get audit and fine-grained access control to the encryption keys.  
- **Optional:** For extra security, use client-side encryption where the application encrypts files before upload and only authorized clients have the decryption keys.

#### 3.2 Access control
- **Private bucket + no public access:** Block public access at the bucket level.  
- **Origin access via CloudFront:** Use Origin Access Control (OAC) or Origin Access Identity (OAI) so S3 objects are only accessible through CloudFront.  
- **IAM & resource policies:** Use least-privilege IAM roles and resource-based bucket policies restricting access to specific principals and conditions (e.g., IP ranges, VPC endpoints).  
- **Signed URLs or signed cookies:** Use CloudFront signed URLs or S3 presigned URLs with short TTLs for authorized playback sessions. For internal web apps, implement authentication and generate signed URLs dynamically.  
- **S3 Access Points:** If you have multiple teams or applications, use S3 Access Points with specific policies for controlled access.

#### 3.3 Key management
- Use AWS KMS with a customer-managed key (CMK). Grant decrypt permissions to only authorized roles/services. Enable key rotation.

#### 3.4 Monitoring & logging
- **AWS CloudTrail:** Enable for S3 data events to capture object-level API activity (GetObject, PutObject, DeleteObject).  
- **S3 Server Access Logging or CloudFront logs:** To track downloads and edge accesses.  
- **Amazon Macie:** If videos contain sensitive PII metadata, Macie can help discover and classify.  
- **GuardDuty:** Enable threat detection for unusual activity.  
- **CloudWatch Alarms:** Alert on anomalous access patterns (sudden spikes in GetObject from unexpected IPs).

#### 3.5 Integrity & backups
- **S3 Versioning:** Enable versioning to protect against accidental deletes or overwrites.  
- **Cross-Region Replication (CRR):** Replicate copies to another region for redundancy (optionally encrypted with another CMK).  
- **Object Lock (WORM):** If regulatory immutable retention is needed, use Object Lock with governance/compliance modes.

#### 3.6 Operational workflow for playback
1. Authorize user via corporate SSO (e.g., Cognito or an OIDC provider integrated with application).  
2. Application requests a short-lived CloudFront signed URL or S3 presigned URL for playback.  
3. Client uses the signed URL to stream content from CloudFront. CloudTrail/CloudFront logs the access.

---

## 4. Disaster Recovery Plan for a Cloud-Based Application

### Goals & RTO/RPO
- Define Recovery Time Objective (RTO) and Recovery Point Objective (RPO) per component:
  - **Example:** Production web tier: RTO = 15 minutes, RPO = 1 minute (for dynamic app using managed DB replication). Batch processing: RTO = 4 hours, RPO = 24 hours.
- Tailor DR to business needs and cost constraints.

### Strategy levels
1. **Backups only (Low cost)**  
   - Regular EBS snapshots, RDS automated snapshots, S3 versioning & lifecycle to archive. Manual restore procedures.
2. **Pilot light (Moderate cost)**  
   - Minimal resources running in a secondary region (core configuration, minimal compute). Data replicated continuously; scale up when needed.
3. **Warm standby (Higher cost)**  
   - Scaled-down but running duplicate environment in another region; failover involves scaling to full capacity.
4. **Multi-region active-active (Highest cost, lowest RTO)**  
   - Fully running application across regions with load balancing (Route53 with latency-based routing or multi-region application architecture). Data replication and synchronization required.

### Recommended DR plan (practical)
- **Primary region:** Active production.
- **Secondary region:** Pilot-light or warm-standby depending on budget.
- **Data replication:**  
  - For S3: **Cross-Region Replication (CRR)** for critical buckets.  
  - For databases: Use RDS Read Replicas in secondary region, enable automated backups and point-in-time recovery. For self-managed DBs, use continuous replication tools (e.g., native replication, Debezium/CDC pipelines).
  - For block storage: EBS snapshots continuously copied (or AMIs).
- **Infrastructure as Code (IaC):** Maintain CloudFormation / Terraform templates for the entire stack. Keep templates in GitHub and tag stable versions.
- **DNS & traffic failover:** Use Route53 with health checks and failover routing. Pre-configured DNS TTLs and automation for switching endpoints.
- **Failover automation:** Use scripts or AWS Systems Manager Automation runbooks to promote replicas, update configs, and scale workloads. Use Step Functions or Lambda to orchestrate multi-step failover.
- **Testing & runbooks:** Quarterly DR drills using automation. Maintain runbooks with exact steps, console commands, and contact lists.
- **Data backup retention & recovery:** Store backups in immutable storage or in a separate account/region. Use lifecycle rules to move old backups to Glacier/Deep Archive.
- **Security during DR:** Ensure KMS keys and IAM roles are available in the secondary region or have cross-region key policies in place.

### Recovery procedure (example for web+db+assets)
1. Detect outage in primary region via Route53 health checks or monitoring alerts.
2. Promote RDS read replica in secondary region to primary (or restore latest snapshot and apply binlogs to meet RPO).  
3. Update application config (endpoint) and reissue secrets if needed (via AWS Secrets Manager).  
4. Update Route53 failover records to point to the secondary region (automated).  
5. Scale EC2/ECS/EKS in secondary region via IaC/CD pipeline.  
6. Validate application health and run smoke tests.  
7. Communicate status to stakeholders and document the event.

---

## 5. Best Practices & Operational Checklist

- Enable **S3 Versioning** and store lifecycle rules.
- Enable **MFA Delete** for critical buckets (requires root account operations).
- Use **SSE-KMS** for encryption-at-rest and manage access to CMKs separately from object access.
- Use **VPC Gateway Endpoint** for S3 to keep traffic internal to AWS where possible.
- Use **CloudFront** with Origin Access Control and signed URLs for private assets.
- Use **CloudTrail data events** to capture Get/Put/Delete S3 object activity.
- Use **least privilege** IAM policies, rotate keys, and prefer roles.
- Implement **CI/CD** for infrastructure templates (CloudFormation/Terraform).
- Implement **monitoring & alerts** for traffic spikes, errors, and unusual patterns.
- Run **DR tests** regularly and keep runbooks up-to-date.

---

## 6. Implementation Samples (policy, IAM, lifecycle)

### Sample S3 bucket policy (CloudFront OAC access example)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipalRead",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-prod-assets-bucket/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::123456789012:distribution/EDFDVBD6EXAMPLE"
        }
      }
    }
  ]
}
```

### Sample IAM policy for an app role that reads only specific prefix
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReadProductImages",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-prod-assets-bucket",
        "arn:aws:s3:::my-prod-assets-bucket/product-images/*"
      ]
    }
  ]
}
```

### Sample lifecycle rule (transition to Intelligent-Tiering then Glacier)
```yaml
Rules:
  - ID: "ProductMediaLifecycle"
    Status: "Enabled"
    Filter:
      Prefix: "product-media/"
    Transitions:
      - Days: 30
        StorageClass: INTELLIGENT_TIERING
      - Days: 120
        StorageClass: GLACIER_INSTANT_RETRIEVAL
    NoncurrentVersionTransitions:
      - NoncurrentDays: 30
        StorageClass: GLACIER
    Expiration:
      Days: 3650
```

---

## 7. Documentation & GitHub Repo Steps

**I cannot create a GitHub repository on your behalf**, but below are exact steps and commands you can run to create the repository, add this markdown file, and push it.

### Option A — Create repo via GitHub UI
1. Login to GitHub, click **New repository**.
2. Name it e.g. `aws-critical-thinking`.
3. Add description, choose public/private, do not initialize README if you plan to push local repo.
4. Create repository and follow the instructions shown.

### Option B — Create repo from command line (assuming Git already configured)
```bash
# create local repo and commit the markdown
mkdir aws-critical-thinking
cd aws-critical-thinking
# copy the provided markdown file into this folder as AWS_Critical_Thinking_Project.md
git init
git add AWS_Critical_Thinking_Project.md
git commit -m "Add AWS Critical Thinking project markdown"

# create remote repo on GitHub (use gh CLI if installed)
gh repo create your-username/aws-critical-thinking --public --source=. --remote=origin --push

# or if using manual remote
git remote add origin git@github.com:your-username/aws-critical-thinking.git
git branch -M main
git push -u origin main
```

### What to include in the repo
- `AWS_Critical_Thinking_Project.md` (this file)
- `diagrams/` (optional — include architecture diagrams)
- `scripts/` (IaC snippets: CloudFormation or Terraform)
- `runbooks/` (DR runbooks in markdown)
- `LICENSE` and `CONTRIBUTING.md` if collaborators will work on it

---

## 8. Appendix — Commands and Useful Links

### Useful AWS CLI commands
```bash
# enable versioning
aws s3api put-bucket-versioning --bucket my-prod-assets-bucket --versioning-configuration Status=Enabled

# enable server access logs (target is logging-bucket)
aws s3api put-bucket-logging --bucket my-prod-assets-bucket --bucket-logging-status '{
  "LoggingEnabled": {
    "TargetBucket": "logging-bucket",
    "TargetPrefix": "my-prod-assets/"
  }
}'

# create presigned URL (python boto3)
import boto3, botocore
s3 = boto3.client('s3')
url = s3.generate_presigned_url('get_object', Params={'Bucket':'my-prod-assets-bucket','Key':'product-media/file.mp4'}, ExpiresIn=300)

# replicate configuration and CRR use CloudFormation or console steps
```

---

## Screenshots & Visuals

> **Note on screenshots:** I could not capture your AWS console screenshots from here. To include screenshots:
> 1. In the AWS Console, open the S3 bucket or CloudFront distribution page you want to document.  
> 2. Take screenshots of the settings (versioning, replication, CloudFront origin config).  
> 3. Save them to `diagrams/` and reference them in the markdown using:
>    ```markdown
>    ![S3 Versioning screenshot](diagrams/s3-versioning.png)
>    ```

---

## Closing notes

This document provides a comprehensive set of recommendations: architecture for e-commerce static assets, a security strategy for storing private videos, and an actionable disaster recovery plan. If you'd like, I can:

- Produce a CloudFormation or Terraform starter template for the S3 + CloudFront architecture.
- Produce Lambda sample code for generating thumbnails or creating signed URLs.
- Create a zip bundle of this markdown plus sample IaC and scripts so you can directly upload to GitHub.

---

