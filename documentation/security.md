## Security Testing

### Test 1: CloudFront Access
Result: SUCCESS

Website was accessible through the CloudFront
distribution domain using HTTPS.

### Test 2: Direct S3 Access
Result: DENIED

Direct anonymous access to the S3 object
returned HTTP 403 AccessDenied.

### Conclusion
The website is publicly accessible through
CloudFront while the S3 origin remains private.