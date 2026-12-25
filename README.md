<img width="2000" height="600" alt="image" src="https://github.com/user-attachments/assets/dfd0e704-b272-4a18-85c1-d0c175b2741d" /><p align="center"><img src="./banner.svg" width="100%" alt="Devna S. From a sensor reading to the screen you see it on."></p>

<p align="center">
<b>Electronics and Computer Engineering</b>, VIT Chennai &nbsp;·&nbsp; <b>Data Science and Applications</b>, IIT Madras
</p>

<p align="center">
<a href="https://www.linkedin.com/in/devna-s18092006/"><img src="https://img.shields.io/badge/LinkedIn-0b1020?style=for-the-badge" alt="LinkedIn"></a>
<a href="mailto:sdevna06@gmail.com"><img src="https://img.shields.io/badge/Email-1b1446?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

> ### 🏅 IEEE INDICON 2026
> **A Distributed Edge-Node Architecture for Multi-Parameter Machine Health Monitoring**<br>
> Corresponding author · presented at the conference · built around ESP32 nodes and ESP-NOW

## Selected work

### 01 &nbsp; [Sensors that talk without a middleman](https://github.com/sdevna06/IROH)
Readings travel peer to peer and appear on a live dashboard, with no central message broker.

```mermaid
flowchart LR
  A[Simulated sensors] -->|publish| B((Gossip mesh over QUIC)) -->|subscribe| C[Live dashboard]
```
`Rust` `Iroh` `Axum`

### 02 &nbsp; [A sweet shop that never oversells](https://github.com/sdevna06/A_Sweet_Shop_and_Franchise_Management_System)
Franchise orders, inventory and rewards. Row-level locking protects stock when customers buy at the same time.

```mermaid
flowchart LR
  A[React app] -->|JWT, role checks| B[Express API] -->|transactions| C[(MySQL)]
```
`React` `Node.js` `MySQL`

### 03 &nbsp; [Exams, from setup to results](https://github.com/sdevna06/Examination-Management-Portal)
One portal with separate journeys for admins, examiners and students.

```mermaid
flowchart LR
  A[Admin sets up exam] --> B[Examiner opens slots] --> C[Student books] --> D[Evaluation] --> E[Results]
```
`Flask` `Vue` `Redis` `Celery`

## Toolkit

<p align="center"><img src="https://skillicons.dev/icons?i=python,java,js,rust,cpp,react,vue,nodejs,express,flask,mysql,redis,git,linux,arduino&perline=8" alt="Python, Java, JavaScript, Rust, C++, React, Vue, Node.js, Express, Flask, MySQL, Redis, Git, Linux, Arduino"></p>

---
<p align="center">Secretary, PlaceXP Club &nbsp;·&nbsp; Open to software and data opportunities</p>
