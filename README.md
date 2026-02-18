# Windows-sysmon-lab
Set up a Windows 10 lab environment and install Sysmon for endpoint monitoring practice.

# Windows 10 + Sysmon Lab Setup

## 📌 Overview
This project documents the setup of a Windows 10 lab environment and the installation of Sysmon for endpoint monitoring practice.

The goal is to build a foundational blue team lab to better understand process monitoring, event logging, and endpoint visibility.

---

## 🖥 Lab Environment

- Operating System: Windows 10 (Virtual Machine)
- Monitoring Tool: Sysmon
- Log Viewer: Windows Event Viewer
- Purpose: Endpoint activity monitoring and log analysis practice

---

## ⚙️ Installation Process

### 1️⃣ Windows 10 Setup
- Installed Windows 10 in a virtual machine.
- Completed basic OS configuration.
- Verified system updates.
  
![Windows Setup](screenshots/windows-install.png)
📷 *Screenshot: Windows 10 VM running*

---

### 2️⃣ Sysmon Installation
- Downloaded Sysmon.
- Installed using the command:

./sysmon -i sysmonconfig.xml

- Accepted EULA.
- Verified successful installation.


---

## 📊 Log Verification

After installation, I verified logs in:

Event Viewer  
→ Applications and Services Logs  
→ Microsoft  
→ Windows  
→ Sysmon  

Key observations:
- Event ID 1: Process Creation
- Event ID 3: Network Connection
- Event ID 11: File Creation
  
![Sysmon Setup](screenshots/sysmon-install.png)
📷 *Screenshot: Sysmon logs in Event Viewer*

---

## 🧠 What I Learned

- Sysmon provides detailed endpoint visibility.
- Event IDs are critical for log interpretation.
- Default configuration generates many events; filtering is necessary.
- Endpoint monitoring is foundational for SOC and blue team roles.

---

## 🚀 Next Steps

- Implement a custom Sysmon configuration file.
- Generate controlled activity (test processes and network traffic).
- Analyze logs for suspicious patterns.
- Forward logs for centralized analysis (future project).

---

## 📂 Skills Practiced

- Windows system setup
- Endpoint monitoring
- Log navigation and interpretation
- Basic security lab documentation

---

This lab is part of my ongoing cybersecurity portfolio development.
