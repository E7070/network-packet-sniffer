# 📡 Network Packet Sniffer Visualizer

A real-time network traffic analysis desktop application built with Python, Scapy, and PyQt6.

![Python](https://img.shields.io/badge/Python-3.14-blue)
![PyQt6](https://img.shields.io/badge/GUI-PyQt6-red)
![Scapy](https://img.shields.io/badge/Capture-Scapy-orange)
![Matplotlib](https://img.shields.io/badge/Charts-Matplotlib-green)
![Platform](https://img.shields.io/badge/Platform-Windows-darkred)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📸 Features

- 📡 **Live Packet Capture** — Captures TCP/UDP/ICMP traffic in real time using Scapy
- 📊 **Protocol Distribution Chart** — Live pie chart via Matplotlib, refreshes every 1.5s
- 🌐 **Top Talkers** — Tracks the most active source IPs by packet count
- 🔌 **Port Activity** — Shows top destination ports with service name resolution
- 🚨 **Anomaly Detection** — Flags port scans, high-volume sources, and suspicious ports
- 🔴 **Port Scan Detection** — Alerts when a source hits 15+ distinct destination ports
- ⚠️ **Suspicious Port Alerts** — Flags known malware ports (4444, 31337, 1337, 6667)
- 📋 **Activity Log** — Full timestamped anomaly log
- 💜 **Dark Theme UI** — Professional purple/dark themed PyQt6 interface

- <img width="1366" height="727" alt="image" src="https://github.com/user-attachments/assets/24a989cd-0daf-4ce7-9d2f-589a1a734602" />
<img width="1366" height="717" alt="image" src="https://github.com/user-attachments/assets/1fc183b3-c99e-4ab9-ae4b-5d121ec76238" />
<img width="1366" height="717" alt="image" src="https://github.com/user-attachments/assets/d0411a7b-ecce-4d90-9f81-af6d56f8a849" />
<img width="1366" height="701" alt="image" src="https://github.com/user-attachments/assets/97cfa203-8292-4594-ac58-2c546b087a79" />





---

## 📁 Project Structure

network-packet-sniffer/
├── main.py              # Main application & PyQt6 UI
├── packet_capture.py    # Scapy-based packet capture engine
├── packet_parser.py     # Anomaly detection & protocol analysis
├── requirements.txt     # Python dependencies
└── README.md            # This file


---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/E7070/network-packet-sniffer.git
cd network-packet-sniffer
```

### 2. Install Dependencies
```bash
python -m pip install -r requirements.txt
```

> ⚠️ **Windows users:** Run as Administrator — Scapy requires elevated privileges to capture raw packets. Also install [Npcap](https://npcap.com/) for Windows packet capture support.

### 3. Run the Application
```bash
python main.py
```

### 4. How to Use
1. Click **▶ Start Capture** to begin sniffing live traffic
2. Watch packets populate the **Live Packets** tab in real time
3. Check **Protocol Distribution** tab for a live pie chart
4. View **Top Talkers & Ports** for traffic breakdown
5. Check **Anomaly Detection** tab for any alerts

---

## 🔍 Anomaly Detection

| Type | Trigger | Severity |
|------|---------|----------|
| Port Scan | Source hits 15+ distinct ports | 🔴 High / 🟠 Medium |
| High Volume | Single IP exceeds 40% of traffic | 🟡 Medium |
| Suspicious Port | 4444, 31337, 1337, 6667 contacted | 🔴 High |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.14 | Core language |
| PyQt6 | Desktop GUI framework |
| Scapy | Raw packet capture engine |
| Matplotlib | Live protocol distribution chart |
| threading | Background capture daemon |
| collections | Rolling packet deque & counters |

---

## 👨‍💻 Developer

**Eric Jonathan**
- GitHub: [github.com/E7070](https://github.com/E7070)
- Email: ericworkspace26@gmail.com
- Role: Cybersecurity Engineer

---

## 📄 License

MIT License — Free to use and modify.
