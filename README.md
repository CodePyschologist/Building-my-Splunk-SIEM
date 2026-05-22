# Splunk Lab Build -- Project 2.1

## What This Project Is

This project is part of my SOC Analyst home lab series. The goal was to set up a real SIEM (Security Information and Event Management) system from scratch using Splunk Enterprise, and connect my Windows virtual machines to it so all their logs flow into one central place automatically.

In a real company, a SOC analyst does not log into every single computer to check Event Viewer one by one. All the logs from every machine get sent to a central SIEM like Splunk, where analysts can search everything from one screen. This project replicates that exact setup.

By the end of this project:
- Splunk Enterprise is installed and running on the Ubuntu Server VM
- Both Windows VMs are sending their Event Logs to Splunk automatically
- Every Event ID from Project 1.3 (4624, 4625, 4688, 4720, 4728, 4663) can now be searched in Splunk instead of clicking through Event Viewer

---

## Lab Environment

| Machine | IP Address | Role |
|---|---|---|
| Ubuntu Server 24.04 | 192.168.10.30 | Splunk Enterprise (the SIEM) |
| Windows Server 2022 | 192.168.10.10 | Domain Controller -- sends logs to Splunk |
| Windows 11 | 192.168.10.20 | Endpoint -- sends logs to Splunk |

All machines are on a VMware Host-Only network (VMnet) using the 192.168.10.0/24 subnet.

---

## How It All Works

Think of it like a post office system:

- The **Universal Forwarder** on each Windows machine is like a mail carrier. It picks up logs and delivers them.
- **Port 9997** on Ubuntu is like the post office receiving dock. It accepts incoming deliveries.
- The **wineventlog index** in Splunk is like a filing cabinet. Everything gets stored and organized here.
- The **Splunk web interface on port 8000** is where you sit down and search through everything.

```
Windows Server 2022
  Universal Forwarder --> port 9997 --> Splunk on Ubuntu --> search at port 8000

Windows 11
  Universal Forwarder --> port 9997 --> Splunk on Ubuntu --> search at port 8000
```

---

## Software Used

| Software | Version | Where It Runs | Purpose |
|---|---|---|---|
| Splunk Enterprise | 10.4.0 | Ubuntu Server | The SIEM -- receives and indexes all logs |
| Splunk Universal Forwarder | 10.x | Windows Server 2022 | Ships Windows logs to Splunk |
| Splunk Universal Forwarder | 10.x | Windows 11 | Ships Windows logs to Splunk |

Splunk Enterprise starts as a 60-day free trial. After 60 days it automatically converts to the free license which allows 500MB of data per day -- more than enough for a home lab.

---

## Step by Step -- What I Did

### Part 1 -- Install Splunk Enterprise on Ubuntu Server

**1. Download Splunk Enterprise**

Switched Ubuntu to NAT temporarily to get internet access, then downloaded the installer:

```bash
wget -O splunk.deb "SPLUNK_DOWNLOAD_LINK_HERE"
```

The file is about 1.2GB so it takes a few minutes.

**2. Rename the file to something shorter**

The downloaded file has a long name with version numbers. Renamed it to keep things clean:

```bash
mv splunk-10.4.0-f798d4d49089-linux-amd64.deb splunk.deb
```

**3. Fix permissions before installing**

```bash
sudo chown -R ubuntuadmin:ubuntuadmin /opt/splunk
```

**4. Install Splunk**

```bash
sudo dpkg -i splunk.deb
```

Wait for it to finish. You will see "complete" when it is done.

**5. Start Splunk for the first time**

```bash
/opt/splunk/bin/splunk start --accept-license
```

It will show the license agreement. Type `y` and press Enter to accept.

It will ask you to create an admin account:
- Username: admin
- Password: (choose something strong)

Splunk takes about 2 minutes to fully start. When you see this message, it is running:

```
The Splunk web interface is at http://ubuntu-server:8000
```

**6. Enable Splunk to start automatically on reboot**

```bash
/opt/splunk/bin/splunk enable boot-start
```

This means you never have to manually start Splunk again after rebooting Ubuntu.

**7. Enable receiving on port 9997**

