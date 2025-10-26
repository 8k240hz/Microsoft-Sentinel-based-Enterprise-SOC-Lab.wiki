Welcome to the Microsoft-Sentinel-based-Enterprise-SOC-Lab wiki!
# 🛡️ Enterprise SOC Lab with Microsoft Sentinel

> A complete, production-ready Security Operations Center lab built on Microsoft Sentinel with Azure Free Tier. Features centralized log collection from Windows, Linux, and pfSense firewall, 15+ custom threat detection rules, and interactive security dashboards.

![SOC Lab Architecture](docs/images/architecture-diagram.png)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Detailed Setup](#detailed-setup)
- [Detection Library](#detection-library)
- [Dashboards](#dashboards)
- [Cost Analysis](#cost-analysis)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## 🎯 Overview

This project demonstrates a complete Security Operations Center (SOC) implementation using Microsoft Sentinel, Azure's cloud-native SIEM platform. Built entirely within Azure's free tier and Sentinel's 31-day trial, this lab provides:

- **Real-world threat detection** using MITRE ATT&CK framework
- **Centralized logging** from 8+ diverse systems
- **Interactive dashboards** for security operations
- **Cost-optimized architecture** suitable for learning and production POC
- **Comprehensive documentation** for replication and learning

**Perfect for:**
- 🎓 Security analysts learning SIEM operations
- 💼 Organizations evaluating Microsoft Sentinel
- 🏆 Certification prep (SC-200, AZ-500)
- 🔬 Cybersecurity research and testing

---

## ✨ Features

### 📊 Centralized Log Management
- **5 Windows VMs** → Security Events (4624, 4625, 4688, 4672, 4720, 4732)
- **3 Linux Systems** → Syslog (auth, kern, cron, syslog)
- **pfSense Firewall** → Network traffic and blocked connections
- **Real-time ingestion** with <5 minute latency

### 🔍 Threat Detection (15+ Custom Rules)

| Detection | MITRE Technique | Severity |
|-----------|-----------------|----------|
| Brute Force Detection | T1110 | High |
| Privilege Escalation Monitoring | T1068, T1078 | Critical |
| Lateral Movement via RDP | T1021.001 | High |
| Suspicious PowerShell Execution | T1059.001 | Medium |
| Account Creation/Manipulation | T1136, T1098 | High |
| Failed SSH Attempts | T1110 | Medium |
| Unusual Process Execution Times | T1053 | Low |

### 📈 Security Dashboards
- **SOC Operations Overview** - Real-time security posture
- **Failed Login Tracking** - Geographic and temporal analysis
- **Top Attacked Systems** - Vulnerability identification
- **MTTR Metrics** - Incident response performance
- **Firewall Traffic Analysis** - Network security monitoring

### 💰 Cost Optimization
- **$0 for 31 days** using Azure free tier + Sentinel trial
- **~$690/month** projected cost for 6.8 GB/day after trial
- **Scalability** from 8 to 800+ systems with minimal redesign
- **Cost reduction strategies** documented (60-80% savings possible)

---

## 🏗️ Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Azure Cloud                              │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │         Log Analytics Workspace (10 GB/day free)           │ │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐          │ │
│  │  │ Security   │  │   Syslog   │  │  Common    │          │ │
│  │  │   Event    │  │   Table    │  │  Security  │          │ │
│  │  │   Table    │  │            │  │  Log Table │          │ │
│  │  └────────────┘  └────────────┘  └────────────┘          │ │
│  └────────────────────────────────────────────────────────────┘ │
│                               ▲                                  │
│  ┌────────────────────────────┼────────────────────────────┐   │
│  │         Microsoft Sentinel SIEM                          │   │
│  │  • 15+ Analytics Rules     • Interactive Workbooks       │   │
│  │  • Incident Management     • Threat Intelligence         │   │
│  │  • MITRE ATT&CK Mapping    • Automated Response          │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                               ▲
            ┌──────────────────┼──────────────────┐
            │                  │                  │
    ┌───────▼──────┐   ┌──────▼───────┐   ┌─────▼──────────┐
    │   Windows    │   │    Linux     │   │   pfSense      │
    │   Servers    │   │   Syslog     │   │   Firewall     │
    │   (5 VMs)    │   │   Forwarder  │   │                │
    │              │   │              │   │                │
    │ Azure Monitor│   │ Azure Monitor│   │  Syslog Client │
    │ Agent (AMA)  │   │ Agent (AMA)  │   │  (UDP 514)     │
    └──────────────┘   └──────────────┘   └────────────────┘
```

### Data Flow

1. **Event Generation**: Systems generate security events
2. **Local Collection**: Agents collect logs (AMA for Windows/Linux, syslog for pfSense)
3. **Filtering**: Data Collection Rules (DCRs) filter events before ingestion
4. **Secure Transport**: HTTPS (TLS 1.2+) to Azure endpoints
5. **Ingestion**: Log Analytics indexes data into tables
6. **Analysis**: Sentinel rules query tables every 5-10 minutes
7. **Alerting**: Incidents created for rule matches
8. **Visualization**: Workbooks display real-time security metrics

---

## 📦 Prerequisites

### Azure Requirements
- **Azure Subscription** (Free tier: https://azure.microsoft.com/free)
  - $200 credit for 30 days
  - 12 months of select free services
- **Permissions**: Contributor role on subscription

### Infrastructure Options

**Option A: Hybrid (Recommended for Cost)**
- On-premises VMs or existing hardware
- Azure Arc for cloud connectivity (free)
- Minimum: 5 Windows VMs, 3 Linux VMs, 1 pfSense VM
- **Total Cost: ~$0 (only Sentinel data after trial)**

**Option B: Full Azure**
- All VMs in Azure using free tier
- 750 hours B1s VMs per month free
- **Total Cost: ~$15-40/month after credits**

### System Requirements

| Component | vCPU | RAM | Disk | OS |
|-----------|------|-----|------|-----|
| Windows VMs | 2 | 4-8 GB | 40 GB | Windows Server 2019/2022 |
| Linux VMs | 1 | 2-4 GB | 20 GB | Ubuntu 20.04/22.04 |
| Linux Forwarder | 2 | 8 GB | 40 GB | Ubuntu 22.04 |
| pfSense | 1 | 1 GB | 10 GB | pfSense 2.7+ |

### Skills Prerequisites
- Basic Azure Portal navigation
- Understanding of Windows Event Logs
- Familiarity with Linux syslog
- Basic KQL (Kusto Query Language) - **we provide primer!**

---

## 🚀 Quick Start

### One-Command Deployment (Coming Soon)

```bash
# Clone repository
git clone https://github.com/yourusername/sentinel-soc-lab.git
cd sentinel-soc-lab

# Run automated deployment
./deploy.sh --subscription-id <your-sub-id> --resource-group rg-sentinel-lab
```

### Manual Deployment (Step-by-Step)

**1. Create Azure Resources (10 minutes)**

```bash
# Set variables
RG="rg-sentinel-lab"
LOCATION="eastus"
WORKSPACE="law-sentinel-soc"

# Create resource group
az group create --name $RG --location $LOCATION

# Create Log Analytics Workspace
az monitor log-analytics workspace create \
    --resource-group $RG \
    --workspace-name $WORKSPACE \
    --location $LOCATION

# Enable Microsoft Sentinel (Azure Portal - manual step)
# Navigate to: Sentinel → + Create → Select workspace
```

**2. Install Solutions (5 minutes)**

- Sentinel → Content hub → Install:
  - "Windows Security Events via AMA"
  - "Syslog via AMA"
  - "Common Event Format (CEF)"

**3. Configure Data Connectors (30 minutes)**

- See [Detailed Setup Guide](docs/SETUP.md) for Windows, Linux, pfSense configuration

**4. Deploy Detection Rules (15 minutes)**

```bash
# Import analytics rules from repository
cd analytics-rules/
./import-rules.ps1 -ResourceGroup $RG -Workspace $WORKSPACE
```

**5. Create Dashboard (10 minutes)**

- Sentinel → Workbooks → Import `dashboards/soc-operations-dashboard.json`

**Total Setup Time: ~70 minutes**

---

## 📘 Detailed Setup

### Step 1: Azure Account Setup

1. **Create Free Account**: https://azure.microsoft.com/free
2. **Activate Trial**: 
   - $200 credit for 30 days
   - 12 months free services
3. **Verify Subscription**: Azure Portal → Subscriptions → Check "Free Trial" active

### Step 2: Deploy Log Analytics Workspace

**Via Azure Portal:**

1. Search "Log Analytics workspaces" → + Create
2. Settings:
   - **Resource Group**: Create "rg-sentinel-lab"
   - **Name**: "law-sentinel-soc"
   - **Region**: Closest region (e.g., East US)
   - **Pricing**: Pay-as-you-go (required for Sentinel)
3. Review + Create → Create (takes 2-3 min)

**Via Azure CLI:**

```bash
az monitor log-analytics workspace create \
    --resource-group rg-sentinel-lab \
    --workspace-name law-sentinel-soc \
    --location eastus \
    --retention-time 31
```

### Step 3: Enable Microsoft Sentinel

1. Azure Portal → Search "Microsoft Sentinel"
2. + Create Microsoft Sentinel
3. Select workspace "law-sentinel-soc" → Add
4. **Free Trial Activated**: 10 GB/day free for 31 days

### Step 4: Configure Windows Data Collection

**Install Azure Arc (On-Premises VMs Only)**

If using Azure VMs, skip to Data Collection Rule setup.

```powershell
# Run on Windows VM
$subscriptionId = "your-subscription-id"
$resourceGroup = "rg-sentinel-lab"
$location = "eastus"

# Download Arc agent installer
Invoke-WebRequest -Uri "https://aka.ms/AzureConnectedMachineAgent" -OutFile "AzureConnectedMachineAgent.msi"

# Install agent
msiexec /i AzureConnectedMachineAgent.msi /qn /l*v installationlog.txt

# Connect to Azure
& "$env:ProgramFiles\AzureConnectedMachineAgent\azcmagent.exe" connect `
    --subscription-id $subscriptionId `
    --resource-group $resourceGroup `
    --location $location `
    --tenant-id "your-tenant-id"
```

**Create Data Collection Rule**

1. Sentinel → Data connectors → "Windows Security Events via AMA" → Open connector page
2. + Create data collection rule

**Configuration:**
- **Name**: "dcr-windows-security-events"
- **Resources**: Select Windows VMs (Azure VMs or Arc-enabled servers)
- **Collect**: Select event level:
  - **Recommended**: Custom with XPath query (see below)
  - **Alternative**: "Common" (2-3 GB/day per VM)

**Custom XPath Query (Optimized for Free Tier):**

```xml
<QueryList>
  <Query Id="0">
    <Select Path="Security">
      *[System[(EventID=4624 or EventID=4625 or EventID=4688 or EventID=4672 or EventID=4720 or EventID=4732)]]
    </Select>
  </Query>
</QueryList>
```

This collects:
- 4624: Successful logon
- 4625: Failed logon
- 4688: Process creation
- 4672: Special privileges assigned
- 4720: User account created
- 4732: User added to security group

3. Review + Create → DCR automatically installs AMA on VMs

**Verify Installation (10-15 minutes):**

```kql
SecurityEvent
| where TimeGenerated > ago(30m)
| summarize Count = count() by Computer, EventID
| order by Count desc
| take 20
```

### Step 5: Configure Linux Syslog Collection

**Prepare Linux Syslog Forwarder**

1. Choose 1 Linux VM as centralized forwarder
2. Install and configure rsyslog:

```bash
# Install rsyslog
sudo apt-get update && sudo apt-get install rsyslog -y

# Edit /etc/rsyslog.conf - enable TCP/UDP reception
sudo nano /etc/rsyslog.conf

# Uncomment these lines:
# module(load="imudp")
# input(type="imudp" port="514")
# module(load="imtcp")
# input(type="imtcp" port="514")

# Restart rsyslog
sudo systemctl restart rsyslog
sudo systemctl enable rsyslog

# Verify listening
sudo netstat -tuln | grep 514

# Configure firewall
sudo ufw allow 514/tcp
sudo ufw allow 514/udp
```

**Install Azure Monitor Agent on Forwarder**

1. Sentinel → Data connectors → "Syslog via AMA" → Open connector page
2. + Create data collection rule
3. Select Linux forwarder VM
4. Choose facilities:
   - auth, authpriv: LOG_INFO
   - cron: LOG_WARNING
   - kern: LOG_WARNING
   - syslog: LOG_INFO

**Configure AMA Forwarding**

Create `/etc/rsyslog.d/95-omsagent.conf`:

```
# Forward all logs to Azure Monitor Agent
*.* @@127.0.0.1:28330
```

Restart: `sudo systemctl restart rsyslog`

**Point Client Linux VMs to Forwarder**

On each Linux VM, edit `/etc/rsyslog.conf`:

```
# Forward to centralized forwarder
*.* @@<FORWARDER-IP>:514
```

Restart rsyslog: `sudo systemctl restart rsyslog`

**Verify:**

```kql
Syslog
| where TimeGenerated > ago(30m)
| summarize Count = count() by Computer, Facility
| order by Count desc
```

### Step 6: Configure pfSense Firewall

1. **pfSense Web Interface** → Status → System Logs → Settings
2. **Remote Logging Options:**
   - Enable Remote Logging: ✅
   - Remote log servers: `<FORWARDER-IP>:514`
3. **Remote Syslog Contents:**
   - ✅ Firewall Events
   - ✅ System Events
   - ✅ DHCP Events (optional)
4. Save

**Verify:**

```kql
Syslog
| where Computer contains "pfsense" or Computer contains "firewall"
| where TimeGenerated > ago(1h)
| project TimeGenerated, HostName, SyslogMessage
| take 50
```

---

## 🔍 Detection Library

### Complete KQL Query Repository

All queries available in `/kql-queries/` directory. Top 5 queries:

#### 1. Brute Force Detection - Failed Logins

**File:** `kql-queries/brute-force-failed-logins.kql`

```kql
SecurityEvent
| where EventID == 4625  // Failed logon
| where TimeGenerated > ago(1h)
| summarize FailedAttempts = count() by 
    TargetAccount, 
    TargetDomainName, 
    IpAddress, 
    Computer,
    bin(TimeGenerated, 5m)
| where FailedAttempts >= 5
| order by FailedAttempts desc
| project 
    TimeGenerated, 
    TargetAccount, 
    IpAddress, 
    Computer, 
    FailedAttempts,
    Severity = case(
        FailedAttempts >= 20, "Critical",
        FailedAttempts >= 10, "High",
        "Medium"
    )
```

**MITRE Mapping:** T1110 - Brute Force
**Expected FP Rate:** <5% with proper tuning

#### 2. Privilege Escalation - Admin Group Addition

**File:** `kql-queries/privilege-escalation-admin-group.kql`

```kql
SecurityEvent
| where EventID == 4732  // Member added to security group
| where TargetAccount has_any ("Administrators", "Domain Admins", "Enterprise Admins")
| extend 
    AddedBy = SubjectAccount,
    AddedMember = MemberName,
    GroupName = TargetAccount
| project 
    TimeGenerated,
    Computer,
    GroupName,
    AddedMember,
    AddedBy,
    Activity
| order by TimeGenerated desc
```

**MITRE Mapping:** T1098 - Account Manipulation
**Expected FP Rate:** 10-15% (service account installations)

#### 3. Lateral Movement via RDP

**File:** `kql-queries/lateral-movement-rdp.kql`

```kql
SecurityEvent
| where EventID == 4624  // Successful logon
| where LogonType == 10  // RemoteInteractive (RDP)
| where TimeGenerated > ago(7d)
| summarize 
    LogonCount = count(),
    DistinctSources = dcount(IpAddress),
    SourceIPs = make_set(IpAddress),
    TargetMachines = make_set(Computer)
    by Account, bin(TimeGenerated, 1d)
| where DistinctSources >= 3
| order by DistinctSources desc
```

**MITRE Mapping:** T1021.001 - Remote Desktop Protocol
**Expected FP Rate:** 20% (IT admins, remote workers)

#### 4. Suspicious PowerShell Execution

**File:** `kql-queries/suspicious-powershell-execution.kql`

```kql
SecurityEvent
| where EventID == 4688  // Process creation
| where Process has "powershell.exe"
| where TimeGenerated > ago(24h)
| extend CommandLine = tostring(CommandLine)
| where CommandLine has_any (
    "DownloadString",
    "DownloadFile",
    "Invoke-Expression",
    "IEX",
    "EncodedCommand",
    "WebClient",
    "bypass",
    "-enc",
    "FromBase64String"
)
| summarize 
    Count = count(),
    UniqueCommands = dcount(CommandLine),
    CommandsList = make_set(CommandLine, 5)
    by Computer, Account, bin(TimeGenerated, 1h)
| where Count >= 2
| order by Count desc
```

**MITRE Mapping:** T1059.001 - PowerShell
**Expected FP Rate:** 15-20% (administrative scripts)

#### 5. Failed SSH Login Attempts

**File:** `kql-queries/failed-ssh-attempts.kql`

```kql
Syslog
| where Facility == "auth" or Facility == "authpriv"
| where SyslogMessage has "Failed password"
| where TimeGenerated > ago(1h)
| extend 
    FailedUser = extract(@"Failed password for (\S+)", 1, SyslogMessage),
    SourceIP = extract(@"from (\d+\.\d+\.\d+\.\d+)", 1, SyslogMessage)
| summarize FailedAttempts = count() by SourceIP, FailedUser, Computer, bin(TimeGenerated, 5m)
| where FailedAttempts >= 5
| order by FailedAttempts desc
```

**MITRE Mapping:** T1110 - Brute Force
**Expected FP Rate:** <5%

### Importing Analytics Rules

**Automated Import:**

```powershell
# PowerShell script to import all rules
./scripts/import-analytics-rules.ps1 `
    -SubscriptionId "your-subscription-id" `
    -ResourceGroup "rg-sentinel-lab" `
    -WorkspaceName "law-sentinel-soc"
```

**Manual Import:**

1. Sentinel → Analytics → + Create → Scheduled query rule
2. Copy query from `/kql-queries/` directory
3. Configure:
   - **Name**: As specified in query file
   - **Severity**: Per query documentation
   - **MITRE ATT&CK**: Map tactics/techniques
   - **Scheduling**: Run every 5-10 minutes
4. Enable rule

---

## 📊 Dashboards

### SOC Operations Dashboard

**Import:** Sentinel → Workbooks → + Add workbook → Import `dashboards/soc-operations-dashboard.json`

**Widgets:**

1. **24-Hour Failed Login Summary** (Tiles)
   - Total Failed Logins
   - Distinct Accounts Targeted
   - Distinct Source IPs
   - Distinct Computers Attacked

2. **Failed Login Trend** (Area Chart)
   - 7-day timeline
   - Hourly aggregation

3. **Top 10 Targeted Systems** (Bar Chart)
   - Sorted by failed login count

4. **Alert Severity Distribution** (Pie Chart)
   - Critical / High / Medium / Low

5. **Geographic Attack Sources** (Map)
   - GeoIP enrichment of source IPs

6. **MTTR Metrics** (Tiles)
   - Average MTTR (hours)
   - Median MTTR
   - Max MTTR
   - Total Incidents (30 days)

**Screenshot:**

![SOC Dashboard](docs/images/dashboard-screenshot.png)

### Creating Custom Dashboard

**Example: Failed Login Geographic Analysis**

```kql
SecurityEvent
| where EventID == 4625
| where TimeGenerated > ago(24h)
| where IpAddress != ""
| extend GeoInfo = geo_info_from_ip_address(IpAddress)
| extend Country = tostring(GeoInfo.country)
| summarize Count = count() by Country
| where Country != ""
| top 15 by Count desc
```

**Visualization:** Select "Map" in workbook query visualization dropdown.

---

## 💰 Cost Analysis

### Azure Free Tier Breakdown

| Resource | Free Allocation | Our Usage | Cost (After Free) |
|----------|-----------------|-----------|-------------------|
| B1s VM (Windows) | 750 hours/month | 5 VMs × 150h = 750h ✅ | $0.0104/hour if exceeded |
| B1s VM (Linux) | 750 hours/month | 3 VMs × 250h = 750h ✅ | $0.0052/hour if exceeded |
| Blob Storage | 5 GB | <1 GB | $0.18/GB |
| Outbound Data | 15 GB/month | ~2 GB | $0.087/GB |
| **Total VM Cost** | **$0 (within free tier)** | | |

### Microsoft Sentinel Pricing

**Free Trial (31 Days):**
- First 10 GB/day: **$0** (Log Analytics + Sentinel)
- **Our Usage**: 6.8 GB/day average
- **Trial Value**: $690 (31 days × 6.8 GB × $2.30 × 2)

**Post-Trial (Pay-as-you-go):**

| Component | Usage | Unit Cost | Monthly Cost |
|-----------|-------|-----------|--------------|
| Log Analytics Ingestion | 6.8 GB/day × 30 | $2.30/GB | $469 |
| Sentinel Analysis | 6.8 GB/day × 30 | $2.30/GB | $469 |
| Data Retention (90 days) | 204 GB average | $0.10/GB (>90d) | $0 |
| **Total** | | | **~$938/month** |

**Cost Reduction Strategies:**

1. **Data Collection Rule Filtering** (-60% volume)
   - Use custom XPath queries
   - Filter Event IDs BEFORE ingestion
   - **Savings**: ~$563/month

2. **Commitment Tier** (100 GB/day)
   - Cost: $196/day = $5,880/month
   - Break-even: ~42 GB/day
   - Our usage: Not applicable (too low)

3. **Basic Logs Tier** (for verbose data)
   - Cost: $0.50/GB vs. $2.30/GB
   - Use for firewall logs, DNS logs
   - **Savings**: ~$180/month on pfSense logs

4. **Hybrid Architecture**
   - Keep verbose logs on-premises (ELK, Graylog)
   - Only ingest alerts/summaries to Sentinel
   - **Savings**: up to 70%

### Projected Costs by Scale

| Systems | GB/Day | Monthly Cost (PAYG) | Monthly Cost (Optimized) |
|---------|--------|---------------------|--------------------------|
| 8 (Current) | 6.8 | $938 | $375 |
| 50 | 42 | $5,796 | $2,200 |
| 500 | 425 | $58,650 | $17,640 (500GB tier + Basic Logs) |

---

## 🛠️ Troubleshooting

### Issue: No Data Appearing

**Windows VMs:**

1. Check AMA installation: VM → Extensions → "AzureMonitorWindowsAgent" = Succeeded
2. Verify DCR association: Monitor → Data Collection Rules → Select DCR → Resources tab
3. Check internet connectivity: `Test-NetConnection login.microsoftonline.com -Port 443`
4. Review AMA logs: `C:\WindowsAzure\Logs\AzureMonitorAgent\AMA-Ext.log`

**Linux Syslog:**

1. Check rsyslog: `sudo systemctl status rsyslog`
2. Verify port 514: `sudo netstat -tuln | grep 514`
3. Test: `logger -n <FORWARDER-IP> -P 514 "Test from $(hostname)"`
4. Check AMA: `sudo systemctl status azuremonitoragent`

**pfSense:**

1. Verify syslog settings: Status → System Logs → Settings → Remote log servers
2. Test connectivity: `ping <FORWARDER-IP>`
3. Check firewall rules: Allow UDP/TCP 514 outbound

### Issue: High False Positives

**Create Watchlist:**

1. Sentinel → Configuration → Watchlist → + Add new
2. Name: "Approved_Admins" or "Service_Accounts"
3. Upload CSV with columns: Account, Justification

**Modify Rule:**

```kql
let ApprovedAccounts = _GetWatchlist('Approved_Admins') | project Account;
SecurityEvent
| where EventID == 4672
| where Account !in (ApprovedAccounts)  // Exclude approved accounts
...
```

### Issue: Slow Query Performance

**Optimize Query:**

```kql
// Add time filter (ALWAYS)
| where TimeGenerated > ago(24h)

// Filter early in pipeline
| where EventID == 4625  // Put WHERE clauses at top

// Limit results
| take 100  // or | top 100 by ...

// Avoid wildcards when possible
| where Account == "admin"  // Better than: | where Account contains "admin"
```

### Common Error Codes

| Error | Cause | Resolution |
|-------|-------|------------|
| "Failed to authenticate" | Managed Identity not enabled | VM → Identity → Enable System-assigned |
| "Unable to reach endpoint" | Firewall blocking 443 | Allow outbound HTTPS to *.ods.opinsights.azure.com |
| "Query timeout" | Query too complex/large | Add time filter, reduce query range |
| "DCR not found" | DCR deleted | Recreate DCR and associate resources |

---

## 🤝 Contributing

Contributions welcome! Please follow these guidelines:

### Adding New Detection Rules

1. Fork repository
2. Create query file in `/kql-queries/` with naming: `<tactic>-<technique-name>.kql`
3. Include header comment:
   ```kql
   // Detection: Brute Force - Failed Logins
   // MITRE ATT&CK: T1110 - Brute Force
   // Severity: High
   // Expected FP Rate: <5%
   // Author: Your Name
   // Date: YYYY-MM-DD
   ```
4. Submit pull request with:
   - Query file
   - Test results (screenshot of query output)
   - Documentation update in README

### Reporting Issues

Use GitHub Issues with template:
- **Issue Type**: Bug / Enhancement / Documentation
- **Description**: Clear description
- **Environment**: Azure region, VM sizes, data volume
- **Screenshots**: If applicable
- **Logs**: Relevant error messages

### Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Help others learn

---

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

**Summary:**
- ✅ Free to use, modify, distribute
- ✅ Commercial use allowed
- ✅ Must include original license
- ❌ No warranty provided

---

## 🙏 Acknowledgments

### Technologies & Frameworks

- **Microsoft Sentinel** - Cloud-native SIEM platform
- **MITRE ATT&CK** - Adversary tactics and techniques framework
- **pfSense** - Open-source firewall solution
- **Azure Monitor** - Log collection and analytics

### Inspiration & Resources

- Microsoft Sentinel GitHub: https://github.com/Azure/Azure-Sentinel
- Roberto Rodriguez (@Cyb3rWard0g): Threat hunting methodologies
- SANS Institute: Detection engineering principles
- TryHackMe: Cyber defense learning platform

### Contributors

- **Ashik A S** - Initial work and documentation ([mail2ashikas@gmail.com](mailto:mail2ashikas@gmail.com))
- See [CONTRIBUTORS.md](CONTRIBUTORS.md) for full list

---

## 📚 Additional Resources

### Official Documentation

- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [KQL Quick Reference](https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)

### Learning Paths

- [Microsoft SC-200 Certification](https://learn.microsoft.com/en-us/certifications/exams/sc-200)
- [TryHackMe SOC Level 1 Path](https://tryhackme.com/path/outline/soclevel1)
- [Coursera: Microsoft Cybersecurity Analyst](https://www.coursera.org/professional-certificates/microsoft-cybersecurity-analyst)

### Community

- [Microsoft Sentinel Tech Community](https://techcommunity.microsoft.com/t5/microsoft-sentinel/bd-p/MicrosoftSentinel)
- [r/AzureSentinel](https://www.reddit.com/r/AzureSentinel/)
- [Sentinel SOAR Slack](https://sentinelsoar.slack.com/)

---

## 📞 Contact

**Project Maintainer:** Ashik A S

- **Email**: [mail2ashikas@gmail.com](mailto:mail2ashikas@gmail.com)
- **LinkedIn**: [linkedin.com/in/ashikahameds](https://linkedin.com/in/ashikahameds)
- **GitHub**: [github.com/8k240hz](https://github.com/8k240hz)

**For issues:** Use GitHub Issues tab

**For questions:** Start a GitHub Discussion

---

<p align="center">
  <sub>Built with ❤️ for the cybersecurity community</sub>
  <br>
  <sub>⭐ Star this repo if you found it helpful!</sub>
</p>

<p align="center">
  <a href="#-table-of-contents">Back to Top</a>
</p>