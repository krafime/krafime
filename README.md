<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:0d1117,50:161b22,100:1f2937&height=165&section=header&text=Muhammad%20Rafi%20Irfansyah&fontSize=34&fontColor=f0f6fc&animation=fadeIn&fontAlignY=43&desc=System%20Engineer%20%E2%80%A2%20Backend%20Software%20Engineer%20%E2%80%A2%20AWS%20EKS%20%2F%20Spring%20Boot%20%2F%20Rust&descAlignY=68&descSize=14" alt="Muhammad Rafi Irfansyah — System Engineer & Backend Software Engineer" width="100%" />

<p align="center">
  <a href="https://www.linkedin.com/in/irfnsyhh/">
    <img src="https://img.shields.io/badge/LinkedIn-irfnsyhh-0A66C2?style=for-the-badge&labelColor=161B22" alt="LinkedIn" />
  </a>
  <a href="https://muhammad-rafi-irfansyah.my.canva.site/">
    <img src="https://img.shields.io/badge/Portfolio-Visit_Site-00C4CC?style=for-the-badge&labelColor=161B22" alt="Portfolio" />
  </a>
  <a href="mailto:mrafiirfansyah16@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=161B22" alt="Email" />
  </a>
  <a href="https://github.com/krafime?tab=followers">
    <img src="https://img.shields.io/github/followers/krafime?label=Followers&style=for-the-badge&color=2F81F7&logo=github&logoColor=white&labelColor=161B22" alt="GitHub Followers" />
  </a>
</p>

</div>

---

<table>
<tr>
<td width="56%" valign="top">

### Profile

**System Engineer** with a **Java Spring Boot** backend background at **PT DAnS Multi Pro**, operating production workloads across enterprise telco platforms.

My day-to-day scope spans **AWS EKS / Kubernetes** operations, CI/CD release orchestration, SSL/TLS & Ingress lifecycle, **PostgreSQL / Oracle** maintenance, **Splunk** diagnostics, and **L2 incident response**. Prior to moving into operations, I built RESTful microservices and led Java 8 to Java 21 migrations. Outside work, I build self-hosted infrastructure, Linux security tooling, and quantitative engines in **Rust** and **Python**.

- **Education:** B.Sc. in Informatics, **Telkom University** *(Cum Laude, GPA 3.71/4.00)*
- **Location:** Karawang, West Java, Indonesia
- **Languages:** Indonesian *(Native)* • English *(Intermediate)*

</td>
<td width="44%" valign="top">

### Engineering Snapshot

~~~yaml
role: System Engineer | Backend Engineer
company: PT DAnS Multi Pro

production_ops:
  cloud: AWS (EKS, ALB, CloudFront, S3, ECR)
  cicd:  Jenkins, GitLab CI/CD, CodeCommit
  obs:   Splunk Enterprise, L2 Incident Ops
  gov:   MOP/CRQ Releases, SLO (SR>99%, RT<2s)

backend_and_data:
  stack: Java (8/21/25), Spring Boot, REST API
  async: RabbitMQ, Redis Valkey
  db:    PostgreSQL, Oracle, SQL Housekeeping

systems_lab:
  - Rust (Quantitative & Media Protocols)
  - Python (Linux Security & Automation)
  - Kotlin & Flutter (Mobile)
~~~

</td>
</tr>
</table>

---

## Architecture & Production Scope

~~~mermaid
flowchart LR
    subgraph Delivery["CI/CD & Release"]
        GIT["CodeCommit / GitLab"] --> CI["Jenkins & GitLab CI/CD"]
        CI --> ECR["AWS ECR & S3 Artifacts"]
    end

    subgraph Edge["Edge & Ingress"]
        CF["CloudFront"] --> ALB["AWS ALB (SSL/TLS)"]
    end

    subgraph Runtime["AWS EKS / Kubernetes"]
        API["Spring Boot Microservices<br/>(Java 21/25 • HPA)"]
        CACHE["Redis Valkey"]
        MQ[["RabbitMQ"]]
        DB[("PostgreSQL & Oracle")]
        API --> CACHE
        API --> MQ
        API --> DB
    end

    subgraph Ops["Observability & L2 Ops"]
        OBS["Splunk • Health Checks • MOP/CRQ"]
    end

    ECR -.-> API
    ALB --> API
    API -.-> OBS
~~~

## Tech Stack

