# NMAP-lessons
This module helps to learn about the nmap tools.
# 🔍 Nmap Network Scanner

**A Beginner-Friendly Network Reconnaissance Project Using Kali Linux**

Welcome to my Nmap Network Scanner repository! This project documents my practical learning journey with Nmap, a powerful network scanning and security auditing tool.

## 🎯 Project Objectives

- Understand network scanning and reconnaissance.
- Identify active hosts on a network.
- Discover open ports.
- Detect running services and versions.
- Understand basic network security.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| Nmap | Network scanning |
| Terminal | Command execution |
| GitHub | Project documentation |

## 📥 Installation

```bash
sudo apt update
sudo apt install nmap
```

Check the installed version:

```bash
nmap --version
```

## 💻 Basic Nmap Commands

**1. Scan a target**

```bash
nmap 192.168.1.1
```

**2. Scan specific ports**

```bash
nmap -p 80,443 192.168.1.1
```

**3. Detect service versions**

```bash
nmap -sV 192.168.1.1
```

**4. Discover active hosts**

```bash
nmap -sn 192.168.1.0/24
```

**5. Save scan results**

```bash
nmap -oN scan_results.txt 192.168.1.1
```

## 🧪 Practical Learning

Topics covered:

- Host discovery
- Port scanning
- Service detection
- Network reconnaissance
- Scan result analysis

