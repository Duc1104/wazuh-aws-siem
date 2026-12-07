# Wazuh SIEM on AWS — Network Security Monitoring Lab

Hệ thống giám sát an ninh mạng dựa trên phân tích log tập trung trên nền tảng AWS, sử dụng Wazuh SIEM.

## Tổng quan

Lab triển khai hệ thống SIEM (Security Information and Event Management) trên AWS EC2, tích hợp thu thập log từ nhiều nguồn và phát hiện các mối đe dọa an ninh mạng theo thời gian thực.

### Kiến trúc hệ thống

| Thành phần | Mô tả |
|---|---|
| **Wazuh Server** | EC2 instance chạy Wazuh Manager + Indexer + Dashboard (Public Subnet) |
| **Victim/Endpoint** | EC2 instance cài Wazuh Agent, mục tiêu tấn công (Private Subnet) |
| **Attacker** | EC2 instance chạy các công cụ dò quét và khai thác (Public Subnet) |
| **AWS Services** | CloudTrail, GuardDuty, VPC Flow Logs → S3 Bucket → Wazuh |

### Sơ đồ kiến trúc

![Mô hình triển khai trên AWS](diagrams/aws-architecture.png)

![Luồng dữ liệu hệ thống](diagrams/data-flow.png)

![Quy trình phát hiện và xử lý sự cố](diagrams/incident-response-flowchart.png)

## Cấu trúc thư mục

```
├── wazuh-rules/
│   ├── local_rules.xml           # Custom rules cho endpoint (TC-01 → TC-07)
│   └── aws_cloudtrail_rules.xml  # Custom rules cho AWS CloudTrail (TC-08 → TC-09)
├── diagrams/
│   ├── aws-architecture.png
│   ├── data-flow.png
│   ├── incident-response-flowchart.png
│   └── incident-response-flowchart.drawio
├── screenshots/                   # Ảnh minh chứng kết quả kiểm thử
│   ├── TC01-*.png                 # SSH Brute-force
│   ├── TC02-*.png                 # Port Scan
│   ├── TC03-*.png                 # Web Scanning / SQL Injection
│   ├── TC08-*.png                 # AWS Root Login
│   ├── TC09-*.png                 # IAM Privilege Escalation
│   └── ...
└── README.md
```

## Custom Detection Rules

### Local Rules (Endpoint)

| Rule ID | Test Case | Mô tả | MITRE ATT&CK |
|---|---|---|---|
| 100001–100003 | TC-01 | SSH Brute Force Detection | T1110.001 |
| 100010–100012 | TC-02 | Port Scan Detection | T1595.001 |
| 100020–100024 | TC-03 | Web Attack / SQL Injection | T1190, T1595.002 |
| 100030–100033 | TC-04 | File Integrity Monitoring (FIM) | T1546, T1222, T1565.001 |
| 100040–100043 | TC-05 | Sudo Privilege Escalation | T1548.003 |
| 100050–100051 | TC-06 | Reverse Shell Detection | T1059.004 |
| 100060–100062 | TC-07 | Log Tampering Detection | T1070.002 |

### AWS CloudTrail Rules

| Rule ID | Test Case | Mô tả | MITRE ATT&CK |
|---|---|---|---|
| 100015 | TC-08 | Root Account Login | T1078.004 |
| 100016–100018 | TC-09 | IAM Privilege Escalation | T1098.001 |
| 100013 | TC-09d | IAM Policy Deleted/Detached | T1070 |
| 100014 | TC-09e | MFA Disabled | T1556 |

## Hướng dẫn sử dụng

### 1. Triển khai Wazuh trên AWS

Cài đặt Wazuh all-in-one trên EC2 instance (Ubuntu):

```bash
curl -sO https://packages.wazuh.com/4.9/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

### 2. Cài đặt Wazuh Agent trên Victim

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && chmod 644 /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | tee -a /etc/apt/sources.list.d/wazuh.list
apt-get update && apt-get install wazuh-agent
```

### 3. Áp dụng Custom Rules

Copy file `local_rules.xml` vào Wazuh Server:

