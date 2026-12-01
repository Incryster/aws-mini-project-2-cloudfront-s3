
## Step 1: Private S3 Bucket Creation

Created an Amazon S3 bucket to store the static website files.

### Security Configuration
- Block Public Access: Enabled
- Object Ownership: Bucket owner enforced
- Encryption: SSE-S3
- Bucket Versioning: Disabled

### Purpose
The bucket stores website content without exposing
the objects directly to the public internet.

### Security Benefit
Public access is blocked. Access will later be
granted only to the authorized CloudFront distribution.


## Step 2: Website Development

Developed a static website using HTML5 and CSS3.

Files:
- index.html
- style.css

The website will be stored in Amazon S3 and
delivered through Amazon CloudFront.

## Step 3: Website Upload

Uploaded index.html and style.css to the private
Amazon S3 bucket.

Verified that both objects were successfully uploaded.

The bucket remains private.

## Step 4: CloudFront Distribution

Created an Amazon CloudFront distribution with
the private S3 bucket as its origin.

Configuration:
- Origin: S3 REST endpoint
- Viewer protocol: Redirect HTTP to HTTPS
- Allowed methods: GET, HEAD
- Default root object: index.html

CloudFront provides caching and secure content delivery.

## Step 5: Origin Access Control

Configured CloudFront Origin Access Control (OAC).

Signing behavior: Always
Signing protocol: AWS Signature Version 4

OAC allows CloudFront to send authenticated
requests to the private S3 origin.

This prevents the need for public S3 access.

## Step 6: S3 Bucket Policy

Configured a resource-based S3 bucket policy.

Permissions:
- Principal: CloudFront service
- Action: s3:GetObject
- Resource: Website objects
- Condition: Specific CloudFront distribution ARN

Security outcome:
Only the authorized CloudFront distribution
is granted permission to retrieve website objects.

