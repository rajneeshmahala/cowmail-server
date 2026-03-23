# 📬 Mail Server (Mailcow-style) Docker Setup

This is a simplified Docker Compose setup for a mail server stack inspired by Mailcow.

---

## 🚀 Prerequisites

- Ubuntu 20.04+
- Docker installed
- Docker Compose installed
- Domain (e.g. mail.yourdomain.com)

---

## 📦 Setup Steps

### 1. Clone / Download
Download this project and extract it.

### 2. Edit Domain
Update in docker-compose.yml:
```
HOSTNAME: mail.yourdomain.com
```

### 3. Start Services
```
docker compose up -d
```

---

## 🌐 Access

- Web: http://your-server-ip
- SMTP: Port 25
- IMAP: Port 143 / 993

---

## ⚠️ Important (Production)

You MUST configure:

- SPF
- DKIM
- DMARC
- Reverse DNS (PTR)

---

## 🔐 Security

- Use firewall (UFW / Security Group)
- Enable SSL (Let's Encrypt recommended)

---

## 📊 Architecture

Internet → Firewall → Docker Mail Stack → Storage

---

## 🚀 Recommended (Real Setup)

For full production, use official Mailcow:
https://github.com/mailcow/mailcow-dockerized

---

## 👨‍💻 Author

DevOps Starter Kit
# cowmail-server
