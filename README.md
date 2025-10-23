# ☁️ AWS Portfolio Mirror (S3 + CloudFront + Terraform)

Hey there 👋  
This repository hosts a mirror of my personal portfolio on **AWS** using **S3**, **CloudFront**, **Route 53**, and **Terraform**.  
The goal: actually **design, automate, and deploy** cloud infrastructure — not just read about it.

---

## 🧭 Overview

This is a static site deployed the *right* way on AWS:

- 🗂️ **Amazon S3** — stores the site files (HTML/CSS/JS)
- 🌎 **Amazon CloudFront** — global CDN, caching, and HTTPS
- 🔐 **AWS Certificate Manager (ACM)** — TLS certificates for HTTPS
- 🧭 **Amazon Route 53** — DNS record for a custom subdomain
- ⚙️ **Terraform** — Infrastructure as Code for everything above

---

## 🧱 Tech Stack

| Category | Tech |
|---|---|
| Cloud | AWS (S3, CloudFront, Route 53, ACM, IAM) |
| IaC | Terraform (HCL) |
| Automation | GitHub Actions (optional) • Bash script |
| Tools | AWS CLI • VS Code • Git & GitHub |
| Concepts | Infrastructure as Code • Secure Static Hosting • CDN • DNS • TLS |

---

## 🚀 What I Learned

- Building AWS resources with **Terraform** instead of manual console clicks  
- Keeping S3 **private** and serving through CloudFront via **Origin Access Control (OAC)**  
- Why CloudFront certificates must be in **us-east-1** (ACM)  
- How **Route 53** DNS + HTTPS fit together in a real deployment  
- Patience while CloudFront finishes deploying 😅

---

## ⚙️ How It Works

1. **Terraform** creates the S3 bucket, CloudFront distribution, ACM certificate, and Route 53 alias.  
2. I place the static site in `/site/` and upload it to S3.  
3. **CloudFront** serves content over HTTPS worldwide.  
4. Updates are deployed via a **local script** or **GitHub Actions** that syncs S3 and **invalidates** CloudFront.

---

## 🔒 Security Highlights

- S3 bucket is **private** (no public objects)  
- CloudFront uses **OAC** to fetch objects securely from S3  
- **HTTPS enforced** (ACM + CloudFront, TLS v1.2 minimum)  
- **Least-privilege IAM** for deployment users/roles  
- **Versioning** enabled on S3 for rollback protection

---

## 📦 Commands

```bash
# Deploy infrastructure
terraform init
terraform apply

# Upload site + invalidate CloudFront (helper script)
./scripts/local_deploy.sh
```

---

## 🖼️ Architecture Diagram

![Architecture Diagram](./diagram.png)

---

## 🪄 Future Plans

- CI/CD with GitHub Actions (Terraform → S3 sync → CloudFront invalidation)  
- CloudFront Function for security headers (HSTS, CSP)  
- Optional WAF for additional hardening

---

## 👋 About Me

I’m **Mitch Adams**. I’m breaking into **cloud and cybersecurity** and building projects that prove I can ship real things in AWS.  
Long-term, I’m aiming for **Cloud Security Engineer** — this project is one step on that path.

**Connect:**  
[LinkedIn](https://www.linkedin.com/in/your-link) • [GitHub](https://github.com/mitchel-adams) • [Portfolio](https://your-portfolio-domain)

---

## 🧰 Quick Summary

- ✅ Terraform-first deployment (reproducible IaC)  
- ✅ Private S3 + CloudFront (OAC) + HTTPS via ACM  
- ✅ DNS with Route 53  
- ✅ Real, working proof of cloud skills
