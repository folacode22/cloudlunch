# 🌐 CloudLaunch – Semester 3, Month 1 Assessment

This repository contains artifacts for the CloudLaunch assessment:
- **Task 1:** S3 static website hosting + IAM with limited permissions
- **Task 2:** VPC network design (no EC2/NAT required)

> ⚠️ Note: Do **not** commit or share real credentials. Fill the placeholders below locally for submission, then remove them.

---

## 🚀 Task 1: Static Website Hosting (S3 + IAM)

### Buckets
- `cloudlaunch-ass-bucket` — public-read objects; hosts static site (see `site/`)
- `cloudlaunch-private-bucket` — private; IAM user can GetObject/PutObject only
- `cloudlaunch-visible-only-bucket` — private; IAM user can ListBucket only

### Public Website
- Enable **Static website hosting** on `cloudlaunch-site-bucket`
- Upload files from [`site/`](./site/)
- Attach bucket policy: [`policies/bucket-policy-site-public.json`](./policies/bucket-policy-site-public.json)

**S3 Website Endpoint:**  
`http://cloudlaunch-ass-bucket.s3-website-<region>.amazonaws.com`

**(Bonus) CloudFront URL:**  
`https://<your-distribution-id>.cloudfront.net`

### IAM User & Policies
Create `cloudlaunch-user` and attach:
- **S3 scoped policy:** [`policies/iam-s3-policy.json`](./policies/iam-s3-policy.json)
- **VPC read-only policy:** [`policies/iam-vpc-readonly-policy.json`](./policies/iam-vpc-readonly-policy.json)

> The S3 policy grants:
> - `ListBucket` on all three buckets
> - `GetObject` on `cloudlaunch-site-bucket/*`
> - `GetObject`,`PutObject` on `cloudlaunch-private-bucket/*`
> - **Explicit Deny** on `DeleteObject` anywhere

---

## 🛜 Task 2: VPC Design (No Compute)

- **VPC:** `cloudlaunch-vpc` — CIDR `10.0.0.0/16`
- **Subnets:**
  - Public: `10.0.1.0/24`
  - App (private): `10.0.2.0/24`
  - DB (private): `10.0.3.0/28`
- **Internet Gateway:** `cloudlaunch-igw` (attach to VPC)
- **Route Tables:**
  - `cloudlaunch-public-rt` → associate with Public subnet; route `0.0.0.0/0` → IGW
  - `cloudlaunch-app-rt` → associate with App subnet; **no** 0.0.0.0/0 route
  - `cloudlaunch-db-rt` → associate with DB subnet; **no** 0.0.0.0/0 route
- **Security Groups:**
  - `cloudlaunch-app-sg` → allow TCP 80 from `10.0.0.0/16`
  - `cloudlaunch-db-sg` → allow TCP 3306 **from App subnet CIDR only** (`10.0.2.0/24`)

---

## ✅ Submission Checklist (fill placeholders)

- **S3 Static Site URL:** `http://cloudlaunch-site-bucket.s3-website-<region>.amazonaws.com`
- **CloudFront URL (optional):** `https://<dist-id>.cloudfront.net`
- **IAM Policy JSON:** See `/policies`
- **AWS Console URL / Account ID / Account alias:** `<fill-here>`
- **User credentials for `cloudlaunch-user`:** `<username> / <TEMP-PASSWORD>` (force password reset on first login)

> Remember to enforce **Require password reset** on first sign-in for `cloudlaunch-user`.

---

## 🧪 Quick Test Commands (AWS CLI)

```bash
# List buckets (user should see all three)
aws s3 ls

# Try reading from site bucket (allowed)
aws s3 cp s3://cloudlaunch-site-bucket/index.html -

# Try writing to private bucket (allowed)
echo "test" | aws s3 cp - s3://cloudlaunch-private-bucket/health.txt

# Try deleting from private bucket (should be DENIED by explicit deny)
aws s3 rm s3://cloudlaunch-private-bucket/health.txt
```

---

## 🔒 Notes on Best Practices

- Keep private buckets **blocked from public access**.
- Use **explicit Deny** for destructive actions to guard against privilege escalation.
- Do not expose credentials in commits or screenshots. Use placeholders for submission.

---

## 📁 Repo Structure

```
cloudlaunch-assignment/
├── README.md
├── policies/
│   ├── bucket-policy-site-public.json
│   ├── iam-s3-policy.json
│   └── iam-vpc-readonly-policy.json
└── site/
    ├── index.html
    └── style.css
```
