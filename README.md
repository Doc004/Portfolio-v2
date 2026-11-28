# Ramazon Dzhuraev — Security Engineering Portfolio

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-ready-222222?style=flat-square&logo=github)

**Information Security Engineer | Network Security | SOC & SIEM | Infrastructure**

Dushanbe, Tajikistan · Open to on-site and remote opportunities

[English](#about-me) · [Русский](#о-себе) · [CV / Резюме](#curriculum-vitae) · [Deployment](#deployment-on-github-pages)

## About me

I am an information security engineer with professional experience in enterprise banking IT infrastructure, network security, SOC engineering, and DevOps. My work focuses on securing networks, deploying and integrating security monitoring platforms, automating incident response, and maintaining reliable infrastructure.

## Technical expertise

| Domain | Technologies |
| --- | --- |
| Network Security | Cisco Secure Firewall (FMC/FTD), NGFW, Snort, IPS, Security Intelligence, NAT, Site-to-Site VPN, BunkerWeb WAF |
| SOC / SIEM / SOAR | Wazuh, Shuffle, TheHive, Cortex, MISP, ELK Stack |
| Networking | Cisco IOS/IOS XE, Catalyst 9300/2960-X, OSPF, BGP, VLAN, VRF, DMVPN, IP SLA, NetFlow/IPFIX |
| Infrastructure | Linux (Ubuntu), Windows Server, VMware ESXi, Docker, Docker Compose, Kubernetes |
| High Availability | PostgreSQL, Patroni, etcd, HAProxy, Keepalived |
| Monitoring & Automation | Prometheus, Grafana, Zabbix, Bash, cron, Git, GitLab CI/CD |
| Security Operations | Incident investigation, vulnerability analysis, MFA, security awareness, PCI DSS-related technical tasks |

## Selected projects

| Project | Contribution |
| --- | --- |
| Cisco NGFW migration | Firewall policy migration, access control, network segmentation and troubleshooting. |
| SOC & SIEM infrastructure | Deployment of a clustered Wazuh SIEM, log collection, security monitoring and Grafana dashboards. |
| Incident response automation | Shuffle workflows for processing SIEM alerts, creating cases in TheHive and notifying security staff; integration of threat intelligence tools. |
| PostgreSQL high availability | Configuration of Patroni, etcd and HAProxy; failover testing. |
| Web application protection | Deployment and configuration of BunkerWeb WAF, reverse proxies and load balancing. |
| Production Kubernetes | Deployment and operation of containerized services, ingress, persistent volumes, secrets and monitoring. |

Additional experience includes mentoring interns and delivering cybersecurity awareness training to employees.

## About this website

This repository contains my bilingual professional portfolio, built with HTML, CSS and vanilla JavaScript.

- Responsive layout for desktop, tablet and mobile devices.
- Russian and English language switching.
- Professional experience, technical skills and project descriptions.
- Five specialized CVs in two languages, available as PDF downloads.
- Static architecture: no backend, database, build step or package installation required.

## Curriculum vitae

| Specialization | Russian | English |
| --- | --- | --- |
| Information Security Engineer | [PDF](cv/CV_Information_Security_RU.pdf) | [PDF](cv/CV_Information_Security_EN.pdf) |
| Network Security Engineer | [PDF](cv/CV_Network_Security_RU.pdf) | [PDF](cv/CV_Network_Security_EN.pdf) |
| SOC / SIEM Engineer | [PDF](cv/CV_SOC_SIEM_RU.pdf) | [PDF](cv/CV_SOC_SIEM_EN.pdf) |
| Network Engineer | [PDF](cv/CV_Network_RU.pdf) | [PDF](cv/CV_Network_EN.pdf) |
| DevOps / Infrastructure Engineer | [PDF](cv/CV_DevOps_Infrastructure_RU.pdf) | [PDF](cv/CV_DevOps_Infrastructure_EN.pdf) |

## Repository structure

```text
.
├── index.html      # Portfolio, embedded CSS, JavaScript and PDF downloads
├── README.md       # Project documentation
└── cv/             # 10 PDF resumes for direct downloads
```

## Local usage

Open `index.html` directly in your browser, or run a local HTTP server from the repository root:

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000>.

## Deployment on GitHub Pages

1. Upload `index.html`, `README.md` and the `cv/` directory to your repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder (or the branch containing the site).
5. Save the settings. After deployment, GitHub will display the public website URL in the Pages settings.

No GitHub Actions workflow is required for this branch-based static deployment.

## О себе

Инженер информационной безопасности из Душанбе с опытом работы в корпоративной банковской инфраструктуре. Основные направления — сетевая безопасность, Cisco NGFW, построение SOC, SIEM/SOAR, расследование инцидентов и автоматизация инфраструктуры.

Имею практический опыт работы с Linux, Kubernetes, VMware ESXi, мониторингом и отказоустойчивыми системами. Рассматриваю офисный и удалённый форматы работы.

**Образование:** Технологический университет Таджикистана, специальность «Компьютерная система банков» (2022–2026).

**Профессиональное обучение:** Cisco Secure Firewall, Green Train Center (2025), сертификат о прохождении курса.

Сайт содержит портфолио реализованных проектов и пять специализированных резюме на русском и английском языках. Для локального запуска достаточно открыть `index.html` в браузере.

## Contact / Контакты

- Email: [ramazond14@gmail.com](mailto:ramazond14@gmail.com)
- Telegram: [@dzhuraev_11](https://t.me/dzhuraev_11)

---

© 2026 Ramazon Dzhuraev. Professional portfolio. Project descriptions are intended for professional presentation; illustrative diagrams do not represent actual internal network topology.
