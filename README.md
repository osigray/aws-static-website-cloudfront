# AWS Static Website Hosting with CloudFront & OAC

Live Demo: [https://d1kwiz6584kip8.cloudfront.net](https://d1kwiz6584kip8.cloudfront.net)

## 📌 Architecture Overview
This project demonstrates how to host a secure, highly available static portfolio website on AWS using **Amazon S3** and **AWS CloudFront**. Direct public access to the S3 bucket is completely blocked, and traffic is strictly restricted to CloudFront using **Origin Access Control (OAC)**.

## 🛠️ AWS Services & Tech Stack
- **Hosting:** Amazon S3 (Bucket Policy, Public Access Blocked)
- **CDN / Delivery:** AWS CloudFront (HTTPS, Edge Caching, Custom OAC Policy)
- **Frontend:** HTML5, CSS3, JavaScript (Fetch API)

## 🔒 Security Configuration
- **S3 Public Access Block:** Enabled all 4 public access blocks on the S3 bucket.
- **Origin Access Control (OAC):** Configured CloudFront to authenticate requests to S3 using an IAM-based OAC policy, ensuring zero direct S3 access.
- **SSL/TLS:** Served over HTTPS via CloudFront default SSL certificate.
