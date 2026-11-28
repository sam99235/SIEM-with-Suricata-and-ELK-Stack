# 🛡️ Network Anomaly Detection with Suricata & ELK Stack (SIEM)

> **Détection des anomalies réseau avec Suricata : Intégration avec Kibana pour la visualisation des journaux et la simulation d'attaques.**

An academic cybersecurity lab project focused on implementing an open-source Intrusion Detection System (IDS) using **Suricata**, integrated with the **Elastic Stack (Beats, Elasticsearch, Kibana)** for real-time log ingestion, threat visualization, and attack simulation.

---

## 📋 Table of Contents
- [Overview](#-overview)
- [Architecture & Data Flow](#-architecture--data-flow)
- [Network Topology](#-network-topology)
- [Key Technologies & Rulesets](#-key-technologies--rulesets)
- [Lab Setup & Configuration](#-lab-setup--configuration)
- [Attack Simulation & Testing](#-attack-simulation--testing)
- [Project Team & Supervision](#-project-team--supervision)

---

## 🔍 Overview

Modern networks require continuous visibility to detect malicious activities and anomalies. This project demonstrates how to deploy **Suricata** in passive **IDS (Intrusion Detection System)** mode to perform Deep Packet Inspection (DPI) on mirrored network traffic, forward the generated alerts to **Elasticsearch** via **Filebeat**, and build interactive security dashboards in **Kibana**.

### Core Objectives
1. **Monitor Network Traffic:** Capture and inspect packets passively without impacting network latency using a Network TAP / SPAN port.
2. **Detect Threats:** Leverage default, Emerging Threats (ET), and custom Suricata rules to identify suspicious patterns.
3. **Centralize & Visualize Logs:** Ship Suricata's `eve.json` logs to an ELK Stack server for indexing and real-time visualization.
4. **Validate Detection:** Simulate real-world cyberattacks from an attacker node (`Kali-1`) against internal LAN hosts and verify alert generation in Kibana.

---

## ⚙️ Architecture & Data Flow

The SIEM pipeline is distributed across two main server roles:

1. **Sensor Node (`Server-1` - Suricata + Filebeat):**
   - Captures raw network traffic via a promiscuous network interface connected to a SPAN/TAP port.
   - Analyzes traffic against signature rulesets and writes structured JSON alerts to `/var/log/suricata/eve.json`.
   - **Filebeat** (Elastic Beats) collects these logs and ships them securely to Elasticsearch.
2. **SIEM Server (`Server-2` - Elasticsearch + Kibana):**
   - **Elasticsearch** indexes and stores the incoming security events and network telemetry.
   - **Kibana** provides a web interface for querying logs, investigating alerts, and monitoring network health via dashboards.

```text
[Network Traffic (SPAN)] ──▶ [Suricata IDS] ──▶ [Filebeat] ──▶ [Elasticsearch] ──▶ [Kibana Dashboard]
                               (Server-1)                        (Server-2)
```

---

## 🌐 Network Topology

The lab environment is segmented into two distinct VLANs to isolate normal user traffic from security monitoring and management infrastructure:

### 1. User LAN (`VLAN 10`)
- **Subnet:** `10.10.10.0/24`
- **Gateway:** `10.10.10.254` (`R1`)
- **Nodes:**
  - `Kali-1`: Attacker machine used for simulating network scans, brute-force, and exploits.
  - `USER`, `USER2` – `USER6`, `PC3`, `PC5`: Simulated internal workstations connected via `SW-LAN`.

### 2. Monitoring & Management (`VLAN 110`)
- **Subnet:** `10.10.110.0/24`
- **Gateway:** `10.10.110.254`
- **Nodes:**
  - **TAP Device:** Sits inline between Router `R1` (`fa0/1`) and Management Switch `SW-MG` (`eth3/3`), mirroring all north-south traffic out of `eth3 (SPAN)`.
  - **Suricata Server:**
    - `ens4` (Promiscuous Mode): Connected directly to `TAP eth3 (SPAN)` for packet sniffing.
    - `ens3` (`10.10.110.20`): Management interface connected to `SW-MG` for shipping logs to ELK.
  - **ELK Stack Server:**
    - `ens3` (`10.10.110.10`): Hosts Elasticsearch and Kibana.
  - **MGMT Workstation:**
    - `tap0` (`10.10.110.100`): Administrator machine used to access the Kibana web UI and manage servers.

---

## 🛠️ Key Technologies & Rulesets

- **Suricata IDS/IPS:** Open-source network threat detection engine developed by the OISF, operating in **Passive IDS** mode.
- **Rulesets Utilized:**
  - `suricata.rules`: Default ruleset bundled with Suricata.
  - `emerging-threats.rules`: Community-maintained third-party ruleset (Emerging Threats) for up-to-date malware, exploit, and scan signatures.
  - `custom.rules`: Tailored rules written specifically for this lab environment (e.g., ICMP ping detection, port scan alerts).
- **Elastic Stack (ELK):**
  - **Filebeat:** Lightweight log shipper configured with the `suricata` module.
  - **Elasticsearch:** Distributed search and analytics engine.
  - **Kibana:** Data visualization and SIEM dashboarding platform.

---

## 🚀 Lab Setup & Configuration

### 1. Suricata Sensor (`10.10.110.20`)
- Enable promiscuous mode on the sniffing interface (`ens4`):
  ```bash
  sudo ip link set ens4 promisc on
  ```
- Configure `/etc/suricata/suricata.yaml`:
  - Set `HOME_NET: "[10.10.10.0/24, 10.10.110.0/24]"`
  - Configure `af-packet` interface to listen on `ens4`.
  - Ensure `eve-log` is enabled and outputting to `/var/log/suricata/eve.json`.
- Update rules and restart Suricata:
  ```bash
  sudo suricata-update
  sudo systemctl restart suricata
  ```

### 2. Filebeat Configuration (`10.10.110.20`)
- Enable the Suricata module and point output to the ELK server:
  ```bash
  sudo filebeat modules enable suricata
  # Edit /etc/filebeat/filebeat.yml to set output.elasticsearch.hosts: ["10.10.110.10:9200"]
  sudo filebeat setup -e
  sudo systemctl restart filebeat
  ```

### 3. Kibana Access (`10.10.110.10`)
- From the `MGMT` workstation (`10.10.110.100`), open a browser and navigate to:
  ```text
  http://10.10.110.10:5601
  ```
- Navigate to **Analytics > Dashboard** and open the `[Filebeat Suricata] Alert Overview` dashboard.

---

## 🎯 Attack Simulation & Testing

To validate the SIEM pipeline, launch simulated attacks from **`Kali-1`** (`VLAN 10`) toward target hosts in `10.10.10.0/24` or external gateways:

1. **ICMP Ping Sweep / Custom Rule Test:**
   ```bash
   ping -c 5 10.10.10.2
   ```
2. **Network & Port Scanning (Nmap):**
   ```bash
   nmap -sS -A 10.10.10.0/24
   ```
3. **Web / HTTP Signature Test (e.g., User-Agent or SQLi simulation):**
   ```bash
   curl -A "BlackSun" http://testmynids.org/uid/index.html
   ```
4. **Verification:** Observe real-time alerts populating in **Kibana Discover** and **Suricata Alert Dashboards**, displaying source/destination IPs, signature severity, and protocol details.

---

## 👥 Project Team & Supervision

- **Institution:** École Supérieure de Technologie - Sidi Bennour (Université Chouaïb Doukkali)
- **Academic Year:** 2024 / 2025
- **Supervised by:** Pr. Badr Charkaoui
- **Realized by:**
  - Mejdoubi Oussama
  - Abderrahim Chabir
  - Zahra Ouaissa
