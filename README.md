<p>
  <img src="assets/header.svg" width="100%" alt="Ahmed Khaled. Cloud security and incident response. Computer Engineering, Alamein International University" />
</p>

<p align="center">
  <a href="https://ahmed-khaled-portfolio-tau.vercel.app"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/ahmed-khaled-aiu"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://ieeexplore.ieee.org/document/11765938"><b>IEEE paper</b></a>
</p>

I build cloud detection and incident-response tooling, and I work on applied cryptography. Computer Engineering undergraduate (2023–2028) and graduate of the DEPI Secure Cloud Computing track (December 2026).

## CloudShield: automated incident response on AWS

<a href="https://github.com/ahklsfg/Cloud-Shield01">
  <img src="assets/cloudshield-flow.svg" width="100%" alt="GuardDuty finding goes through EventBridge and a Step Functions router to a fail-closed safety guard, then to one of five playbooks: EC2 isolation, IAM key revocation, S3 exposure, ECS task containment or WAF IP block" />
</a>

DEPI capstone by a team of three. **I own the SOAR, detection and forensics code.** Pull requests also run through six security gates: secrets, SAST, SCA, IaC, container image and DAST.

**Status:** tested against emulated AWS (moto) and mocked Terraform providers. Not yet deployed to a live account, so there is no time-to-contain figure yet.

**[Read the code and architecture →](https://github.com/ahklsfg/Cloud-Shield01)**

## Security projects

| Project | What it shows |
| :--- | :--- |
| **[WPA2 Handshake Audit Lab](https://github.com/ahklsfg/wpa2-handshake-audit-lab)** | Authorized 4-way handshake capture and offline passphrase audit, with my own tools to summarise and anonymise captures |
| **[Pure-Python Cryptography](https://github.com/ahklsfg/pure-python-cryptography)** | AES-128, SHA-256, HMAC and RSA-2048 from scratch, with 167 tests including NIST and RFC vectors (team project) |
| **[Team Model Locker](https://github.com/ahklsfg/team-model-locker)** | VPC-isolated EC2, S3 and EBS with IAM instance roles. I worked on the runs data model and API (team of six) |
| **[ESXi + DNS Homelab](https://github.com/ahklsfg/esxi-dns-homelab)** | Isolated ESXi network with authoritative BIND9 DNS on Kali |
| **[Campus Network Design](https://github.com/ahklsfg/Network_design_project)** | Four buildings with OSPF, BGP redistribution, extended ACLs and VLANs (Packet Tracer) |

## Embedded and full-stack projects

| Project | What it shows |
| :--- | :--- |
| **[Autonomous Maze Robot](https://github.com/ahklsfg/avr-maze-solving-robot)** | Bare-metal AVR C with LSRB wall-following, hardware-timer PWM and three ultrasonic sensors |
| **[PC Builder Platform](https://github.com/ahklsfg/pc-builder-platform)** ([live](https://pc-pal-wiz.vercel.app)) | React and TypeScript front end, Node.js and MongoDB API, JWT auth and a compatibility engine (team project) |

<details>
<summary><b>Algorithms and data projects</b></summary>
<br>

| Project | What it does |
| :--- | :--- |
| **[Healthcare Clustering](https://health-care21.streamlit.app)** | K-Means and GMM on a CKD dataset (0.855 purity) with UMAP and t-SNE projections |
| **[Cairo Pathfinding Visualizer](https://github.com/ahklsfg/cairo-pathfinding-visualizer)** | Spring 2026 team coursework: five shortest-path algorithms in Java and an animated web app, with every result checked on all 600 routes |

</details>

## Research and competitions

- First author, [Hardware-Efficient 4D Chaos Cipher for Secure Image Transmission in Resource-Constrained Environments](https://ieeexplore.ieee.org/document/11765938). Published on IEEE Xplore and presented at **ITC-Egypt 2026**
- 2nd place, Alamein Next City AI Hackathon (CityPulse)
- Competitor, RoboRAVE Egypt 2026

## Toolbox

<p>
  <img src="assets/stack.svg" width="100%" alt="AWS, Terraform, Docker, Linux, Kali Linux, Python, GitHub Actions, Cisco, C, Git" />
</p>

| Area | Tools and topics |
| :--- | :--- |
| **Security** | Incident response, malware analysis, reverse engineering, OWASP Top 10, SSDLC |
| **Cloud** | AWS (IAM, VPC, GuardDuty, CloudTrail, WAF, Inspector), Terraform, Docker, GitHub Actions |
| **Networking** | OSPF, BGP redistribution, inter-VLAN routing, firewalls and ACLs, network hardening |
| **Embedded** | Bare-metal AVR C, ATmega2560, ESP32, timers and PWM, UART/I2C/SPI |
| **Software** | Python, C++, Java, TypeScript, React, Node.js, Express, MongoDB, REST APIs |

## Certifications

- **AWS Academy Graduate:** Cloud Architecting, Cloud Security Foundations, Cloud Foundations (Aug 2026)
- **ITI Mahara-Tech:** Certified Malware Analyst, Certified Cyber Security Engineer (Sep 2026), Cybersecurity For Beginners

<details>
<summary><b>Other certificates and memberships</b></summary>
<br>

- **University of Colorado Boulder:** Data Mining Foundations and Practice Specialization (Coursera)
- **IAENG:** Professional Member

</details>
