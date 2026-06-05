# SOC Sentinel – CyberRange Lite

A browser-based Security Operations Center (SOC) simulator designed for defensive cybersecurity training.

SOC Sentinel provides a safe and interactive environment where users can configure a virtual network, simulate cyberattacks, monitor security events, and evaluate SOC performance through a resilience scoring system.

---

## Features

- Multi-step SOC setup workflow
- Virtual network configuration
- Traffic simulation engine
- Attack scenario generation
- Interactive SOC radar visualization
- Security event timeline
- Detection metrics dashboard
- SOC resilience scoring
- Report generation and download
- Replay missed attacks for learning

---

## Screenshots

### Home Screen

![Home Screen](home-page.png.png)

### Basic Setup

![Setup Page](setup-page.png.png)

### Traffic Configuration

![Traffic Mix](traffic-mix.png.png)

### SOC Simulation

![Simulation](simulation-page.png.png)

### SOC Report Card

![Report Card](report-card.png.png)

---

## How It Works

### 1. Environment Setup

Users configure a virtual SOC environment by selecting:

- Environment name
- Network size
- Simulation mode

### 2. Traffic Configuration

Users choose:

- Difficulty level
- Normal traffic volume
- Attack traffic volume
- Attack types

Supported attacks:

- Phishing
- Brute Force Login
- Malware Communication
- Data Exfiltration
- DDoS

### 3. SOC Simulation

SOC Sentinel generates simulated traffic and security events.

The simulator:

- Creates user activity
- Injects attack patterns
- Correlates alerts
- Tracks analyst workload
- Generates security logs

### 4. Report Generation

After the simulation, the system generates:

- Detection Accuracy
- Average Detection Time
- Alert Overload Level
- Blind Spot Analysis
- SOC Resilience Score

---

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Browser-based Simulation Logic

No backend services are required.

---

## Project Structure

```
soc-sentinel/
│
├── soc.html
├── README.md
├── home-page.png
├── setup-page.png
├── traffic-mix.png
├── simulation-page.png
└── report-card.png
```

---

## Future Improvements

- Real SIEM-style dashboard
- Threat intelligence integration
- Advanced attack simulations
- MITRE ATT&CK mapping
- User authentication
- Multi-user training scenarios
- Performance analytics

---

## Educational Purpose

This project was developed as a cybersecurity learning project to demonstrate:

- Security monitoring concepts
- Incident detection workflows
- SOC analyst decision making
- Defensive cybersecurity principles

All attacks are simulated and no real systems are targeted.

---

## Author

**Aanya Agrawal**

B.Tech Computer Science (AI)

Cybersecurity & Artificial Intelligence Enthusiast