In the Splunk web interface (open your browser and go to http://192.168.10.30:8000):

- Settings -> Forwarding and Receiving
- Under "Receive Data" -> Configure Receiving
- New Receiving Port -> 9997 -> Save

**8. Create the index**

Still in the Splunk web interface:

- Settings -> Indexes
- New Index
- Index Name: wineventlog
- Leave everything else as default -> Save

---

### Part 2 -- Install Universal Forwarder on Windows Server 2022

**1. Run the installer**

Double-click the Splunk Universal Forwarder .msi file.

During installation fill in these options:

| Prompt | Answer |
|---|---|
| License | Accept |
| Deployment type | An on-premises Splunk Enterprise instance |
| Admin username | admin |
| Admin password | (same password you chose for Splunk) |
| Receiving indexer hostname | 192.168.10.30 |
| Receiving indexer port | 9997 |
| Deployment server | Leave blank |

**2. Create inputs.conf**

This file tells the forwarder which logs to collect. Navigate to:

```
C:\Program Files\SplunkUniversalForwarder\etc\system\local\
```

Create a new file called `inputs.conf` and paste this content:

```
[WinEventLog://Security]
disabled = 0
index = wineventlog
start_from = oldest
current_only = 0
checkpointInterval = 5
renderXml = false

[WinEventLog://System]
disabled = 0
index = wineventlog
start_from = oldest
current_only = 0
checkpointInterval = 5
renderXml = false

[WinEventLog://Application]
disabled = 0
index = wineventlog
start_from = oldest
current_only = 0
checkpointInterval = 5
renderXml = false
```

What each line means:
- `disabled = 0` means this log collection is turned ON (0 = off switch is off = it is on)
- `index = wineventlog` means send everything to the wineventlog index you created
- `start_from = oldest` means send all existing logs, not just new ones going forward

**3. Create outputs.conf**

This file tells the forwarder where to send the logs. In the same folder, create `outputs.conf`:

```
[tcpout]
defaultGroup = splunk-indexer

[tcpout:splunk-indexer]
server = 192.168.10.30:9997
```

This tells the forwarder: send everything to 192.168.10.30 (Ubuntu) on port 9997.

**4. Restart the forwarder to apply the config**

Open CMD as Administrator:

```cmd
net stop SplunkForwarder
net start SplunkForwarder
```

---

### Part 3 -- Install Universal Forwarder on Windows 11

Repeat the exact same steps from Part 2 on Windows 11. The installer options, inputs.conf, and outputs.conf files are identical. The only thing that changes is which machine you are sitting at.

---

### Part 4 -- Verify Data Is Flowing

Open your browser and go to http://192.168.10.30:8000 and log into Splunk.

Click Search and run these searches one at a time:

**See all logs from both machines:**
```
index=wineventlog
```

**See only failed login attempts:**
```
index=wineventlog EventCode=4625
```

**See only successful logins:**
```
index=wineventlog EventCode=4624
```

**See only logs from Windows 11:**
```
index=wineventlog host=WIN11-CLIENT
```

**See only logs from the Domain Controller:**
```
index=wineventlog host=Domain-Controller-01
```

If all of these return results, the project is complete.

---

## Problems I Hit and How I Fixed Them

**Problem: Ubuntu could not download Splunk (name resolution failed)**

Ubuntu was on a Host-Only network with no internet access. Had to temporarily switch the network adapter to NAT in VMware settings, download the file, then switch back to Host-Only and restore the static IP in netplan.

**Problem: splunk.deb is not a Debian format archive**

The first download attempt used a link that pointed to a thank-you page instead of the actual file. The downloaded file was just HTML, not an installer. Fixed by getting the correct direct download link from the Splunk website and re-downloading.

**Problem: cannot create /opt/splunk/var/log/splunk (permission errors)**

Splunk was being run without the right ownership on the /opt/splunk folder. Fixed by running:
```bash
sudo chown -R ubuntuadmin:ubuntuadmin /opt/splunk
```

**Problem: Splunk web interface not reachable from browser**

Port 9997 was showing nothing in `ss -tlnp` because Splunk had not actually started successfully yet. Once permissions were fixed and Splunk started properly, the web interface became reachable immediately.

**Problem: Universal Forwarder showing "configured but inactive"**

The outputs.conf file had port 8000 instead of 9997. Port 8000 is the web interface for humans. Port 9997 is the data receiving port for forwarders. These are completely different. Fixed by correcting outputs.conf and restarting the forwarder service.

---

## Key Things I Learned

**Logs do not magically appear in one place**

In a real SOC, someone had to set up exactly what I just built. The forwarders, the index, the receiving port -- all of it has to be configured deliberately. Understanding how data gets into a SIEM is just as important as knowing how to search it.

**Port 8000 and port 9997 are completely different**

Port 8000 is where humans log into the Splunk web interface through a browser. Port 9997 is where forwarders send raw log data. Mixing these up breaks everything.

**inputs.conf controls what gets collected**

If a log source is not listed in inputs.conf, Splunk never sees it. In a real environment, SOC teams carefully decide which logs to collect because storage costs money and too much noise makes searching harder.

**Everything from Project 1.3 is now searchable**

Instead of opening Event Viewer on each machine and clicking through logs manually, I can now search every Event ID from every machine in one place. This is exactly how a Tier 1 SOC analyst works in a real environment.

---

## What Is Next

**Project 2.2 -- Build Splunk Dashboards and Alerts**

- Create a dashboard showing failed logins, process creation events, and new user accounts in real time
- Set up alerts that trigger automatically when suspicious activity is detected
- This turns Splunk from a log storage tool into an active monitoring system
