
## DNS, IP Address & Exposed Services Investigation

### Table of Contents
1. [Project Overview](#project-overview)
2. [Key Investigations](#key-investigations)
3. [Tools & Technologies](#tools--technologies)
4. [Lab Walkthrough](#lab-walkthrough)
5. [Conclusion](#conclusion)

### 1. Project Overview

This project involved investigating suspicious domains, IP addresses, ASNs and exposed network services using threat intelligence tools.

The objective was to understand how SOC analysts enrich alerts, identify suspicious infrastructure and investigate potential Command and Control (C2) activity.

### 2. Key Investigations

**DNS Investigation**
- Investigated CDN abuse, typosquatting and IDN attacks.
- Analysed DNS records and domain registration dates.
- Investigated `purematrixa.com`, which resolved through Cloudflare.

**IP & ASN Investigation**
- Investigated IP reputation, geolocation and ASN ownership.
- Identified Remcos-associated infrastructure at `2.58.56.50`.
- Identified ASN tags: Server Hosting and Tor Services.

**Exposed Services Investigation**
- Analysed IP `64.89.160.44`.
- Identified RDP on port `3389` and nine open ports.
- Identified AsyncRAT as the C2 framework.

**VPN & Proxy Detection**
- Used IP2Proxy and Spur to investigate VPN, proxy and Tor infrastructure.

**Domain Investigation**
- Investigated `raytracingengine.com`.
- Identified IP `35.188.105.97`, hosted on Google Cloud.

### 3. Tools & Technologies

- VirusTotal
- AbuseIPDB
- BGP.Tools
- Shodan and Censys
- WHOIS / RDAP
- nslookup.io
- ipinfo.io
- crt.sh
- IP2Proxy
- Spur

### 4. Lab Walkthrough

See the detailed practical investigation, screenshots and findings:

[DNS-IP-Threat-Intelligence-Walkthrough.md](https://github.com/stonecode-cyber/IP-AND--DNS-THREAT-INTELLIGENCE-INVESTIGATION-Project/blob/main/DNS-IP-Threat-Intelligence-Walkthrough.md)

### 5. Conclusion

This project strengthened my practical understanding of threat intelligence, IP enrichment, DNS investigation and exposed-service analysis.

**Key takeaway: Effective threat intelligence requires correlating multiple sources to understand suspicious infrastructure and potential threats.**
