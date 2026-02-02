# Active-Directory-SIEM-SOAR-Project
I spun up a small cloud-based Active Directory lab to simulate a realistic enterprise environment and build an end-to-end SIEM/SOAR pipeline for detection and automated response.

<img width="657" height="316" alt="image" src="https://github.com/user-attachments/assets/4d74e294-0afb-4f79-8a8d-e344e72e5644" />



# Lab Overview
I used three VMs: one Windows Server as the AD domain controller, one Windows client joined to the domain as a test/user workstation, and one Ubuntu Linux server running Splunk Enterprise. The goal was to generate real authentication telemetry from AD, forward it into Splunk, build detections for suspicious logons, and then wire those alerts into an automation workflow that could notify a “SOC” in Slack and optionally disable the offending user.

<img width="627" height="139" alt="image" src="https://github.com/user-attachments/assets/85b8a009-683e-4ad4-97e6-1f0f1c7f60b4" />

# Firewall Configuration
Security first: I started by creating a firewall security group in my cloud provider (blurring the public IPs for the writeup) to control inbound traffic tightly. On the Ubuntu Splunk server, I updated UFW rules with ufw allow 8000 for the Splunk Web UI and ufw allow 9997 for universal forwarder data ingestion, plus cloud firewall allowances for both ports to ensure external access and inter-VM communication worked. For the Windows VMs, I enabled RDP by allowing TCP 3389 in the local firewall (via wf.msc) and cloud rules, and configured the AD DC's DNS resolution for smooth domain joining.

<img width="615" height="155" alt="image" src="https://github.com/user-attachments/assets/a630285e-11cb-40ba-a5fe-45429ca39a88" />
​

# Active Directory Setup
On the Windows Server, I installed the AD DS role, promoted it to a domain controller, and created a test user (for example, “Jimmy Smith” / jsmith) in the domain. I then joined the Windows client VM to the domain by pointing its DNS to the DC, enabled RDP, and verified that I could log into the client over RDP using the new domain account. This gave me a realistic source of domain logon events to feed into Splunk and later build detections around.

<img width="642" height="385" alt="image" src="https://github.com/user-attachments/assets/de076190-0e18-47f5-8bbc-6a3fa5b23c78" />

<img width="566" height="402" alt="image" src="https://github.com/user-attachments/assets/2dca7572-008f-4167-b2cd-e3c5aba3175e" />

<img width="621" height="470" alt="image" src="https://github.com/user-attachments/assets/d68b9c73-d165-406f-9d36-2169bbaaf1ad" />

​

# Splunk Deployment and Data Ingestion
For logging and analytics, I provisioned an Ubuntu VM and installed Splunk Enterprise using the official .deb package, then opened TCP 8000 in both the cloud firewall and UFW so I could access the Splunk Web UI. Next, I configured Splunk to listen on port 9997 for incoming data from universal forwarders and allowed that port through UFW as well. I installed the Splunk Universal Forwarder on both the AD DC and the Windows client, copied the default inputs.conf, and enabled WinEventLog://Security to send Security event logs into a dedicated index (for example, index=harry-dd) before restarting the forwarder service. After that, I confirmed that security telemetry from both hosts was visible in Splunk.

<img width="935" height="800" alt="image" src="https://github.com/user-attachments/assets/5305b522-b300-489e-a93c-19152bc9e69c" />
​

# Detection Logic in Splunk
Once data was flowing, I built a correlation search focusing on suspicious interactive and RDP logons. The core search looked at index=harry-dd with EventCode=4624 and LogonType=7 OR LogonType=10, then grouped by time, computer name, source IP, and user to identify interesting authentication patterns. From there, I turned the search into an alert in Splunk so that any matching activity would fire an event that could be consumed by my automation stack.

index="harry-dd" EventCode=4624 (Logon_Type=7 OR Logon_Type=10)
Source_Network_Address=* Source_Network_Address!="-"
Source_Network_Address!=40.*
| stats count by _time, ComputerName, Source_Network_Address, user
​

# SOAR Automation with Shuffle and Slack
For the SOAR component, I wired Splunk into Shuffle using a webhook: when the alert fired, Splunk would send the event payload to a Shuffle workflow. The Shuffle workflow parsed the alert, pushed a notification into a Slack channel with relevant context (user, source IP, host, time), and then sent an email prompt to an analyst asking whether to take action or ignore. If the analyst chose to disable the user, the workflow proceeded to trigger the appropriate automation step and then posted status updates back into Slack so the “SOC” had full visibility into what was happening.

<img width="1140" height="697" alt="image" src="https://github.com/user-attachments/assets/1712780d-040d-40df-ab76-8513b8a6f1af" />

​

# Why This Project Matters
This lab let me walk through the full lifecycle: building an AD domain from scratch, collecting Windows security logs with Splunk, designing actionable detections, and then layering on SOAR-style automation with webhooks and Slack for analyst interaction. 