<div align="center">
  <p>
    <strong>Cloud, Infrastructure &amp; CI/CD</strong><br/><br/>
    <img src="https://skillicons.dev/icons?i=aws,kubernetes,docker,linux,jenkins,gitlab,bash,git&perline=8" alt="Cloud and Infrastructure Stack" />
  </p>
  <p>
    <strong>Backend, Data &amp; Systems</strong><br/><br/>
    <img src="https://skillicons.dev/icons?i=java,spring,postgres,redis,rabbitmq,rust,python,kotlin,flutter&perline=9" alt="Backend, Data and Systems Stack" />
  </p>
</div>

| Domain | Technologies & Practices |
| :--- | :--- |
| **Infrastructure & Cloud** | AWS (`EKS`, `ALB`, `CloudFront`, `S3`, `ECR`, `CodeCommit`), Kubernetes (`HPA`, `Ingress`, `ConfigMap`), Linux, SSL/TLS |
| **CI/CD & Observability** | Jenkins, GitLab CI/CD, Splunk Enterprise, Shell Scripting, Postman, WinSCP |
| **Backend & Messaging** | Java (`8 / 21 / 25`), Spring Boot, RESTful APIs, Microservices, RabbitMQ, Redis Valkey |
| **Databases** | PostgreSQL, Oracle, SQL (FK-safe housekeeping scripts, prod backups, `HikariPool` / outage escalation) |
| **Operations & Quality** | MOP/CRQ Release Management, L2 Standby, SonarQube, Pentest Remediation, IntelliJ IDEA, DBeaver |
| **Systems & Mobile** | Rust, Python, Kotlin (Android), Flutter / Dart, Docker |

---

## Experience & Impact

### PT DAnS Multi Pro

**System Engineer** · *Oct 2026 – Present*
- Managed production releases via **AWS CodeCommit, Jenkins, and GitLab CI/CD** across enterprise telco platforms, coordinating rollouts of up to **12 backend services and 3 frontend apps** (including Spring Boot 4 / JDK 25 upgrades and mobile force updates with Redis Valkey cache invalidation).
- Operated **AWS EKS / Kubernetes** workloads: HPA scaling, ConfigMap updates, NFT environment provisioning, S3 artifact pipelines, ECR management, and `CrashLoopBackOff` root-cause resolution (RabbitMQ misconfigurations).
- Renewed production **SSL/TLS certificates** on public/private AWS ALBs via Ingress updates, coordinated CloudFront bindings, and verified HTTPS listeners and post-release health (**SR > 99%, RT < 2s**).
- Authored a routine **PostgreSQL housekeeping SQL script and L1 SOP** for a **25-table** database with safe foreign-key deletion order and dry-run rollback defaults; handled production backups, batch cleanups, DB cutovers, and Oracle outage escalations (`ORA-00257` / `HikariPool`).
- Led **L2 incident investigation** (Shift 3 standby) via Splunk, RabbitMQ dashboards, bastion checks, and in-pod diagnostics; authored MOP/CRQ release plans and coordinated DBA reviews.

**Backend Software Engineer** · *Nov 2025 – Oct 2026*
- Enhanced **20+ RESTful APIs** and **6 enterprise microservices** supporting multi-channel prepaid SIM registration workflows.
- Migrated legacy microservices from **Java 8 to Java 21**, resolving dependency conflicts and validating readiness through regression tests.
- Integrated enterprise CRM, biometric/eKYC (**Face Recognition & Liveness**), and subscriber eligibility/identity validation APIs.
- Remediated internal & external **pentest findings**, increased **SonarQube** unit test coverage, and supported SIT/UAT/NFT releases.

<table>
<tr>
<td width="50%" valign="top">

**Flutter Mobile Development Intern (HRMS)**  
*PT Rasa Aksata Nusantara (Duluin) · Apr 2025 – Jul 2025*
- Built cross-platform HRMS apps (Android, iOS, Web) using **Flutter**, **Dio** REST integration, and MVC in an Agile Scrum team.
- Implemented **Face Detection**, **Fake GPS detection**, PDF Viewer, Skeleton Loader, and Infinite Scroll.

</td>
<td width="50%" valign="top">

**System Integration Engineer Intern**  
*Perumda Tirtawening Kota Bandung (PDAM) · Aug 2023 – Nov 2023*
- Built an Android field reporting app with **GPS attendance validation** and designed end-to-end reporting workflows.
- Created an interactive **Looker** dashboard for regional monitoring and embedded it in the mobile app via WebView.

</td>
</tr>
</table>

---

## Featured Projects