```bash
sudo cp wazuh-rules/local_rules.xml /var/ossec/etc/rules/local_rules.xml
sudo cp wazuh-rules/aws_cloudtrail_rules.xml /var/ossec/etc/rules/aws_cloudtrail_rules.xml
sudo systemctl restart wazuh-manager
```

### 4. Tích hợp AWS Services

Cấu hình trong `/var/ossec/etc/ossec.conf` trên Wazuh Server để thu thập log từ:
- **CloudTrail** → S3 Bucket
- **GuardDuty** → S3 Bucket  
- **VPC Flow Logs** → S3 Bucket

## Kết quả kiểm thử

### Wazuh Security Dashboard

![Wazuh Security Event Dashboard](screenshots/wazuh-security-dashboard.png)

### TC-01: Phát hiện Brute-force SSH

Mô phỏng tấn công brute-force SSH bằng Hydra từ máy Attacker → Victim. Wazuh kích hoạt Rule 100001 (level 8).

| | |
|---|---|
| ![Hydra brute-force](screenshots/TC01-ssh-bruteforce-hydra.png) | ![Wazuh alerts](screenshots/TC01-wazuh-alerts.png) |

<details>
<summary>Chi tiết cảnh báo</summary>

![Alert details](screenshots/TC01-alert-details.png)
</details>

### TC-02: Phát hiện quét cổng (Port Scan)

Sử dụng Nmap quét cổng, UFW ghi nhận và Wazuh kích hoạt Rule 100010 — MITRE T1595.001.

| | |
|---|---|
| ![Port scan alerts](screenshots/TC02-portscan-alerts.png) | ![Port scan details](screenshots/TC02-portscan-details.png) |

### TC-03: Phát hiện Web Scanning & SQL Injection

Quét web bằng sqlmap và tấn công SQL Injection bằng curl. Wazuh kích hoạt Rule 100021 (web scanner) và 100023 (SQLi payload).

| | |
|---|---|
| ![sqlmap scan](screenshots/TC03-sqlmap-scan.png) | ![Web & SQLi alerts](screenshots/TC03-web-sqli-alerts.png) |

<details>
<summary>Chi tiết tấn công SQL Injection</summary>

| | |
|---|---|
| ![curl SQLi](screenshots/TC03-sqli-curl-attack.png) | ![SQLi detection](screenshots/TC03-sqli-detection.png) |
</details>

### TC-08: Phát hiện đăng nhập Root trên AWS

Đăng nhập AWS Console bằng tài khoản Root → CloudTrail ghi log → Wazuh kích hoạt Rule 100205 (level 15) — MITRE T1078.004.

| | |
|---|---|
| ![CloudTrail events](screenshots/TC08-cloudtrail-events.png) | ![Root login alert](screenshots/TC08-root-login-alert.png) |

<details>
<summary>Chi tiết cảnh báo</summary>

![Root login details](screenshots/TC08-root-login-details.png)
</details>

### TC-09: Phát hiện leo thang đặc quyền IAM

Gán AdministratorAccess cho IAM user bằng AWS CLI → Wazuh kích hoạt Rule 100207 (level 15) — MITRE T1098.001.

| | |
|---|---|
| ![IAM attack](screenshots/TC09-iam-attack-command.png) | ![Admin policy alert](screenshots/TC09-admin-policy-alert.png) |

<details>
<summary>Chi tiết MITRE ATT&CK mapping</summary>

![MITRE mapping](screenshots/TC09-mitre-mapping-details.png)
</details>

### Tổng hợp kết quả

![Bảng kết quả kiểm thử](screenshots/test-results-summary.png)

## Công nghệ sử dụng

- **Wazuh 4.x** — SIEM / XDR platform
- **AWS EC2** — Compute instances
- **AWS CloudTrail** — API activity logging
- **AWS GuardDuty** — Threat detection
- **AWS VPC Flow Logs** — Network traffic logging
- **Amazon S3** — Log storage

## Tác giả

**Hà Văn Đức** — Sinh viên ngành An toàn Thông tin, Trường ĐH CNTT&TT Thái Nguyên (ICTU)
