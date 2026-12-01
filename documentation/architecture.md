
# Architecture

## Secure Static Website Hosting

```mermaid
flowchart LR
    U[Internet Visitor]
    CF[Amazon CloudFront]
    OAC[Origin Access Control]
    S3[(Private Amazon S3 Bucket)]

    U -->|HTTPS| CF
    CF -->|Signed Request - SigV4| OAC
    OAC -->|Authorized Request| S3

    P[S3 Bucket Policy]
    P -.->|Allows specific distribution| S3

    X[Direct Public S3 Access]
    X -.->|403 Access Denied| S3
```

## Architecture Explanation

1. Visitors request the website through CloudFront.
2. CloudFront checks its cache.
3. CloudFront uses OAC to sign requests to S3.
4. S3 evaluates the bucket policy.
5. Authorized requests retrieve website objects.
6. Direct public S3 access is denied.
