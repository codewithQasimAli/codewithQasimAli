<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&duration=3000&pause=1000&color=00D4FF&center=true&vCenter=true&width=750&lines=Hi+%F0%9F%91%8B+I'm+Qasim+Ali;DevOps+Engineer+%7C+DevSecOps+Specialist;AWS+%7C+Docker+%7C+Terraform+%7C+Kubernetes;Security-First+%7C+Infrastructure+%7C+Automation)](https://git.io/typing-svg)

**DevOps Engineer building production-grade infrastructure with security baked in from day one.**
Final-year BSCS @ SZABIST Karachi · AWS Certified · Google Cybersecurity Certified
Open to DevOps / DevSecOps roles in Karachi 🇵🇰 and remote opportunities in 🇩🇪 🇨🇦

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Qasim%20Ali-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/qasimali110)
[![GitHub](https://img.shields.io/badge/GitHub-codewithQasimAli-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/codewithQasimAli)
[![Email](https://img.shields.io/badge/Email-qasimalipirwani786@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:qasimalipirwani786@gmail.com)
[![Live](https://img.shields.io/badge/Live%20Project-SentryOps-00C851?style=for-the-badge&logo=amazon-aws&logoColor=white)](http://63.183.172.18)

</div>

---

## 🚀 Live Projects

### 🔐 SentryOps — DevSecOps Infrastructure Monitoring Platform

> Production-grade DevSecOps platform deployed on AWS EC2 Frankfurt with full infrastructure automation, automated security scanning on every commit, and real-time observability.

[![Live Dashboard](https://img.shields.io/badge/Live-63.183.172.18-00C851?style=for-the-badge&logo=amazon-aws&logoColor=white)](http://63.183.172.18)
[![CI/CD](https://github.com/codewithQasimAli/sentryops/actions/workflows/ci.yml/badge.svg)](https://github.com/codewithQasimAli/sentryops/actions)
[![GitHub](https://img.shields.io/badge/Repo-sentryops-181717?style=for-the-badge&logo=github)](https://github.com/codewithQasimAli/sentryops)

| Layer | Implementation |
|---|---|
| **Cloud** | AWS EC2 t3.micro · eu-central-1 Frankfurt · VPC + subnets + IGW + security groups |
| **IaC** | Terraform — entire AWS stack provisioned in a single command |
| **CI/CD** | GitHub Actions: flake8 → Bandit SAST → Docker build → Trivy CVE scan → smoke test |
| **Security** | Non-root Docker user (sentryuser) · least-privilege enforcement · security headers |
| **Proxy** | NGINX — 10 req/s rate limiting · X-Frame-Options · X-Content-Type-Options · server_tokens off |
| **Observability** | Prometheus scraping /metrics every 15s → auto-provisioned Grafana dashboards |
| **Registry** | Docker image published to GHCR · 30s auto-refresh dashboard |

**Real production bugs solved:** non-root Docker exit code 7 · Terraform region timeout (Bahrain → Frankfurt) · CI smoke test path mismatch · Grafana datasource schema error — all resolved independently.

---

### 🧠 ThreatForge — ML-Powered IoT Intrusion Detection System (FYP)

> The only mobile-first IoT IDS powered by an unsupervised ML autoencoder ensemble — hardware-validated against real TP-Link Tapo C200 cameras including Mirai botnet simulation.

[![Backend](https://img.shields.io/badge/Repo-ThreatForge--Backend-181717?style=for-the-badge&logo=github)](https://github.com/codewithQasimAli/Threat-Forge-Backend)
[![Frontend](https://img.shields.io/badge/Repo-ThreatForge--Frontend-181717?style=for-the-badge&logo=github)](https://github.com/codewithQasimAli/Threat-Forge-Frontend)
[![Paper](https://img.shields.io/badge/Based%20on-Mirsky%20et%20al.%20NDSS%202018-blue?style=for-the-badge)](https://github.com/codewithQasimAli/Threat-Forge-Backend)

**Architecture — 4-Tier System:**

```
[React Native App] ←→ WebSocket/REST ←→ [FastAPI Backend] ←→ [KitNET IDS Engine] ←→ [PostgreSQL / NeonDB]
         ↑                                      ↑
   Mobile alerts                    Paramiko SSH → tcpdump → SFTP PCAP → Scapy → 52 features
   sub-50ms latency                 (Kali Linux on VMnet8 / eth1 hotspot)
```

**ML Engine — KitNET:**
- Ensemble of autoencoders (Mirsky et al. NDSS 2018) — **unsupervised, zero-day capable**
- Trained on **~530,000 BENIGN flows** from CICIDS2017 Monday traffic
- **52 CICIDS2017 features** per flow extracted via custom 508-line Scapy parser
- Detection threshold: **0.000007 RMSE** (empirically calibrated, academically defended)
- Severity mapping: RMSE > 0.001 = Critical · > 0.0001 = High · > 0.00001 = Medium · else Low

**Key Results:**
- 🚨 **903 total alerts** in production DB · 200 Critical DDoS + 200 Medium PortScan per run
- ⚡ **< 50ms WebSocket latency** alert delivery to mobile (LAN)
- 📡 **218 network flows** (209 benign CICIDS2017 + 9+ attack flows)

**Hardware Validation:**
- **2× TP-Link Tapo C200** smart cameras on Windows Mobile Hotspot (192.168.137.x)
- **Attack 1:** hping3 SYN flood on RTSP port 554 → Critical DDoS alert
- **Attack 2:** Mirai HTTP brute-force on HTTP port 8800 → Critical/High alert
- KitNET classified both as distinct threat patterns from normal RTSP/cloud-sync/UPnP baseline

**Backend — FastAPI:**
- 15+ REST endpoints · JWT auth · bcrypt · OTP email verification
- WebSocket real-time broadcast to all connected mobile clients
- PostgreSQL on NeonDB — Users, Devices, Alerts, NetworkLogs, SimulationRuns, NotificationPrefs
- PDF + CSV alert export via reportlab

**7 Real Production Bugs Solved:**

| Bug | Root Cause | Fix |
|---|---|---|
| GNS3 capture API → 24 bytes (empty PCAP) | VyOS routing broken; no traffic crossing subnet | Replaced with Paramiko SSH + tcpdump directly on Kali NIC |
| Stale PCAP (old data every run) | `/tmp/capture.pcap` owned by system `tcpdump` user, not `kali` | Changed path to `/home/kali/capture.pcap` |
| tcpdump stopped after 1-2 seconds | Paramiko channel assigned to local variable — GC destroyed it mid-capture | Stored as `self._tcpdump_channel` (instance variable) |
| hping3/nmap produced no packets | Raw socket ops require root; no sudo in SSH command | Prefixed all Kali commands with `echo 'kali' \| sudo -S` |
| APK build failure on Windows | Project path exceeded Windows 260-char MAX_PATH limit | Moved project to `C:\TF\` (short path) |
| Release APK network errors | Android 9+ blocks cleartext HTTP in release builds | Added `android:usesCleartextTraffic="true"` in AndroidManifest.xml |
| KitNET NumPy shape mismatch | Partial flows producing < 52 features | Added shape guard — skip flows not exactly `(52,)` |

---

## 🛠️ Tech Stack

**Cloud & Infrastructure**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=FF9900)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

**Containers & Orchestration**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)

**CI/CD & Security**

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Bandit](https://img.shields.io/badge/Bandit_SAST-000000?style=for-the-badge&logo=python&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy_CVE-1904DA?style=for-the-badge&logo=aqua&logoColor=white)

**Monitoring & Observability**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white)
![ELK](https://img.shields.io/badge/ELK_Stack-005571?style=for-the-badge&logo=elastic&logoColor=white)

**Languages & Frameworks**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

**Networking & Security**

![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kali-linux&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-000000?style=for-the-badge&logo=nmap&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=for-the-badge&logo=metasploit&logoColor=white)

---

## 📊 GitHub Stats

<div align="center">

<img height="170em" src="https://github-readme-stats.vercel.app/api?username=codewithQasimAli&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true&hide_border=true"/>
<img height="170em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=codewithQasimAli&layout=compact&langs_count=8&theme=tokyonight&hide_border=true"/>

</div>

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=codewithQasimAli&theme=tokyonight&hide_border=true)](https://git.io/streak-stats)

</div>

---

## 🏆 Certifications

[![AWS DevOps](https://img.shields.io/badge/AWS_Cloud_Engineering_%26_DevOps_Specialization-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://coursera.org/verify/specialization/XZY3H1ANB5K2)
[![AWS Academy](https://img.shields.io/badge/AWS_Academy_Cloud_Foundations-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=FF9900)](https://www.credly.com/go/uEuURZF4)
[![Google Cybersecurity](https://img.shields.io/badge/Google_Cybersecurity_Professional-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://coursera.org/verify/professional-cert/3R5D2MKTJBVA)
[![Google Analytics](https://img.shields.io/badge/Google_Advanced_Data_Analytics-34A853?style=for-the-badge&logo=google&logoColor=white)](https://coursera.org/verify/professional-cert/I6IBC4MT4PW6)

---

## 🎓 Background

- 🏛️ **BSCS** — SZABIST Karachi (Expected Jun 2026) | CGPA: 3.58 / 4.0 | Last Semester: **4.0 / 4.0**
- 🔐 **Cybersecurity Intern** — Arch Technologies (Jun–Aug 2025) | Scapy packet analysis · ML fraud detection · security tooling
- 🏆 **Hackathon Co-Lead** — ZABEFEST 2025 | 50+ competing teams
- 🥇 **National Cybersecurity Competition** — 7th place, Ignite NTF (25 universities)

---

<div align="center">

*Security is not a feature — it's the foundation.*

![Profile Views](https://komarev.com/ghpvc/?username=codewithQasimAli&color=00D4FF&style=for-the-badge)

</div>