### Recent Systems & Infrastructure Engineering *(Private / Self-Hosted)*

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| **IDXBrief** | `Rust` `Python` `SVG` | Quantitative IDX market analysis & brief engine ported from Python to Rust, featuring FHS-GJR Monte Carlo probability modeling, native SVG chart rendering, and shadow-validated numerical parity. |
| **Server Security Monitor** | `Python` `SQLite` `systemd` | Read-only Linux host & reverse-proxy security daemon with SSH/Fail2ban brute-force & distributed-spray correlation, privilege/Docker/firewall exposure audits, web anomaly detection, SQLite incident history, and opt-in Telegram alerting. |
| **Home IP CCTV Platform & `v380decoder-rs`** | `Rust` `Python` `JS` `Docker` `FFmpeg` | Self-hosted multi-camera monitoring stack (live WebRTC/RTSP via custom `go2rtc`, PTZ control, rolling MP4 recording with storage quotas, timeline playback) paired with a standalone Rust V380 LAN decoder, RTSP relay, and HTTP control API. |

### Public Repositories

<table>
<tr>
<td width="50%" valign="top">

#### Backend (Java & Spring Boot)
- **[ops — Online Payment System API](https://github.com/krafime/ops)**  
  Event-driven payment API (`Java 21`, `Spring Boot 3.5`, `PostgreSQL`, `Redis`, `JWT`) using **RabbitMQ** for async notifications with retry & dead-letter queue.
- **[ims — Inventory Management System](https://github.com/krafime/ims)**  
  Warehouse & stock management backend (`Java 21`, `Spring Boot 3.5`, `PostgreSQL`, JPA/Hibernate, transaction management).
- **[ams — Asset Management System](https://github.com/krafime/ams)**  
  Enterprise asset tracking API (`Java 21`, `Spring Boot 3.5`, `PostgreSQL`, `Redis`, `RabbitMQ`, OpenAPI/Swagger, JWT).

</td>
<td width="50%" valign="top">

#### Mobile (Flutter & Kotlin)
- **[CineNook_Flutter](https://github.com/krafime/CineNook_Flutter)**  
  Cross-platform movie discovery app with search, category browsing, and detail views (`Flutter`, `Dart`, `GetX`, `Firebase`, `TMDB API`).
- **[BukuKu](https://github.com/krafime/BukuKu)**  
  Bangkit 2023 Capstone book recommendation Android app built in a cross-functional team (`Kotlin`, `Firebase`, `REST API`).
- **[pdam_report](https://github.com/krafime/pdam_report)**  
  Android field survey & GPS-validated attendance reporting app built for PDAM Tirtawening (`Kotlin`, `Android`).

</td>
</tr>
</table>

<details>
<summary><b>Research, ML &amp; Additional Repositories</b></summary>
<br/>

| Type | Title / Repository | Details |
| :--- | :--- | :--- |
| **Journal Publication** | **Music Recommendation System Using Alternating Least Squares Method** | Published in *Indonesia Journal on Computing (Indo-JC)* · May 2024 |
| **Machine Learning** | **[BukuKu-Capstone](https://github.com/krafime/BukuKu-Capstone)** | Collaborative/ML recommendation modeling for the BukuKu Bangkit Capstone (`Python`, `Jupyter`) |
| **Ensemble Learning** | **[ML_Project-Base](https://github.com/krafime/ML_Project-Base)** | Comparative analysis & implementation of ensemble learning methods (`Python`) |
| **IoT & Signal** | **[IOT-Signal-and-Data-Filering](https://github.com/krafime/IOT-Signal-and-Data-Filering)** | IoT sensor signal processing and noise filtering pipelines (`Python`, `Jupyter`) |

</details>

---

## Certifications & Training

| Certification / Program | Issuer | Date |
| :--- | :--- | :--- |
| **Java Spring Boot Developer Bootcamp** | DAnS Academy | 10/2025 – 11/2025 |
| **Belajar Membuat Aplikasi Flutter untuk Pemula** | Dicoding Indonesia | 09/2024 |
| **IT Support Specialist** | Google | 07/2024 |
| **Bangkit 2023 Certification — Mobile Development** | Bangkit Academy (Google, GoTo, Traveloka) | 07/2023 |

---

## GitHub Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=krafime&theme=github_dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=krafime&theme=default" />
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=krafime&theme=github_dark" alt="GitHub Profile Summary" width="72%" />
  </picture>
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=krafime&theme=tokyonight&hide_border=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=krafime&theme=default&hide_border=true" />
    <img src="https://streak-stats.demolab.com?user=krafime&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
  </picture>
</div>
