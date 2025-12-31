# AWS Static Portfolio Website

This project demonstrates hosting a production-ready static portfolio website on AWS using a serverless and cost-optimized architecture.

## 🔗 Live Website
https://d24rbg5wpwuh.cloudfront.net

## 🏗 Architecture
User → Amazon CloudFront (CDN + HTTPS) → Amazon S3 (Static Website)

## ☁️ AWS Services Used
- Amazon S3 – Static website hosting
- Amazon CloudFront – CDN and HTTPS
- AWS Certificate Manager (ACM) – Default SSL certificate
- AWS IAM – Secure access configuration

## 🚀 Features
- HTTPS enabled using CloudFront
- Global content delivery via CDN
- Secure access using Origin Access Control (OAC)
- Serverless and cost-optimized architecture
- High availability and scalability

## 🔐 Security
- Enforced HTTPS for all traffic
- S3 bucket access restricted using CloudFront OAC
- No public servers (EC2) exposed

## 💰 Cost Optimization
- Serverless design (no EC2)
- No custom domain cost
- No AWS WAF enabled
- Pay-as-you-go CloudFront usage

## 📌 Learning Outcomes
- Hands-on experience with AWS S3 and CloudFront
- Understanding CDN, HTTPS, and DNS behavior
- Real-world cloud deployment experience
- Best practices for secure static website hosting

## 👨‍💻 Author
**Sanmugasuntharam**  
Aspiring DevOps & Cloud Engineer
