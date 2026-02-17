# windows-sysmon-lab
Set up a Windows 10 lab environment and install Sysmon for endpoint monitoring practice.
🖥 Environment

OS: Windows 10

Tool: Sysmon

Purpose: Monitor system activity and generate logs for analysis

⚙️ Installation Steps

Installed Windows 10 VM

Downloaded Sysmon

Installed using:

sysmon -i


Verified installation

Checked Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon

📊 What I Observed

Process creation events

Network connection logs

File creation timestamps

🧠 What I Learned

Sysmon logs are detailed but require filtering

Event IDs matter (e.g., Process Creation = Event ID 1)

Endpoint monitoring is foundational for SOC roles
