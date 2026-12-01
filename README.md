# 🔐 Secure Static Website Hosting Using Amazon S3 and CloudFront OAC

**AWS Cloud Security Project | Amazon S3 · CloudFront · OAC · IAM Policies · HTTPS · AWS SigV4**

Implemented a secure static website hosting architecture using Amazon S3 and Amazon CloudFront.

Hosted a publicly accessible website through CloudFront while keeping the underlying S3 bucket private. Configured Origin Access Control (OAC) to securely authenticate CloudFront requests to the S3 origin using AWS Signature Version 4.

The architecture prevents direct public access to S3 objects while allowing visitors to access website content through the CloudFront distribution.

## Project Screenshots

<details>
<summary><strong>1. Amazon S3 Bucket Configuration</strong></summary>

Created a dedicated S3 bucket to store the static website files.

**Bucket configuration:**
- Created bucket: `abhilash-secure-static-site-2026`
- AWS Region: `ap-south-1` (Mumbai)
- Block Public Access enabled.
- Uploaded website files to the bucket root.
- Kept the S3 bucket private.

**Private S3 Bucket:**

![Private S3 Bucket](screenshots/01-s3-private-bucket.png)

**Website Files Uploaded:**

![Website Files](screenshots/02-s3-website-files.png)

</details>

<details>
<summary><strong>2. CloudFront Distribution Configuration</strong></summary>

Created an Amazon CloudFront distribution to deliver website content globally through AWS edge locations.

**Distribution configuration:**
- Distribution ID: `E3IKTOEZRXNGT8`
- Origin: Private Amazon S3 bucket.
- Origin access: Origin Access Control (OAC).
- Default root object: `index.html`.
- Viewer protocol policy: Redirect HTTP to HTTPS.
- Enabled recommended S3 cache settings.

**CloudFront Distribution:**

![CloudFront Distribution](screenshots/03-cloudfront-distribution.png)

</details>

<details>
<summary><strong>3. Origin Access Control (OAC)</strong></summary>

Configured CloudFront Origin Access Control to securely connect the CloudFront distribution to the private S3 bucket.

**OAC configuration:**
- Origin type: Amazon S3.
- Signing behavior: Always sign requests.
- Signing protocol: AWS Signature Version 4.
- Associated with the CloudFront S3 origin.

OAC ensures that CloudFront sends authenticated requests to S3 instead of requiring public bucket access.

**OAC Configuration:**

![OAC Configuration](screenshots/04-oac-configuration.png)

</details>

<details>
<summary><strong>4. S3 Bucket Policy and Access Control</strong></summary>

Configured an AWS-generated resource-based bucket policy to authorize access from the specific CloudFront distribution.

**Bucket policy permissions:**
- Principal: `cloudfront.amazonaws.com`
- Effect: `Allow`
- Action: `s3:GetObject`
- Resource: Website objects in the S3 bucket.
- Condition: Specific CloudFront distribution ARN.

The `AWS:SourceArn` condition restricts the permission to the configured CloudFront distribution.

CloudFront receives read-only access to website objects. No upload or delete permissions are granted.

**S3 Bucket Policy:**

![S3 Bucket Policy](screenshots/05-s3-bucket-policy.png)

**Block Public Access:**

![S3 Block Public Access](screenshots/06-s3-block-public-access.png)

</details>

<details>
<summary><strong>5. Website Access and Security Testing</strong></summary>

Verified that the website is accessible through CloudFront while the underlying S3 objects remain private.

**CloudFront Website Access:**

- Accessed the website using the CloudFront distribution domain.
- Verified successful website loading.
- Verified HTTPS access.
- Configured HTTP requests to redirect to HTTPS.

![CloudFront Website Success](screenshots/06-cloudfront-website-success.png)

**Direct S3 Access Denied:**

Attempted to access the S3 object directly using its S3 URL.

AWS returned an `AccessDenied` response because public access is blocked and the request did not originate through the authorized CloudFront distribution.

![Direct S3 Access Denied](screenshots/07-direct-s3-access-denied.png)

</details>

## Architecture

![Secure S3 CloudFront Architecture](architecture/architecture-diagram.png)

**Content Delivery Flow:**

Website Visitor → HTTPS → CloudFront Distribution → Origin Access Control → Private S3 Bucket

**Security Flow:**

- CloudFront signs origin requests using AWS Signature Version 4.
- S3 validates the request against the bucket policy.
- Only the authorized CloudFront distribution receives permission to retrieve website objects.
- Direct public S3 object access is denied.

## What I Built

- Created a private Amazon S3 bucket for static website files.
- Uploaded `index.html` and `style.css` to S3.
- Created an Amazon CloudFront distribution.
- Configured Origin Access Control (OAC).
- Configured authenticated origin requests using AWS Signature Version 4.
- Applied a distribution-specific S3 bucket policy.
- Kept S3 Block Public Access enabled.
- Configured the default root object as `index.html`.
- Enabled HTTP-to-HTTPS redirection.
- Tested CloudFront website access and direct S3 access.

## S3 Bucket Security Policy

The bucket policy grants the CloudFront service principal permission to retrieve website objects.

**Actual policy configuration:**

- Principal: `cloudfront.amazonaws.com`
- Action: `s3:GetObject`
- Resource: `arn:aws:s3:::abhilash-secure-static-site-2026/*`
- Condition: `AWS:SourceArn` matches the project's CloudFront distribution ARN.

This follows the principle of least privilege by granting only the required object-read permission to the authorized distribution.

## Testing Results

| Test | Expected Result | Status |
|---|---|---|
| CloudFront website access | Website loads | Successful |
| CloudFront HTTPS access | Website loads securely | Successful |
| HTTP-to-HTTPS behavior | Redirect to HTTPS | Configured |
| Direct S3 object access | Access Denied | To be recorded |
| S3 Block Public Access | Enabled | To be recorded |
| CloudFront OAC configuration | Configured | Verified |
| Distribution-specific bucket policy | Configured | Verified |

## Technologies

`AWS S3` `AWS CloudFront` `Origin Access Control` `AWS IAM Policies` `AWS Signature Version 4` `HTTPS` `AWS Management Console`

## Repository Structure

```text
aws-mini-project-2-cloudfront-s3/
│
├── architecture/
│   └── architecture-diagram.png
│
├── documentation/
│   ├── architecture.md
│   ├── implementation.md
│   └── security.md
│
├── screenshots/
│   ├── 01-s3-private-bucket.png
│   ├── 02-s3-website-files.png
│   ├── 03-cloudfront-distribution.png
│   ├── 04-oac-configuration.png
│   ├── 05-s3-bucket-policy.png
│   ├── 06-s3-block-public-access.png
│   ├── 06-cloudfront-website-success.png
│   └── 07-direct-s3-access-denied.png
│
├── website/
│   ├── index.html
│   └── style.css
│
└── README.md
```

**Project:** Secure Static Website Hosting Using Amazon S3 and CloudFront OAC