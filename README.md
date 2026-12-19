# AWS S3 Static Website Hosting

## Project Overview

This project demonstrates how to host a static website using Amazon Simple Storage Service (Amazon S3).

I created an S3 bucket, uploaded HTML website files, enabled static website hosting, and configured a bucket policy to allow public read access.

The website can be accessed through the S3 static website endpoint.

## Project Objectives

- Understand Amazon S3 and bucket creation.
- Upload website files to an S3 bucket.
- Configure static website hosting.
- Understand S3 bucket policies and permissions.
- Enable public read access for website objects.
- Host and access a static website through a browser.

## AWS Services and Technologies Used

- Amazon S3
- AWS Management Console
- HTML
- CSS
- Bucket Policy
- Static Website Hosting

## Architecture

```text
              User Browser
                   |
                Internet
                   |
             S3 Website URL
                   |
               S3 Bucket
                   |
          -------------------
          |                 |
       index.html        error.html
          |                 |
          -------------------
                   |
             Website Display
```

## Project Implementation

### Step 1: Create an S3 Bucket

- Opened the AWS Management Console.
- Navigated to Amazon S3.
- Created a new general-purpose S3 bucket.
- Selected the AWS Mumbai region (ap-south-1).
- Configured the bucket settings.

### Step 2: Create Website Files

Created two HTML files:

- `index.html` – Main website page.
- `error.html` – Error page displayed for missing pages.

### Step 3: Upload Website Files

- Opened the created S3 bucket.
- Selected the Objects tab.
- Uploaded `index.html` and `error.html`.

### Step 4: Enable Static Website Hosting

- Opened the bucket Properties tab.
- Navigated to Static website hosting.
- Enabled static website hosting.
- Configured `index.html` as the index document.
- Configured `error.html` as the error document.

### Step 5: Configure Bucket Policy

Configured a bucket policy to allow public read access to website objects.

Example bucket policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadForWebsite",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::static-website-poova/*"
    }
  ]
}
```


### Step 6: Test the Website

- Copied the S3 bucket website endpoint.
- Opened the endpoint in a web browser.
- Verified that the HTML webpage loaded successfully.

## S3 Bucket Configuration

| Configuration | Value |
|---|---|
| AWS Service | Amazon S3 |
| Region | ap-south-1 (Mumbai) |
| Bucket Type | General Purpose |
| Website Hosting | Enabled |
| Index Document | index.html |
| Error Document | error.html |
| Public Access | Public read for website objects |

##Screenshots

| Screenshot | Description |
|---|---|
| bucket-created.png | S3 bucket creation |
| files-uploaded.png | Uploaded HTML files |
| static-hosting-enabled.png | Static website hosting configuration |
| bucket-policy.png | Bucket policy configuration |
| website-working.png | Website running in browser |

## Troubleshooting

| Issue | Solution |
|---|---|
| Access Denied | Check bucket policy and public access settings |
| 403 Forbidden | Verify public read permissions |
| 404 Not Found | Check the index document name |
| Website not opening | Verify static website hosting is enabled |
| Bucket policy error | Check the bucket ARN and account-level public access settings |

## What I Learned

- Amazon S3 bucket creation and configuration.
- Uploading and managing objects in S3.
- Static website hosting.
- S3 bucket policies and permissions.
- Public access configuration.
- Basic AWS troubleshooting.


## Future Improvements

- Configure Amazon CloudFront for HTTPS delivery.
- Connect a custom domain using Amazon Route 53.
- Configure HTTPS using AWS Certificate Manager.
- Implement better access controls and monitoring.

## Author

**Poovarasan**

Cloud Computing Fresher

Skills: AWS | Linux | Networking | Docker | Git & GitHub
