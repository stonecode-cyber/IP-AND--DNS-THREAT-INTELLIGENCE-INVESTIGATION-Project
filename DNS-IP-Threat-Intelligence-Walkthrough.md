**### Common DNS attack techniques.**
**CDN Abuse**
Attackers route malicious traffic through legitimate CDNs like Cloudflare, Akamai, or Fastly to hide the real origin server. If an A record points to a CDN range, the IP itself won't tell you much, since the same IP can front thousands of legitimate and malicious services simultaneously.

**Typosquatting**
Domains like  micros0ft[.]net rely on visual similarity to trick users. Treat any look-alike of a known brand as high risk. Note that companies can register obvious typos of their own domain defensively, so a typosquat resolving to the legitimate brand is not necessarily malicious.

**IDN Attacks**
Domain names allow non-ASCII characters, which adversaries abuse by substituting Cyrillic or Greek letters that look identical to Latin ones. For example, tryhаckme[.]com uses a Cyrillic "а" in place of the Latin one. The domain looks the same, but resolves entirely differently. When in doubt, convert the domain to its Punycode representation (the xn-- form) using a tool like [punycoder.com](https://www.punycoder.com/). If the result starts with xn--, the domain contains non-ASCII characters and needs a closer look.

**Resolving dns domain
A/AAAA RECORD: This match the domain with IPV4 or ipv6 addresses.
TXT RECORD: This keep  the text record of the domain
RDAP/WHOIS: . It reveals information such as the registrar, registration, and expiry dates, and, most importantly, the domain's age.**


**### PRACTICAL TASK** 

**On June 1, 2026, the SIEM raises a critical alert pointing to the domain purematrixa[.]com
TASK 1: As an L1 analyst, Which CDN does the purematrixa[.]com domain use?**

For this task i make use of the tools[ nslookup](https://www.nslookup.io/) in the investigation and this reveal the  content delivery netwrok(CDN) domain used to be **_cloudflare_**  as shown in the screenshot below:

<img width="510" height="377" alt="dns investigation practice" src="https://github.com/user-attachments/assets/8cc5d4b7-d0a0-407b-85f1-38d952d29bfa" />

**According to the report, how old was the domain when SIEM raised an alert?**
Answer Example: 2 years old

Inn this task i make use of the [WHOis](https://whois.domaintools.com/) which reveled that the domain was created on the 31st may 2026 while the  SIEM alert was 1st June 2026  as shown in the screenshot below:

<img width="577" height="420" alt="threath 1" src="https://github.com/user-attachments/assets/95e5f26f-4df6-4e08-9581-cff711c83934" />

IP ADRRESS INVESTIGATION:

All EDR, workstations, SIEM use Ip address. In order to investigate IP address we ca make uyse to tools like:

[AbuseIPDB](https://www.abuseipdb.com/): To see if the IP was involved in any port scans or brute-force attacks
[VirusTotal](https://www.virustotal.com/): To get the overall IP reputation and read its community comments.

**Autonomous System(AS)**: is a collection of IP prefixes under a single organization's control. Each AS is assigned a unique number (ASN). We can investigate ASN  with [BGP.Tools](https://bgp.tools/). This  gave me comprehneice detail about the ASN such as

Typer of ASN are:

**Residential ASNs:** Alerts on these may indicate VPN usage or compromised consumer devices.
Example: AS124888 (Vodafone)
**Server Hostings:** The most risky role, as it is often used by adversaries to distribute malware.
Example: AS215439 (PLAY2GO)
**Cloud/CDN ASNs:** Used by both legitimate services and adversaries, needs deeper analysis.
Example: AS16509 (Amazon AWS)

**Geolocation Enrichment:**: This help in investigating geo location  especially when investivgating Anomalous logons and network analysis.

Tools to investigate Anomlous location are:
 [ipinfo.io](https://ipinfo.io/) 
[iplocation.net](https://iplocation.net/).

**### Practice Exercise:**

**An alert appears, now pointing to 2[.]58[.]56[.]50, a potential C2 server address.**

**TASK 1: What country does the malicious IP resolve to?**
In this task, i use virusTotal  for the investigation and this reval the location of the IP Address to be Netherland as shown in the screenshot below:

<img width="959" height="423" alt="GEOLOCATION TASK 1" src="https://github.com/user-attachments/assets/cd8644da-294a-4170-a433-7494bcba6e88" />

**TASK 2: What C2 server is hosted behind the IP?**
Looking at the community commnet i found out the c2 server the malware belong to is the **_Remcos_** 

<img width="912" height="353" alt="GEOLOCATION TAK 2" src="https://github.com/user-attachments/assets/e6e93994-0a30-4d68-87dc-842417d4e14c" />

**TASK 3: What Autonomous System does the IP belong to? (Full name)**

<img width="941" height="410" alt="GEOLOCATION TAK 3" src="https://github.com/user-attachments/assets/3fdd0bf5-37f2-417b-abee-286be0eff758" />

As shown above the anomalous system the  ip belong to is the  **1337 Services GmbH**

TASK 4: What two tags does BPG.Tools attribute to the ASN? (Tag1, Tag2)
In this task, i make use of the [bgptools](https://bgp.tools/) which reveal the tags to be 
**_Server Hosting and Tor Services_** As shown in the screenshot below:

<img width="294" height="326" alt="Geolocation Tsk 3" src="https://github.com/user-attachments/assets/6e4e78d4-9b73-49dd-a6a6-d04248614912" />


**EXPOSED SERVICES:**

Knowing  exposed service is an important step in investigating and assessing system and Network. Let look at it from two different perspective,  first is when you're looking at a victim's public IP address and trying to figure out how the attacker got in. If SSH is exposed, The second is when you look up the attacker's IP. If it runs outdated services or has RDP exposed.

**### TOOLS FOR EXPOSES SERVICES**
[Shodan](https://www.shodan.io/) is an important tool for IP address analysis. By indexing internet-connected devices and services, Shodan provides detailed information about open ports, running services, and system configurations.

[Censys.io](https://platform.censys.io/home) can be a good alternative to Shodan,  as it shows exposed services even on non-standard ports and provides some advanced search capabilities.
[crt.sh](https://crt.sh/) to look at TLS certificate information as a gold mine for enrichment. we can also investigate the certificates with Censys or [SSL Shopper](https://www.sslshopper.com/ssl-checker.html).

**PRACTICE EXRCISE**

**This time, you are asked to help with a deeper investigation of 64[.]89[.]160[.]44.
The IP is clearly malicious, but the CTI team wants to get more context on the IP's role.
TASK 1:What remote access service is exposed?**

In this task, i make use of Shodan to inmvetigate the IP addresss, This reveal many expose services but  for the sake of tis task i consder the remote access, as we can see in the screenshot below ppo**_rt 3389 is open in which  is RDP port_**

<img width="949" height="419" alt="Open service task 1" src="https://github.com/user-attachments/assets/48d68283-4a31-4c5b-a596-11dd678da336" />

**TASK 2:How many ports have been identified as open on the server?**

In this task, i make use of the **_censys.io_** which reveal the number of open service to be 9 as shown innthe screenshot below:

<img width="959" height="485" alt="OPen service task 2" src="https://github.com/user-attachments/assets/710c9b43-85b4-4f8c-b185-4bb43e475486" />

**TASK 3: One of the exposed services leaks an active C2 server!
What is the name of that C2**
In this task, i use VirusTotal community relation for this investigation, whicb reveal that **_AsyncRAT_**   was found as shown in the screenshot below:

<img width="693" height="254" alt="Opne servicee task 3" src="https://github.com/user-attachments/assets/6c8ffed3-ceaf-4262-9014-ac269648821f" />|

**TASK 4: For how many days is the C2 server's certificate valid?**
In this tsk, i made use of censys which reveal the certificate validity to be 3935 s shown in the screenshotb below

<img width="561" height="395" alt="Opeb service task4" src="https://github.com/user-attachments/assets/b1f882ca-b54b-4fe5-bc0a-b2851d7cb80f" />

**### VPN Detection**
With the use of VPN threat actor can logging into a network making use of a location that an inexperience analyst will  believe it wa an legitimate logon . example of the VPN are the  ProtonVPN, NordVPN, and dozens of others make it trivial to fake any location in the world.

There are tool that could be use to detect the real location an labeling vpn IP2Proxy and Spur

[IP2Proxy](https://www.ip2proxy.com/) and [Spur](https://spur.us/) are two essential resources for labeling VPN, proxy, and Tor exit nodes. it alwasy a best practuce to integrate this into an organisation SIEM

so far i have state workflow as a SOC analys below:

**Investigate the domain**

- Does it "look" legit? Does it remind you of typosquatting?
- What is its reputation? Is it a known malicious domain?
- When was it registered? If it's new, that's suspicious.
- Resolve the domain to IP and investigate the IP.

**Investigate the IP**

- Is it a CDN range? If yes, no need to investigate further.
- What is its reputation? Use VirusTotal, AbuseIPDB, etc.
- Where is it located? Is it a VPN node? How does it match the alert?
- (Example: US-based user is not expected to log in from Asia)
- What AS type does it belong to? How does it match the alert?

**### PRACTICAL SCENERIO**

An APT group has just struck your company, and the Incident Response team is working through it. As an L1 analyst, you've volunteered to help and have been tasked with gathering everything you can on a malicious domain and identifying the infrastructure the malware relies on. The domain is:

raytracingengine[.]com

**TASK 1:  What IP does the domain resolve to?**

To  get the detail information about the domain IP, i  make use of the Nslookup.io tool which reveal the IP address to be  **_35.188.105.97_**  as shown in the screenshot below:

<img width="382" height="313" alt="OPEN SERVICE CHALLENGE TASK 1" src="https://github.com/user-attachments/assets/5552ec38-3ff2-403a-89a1-8f90924b809e" />

**TASK 2: What cloud provider did the attacker use?**
As shown below in our nslookup the attacke makd use of **_GOOGLE CLOUD_**

<img width="340" height="305" alt="OPEN SERVICE CHALLENGE TASK 2" src="https://github.com/user-attachments/assets/725d43b1-363e-4de5-9eaf-34171f195a20" />

**TASK 3; What country is the malicious server located in?**
As shown innthe nslookup screenshot below th erver was located in the United states:

<img width="340" height="305" alt="OPEN SERVICE CHALLENGE TASK 3" src="https://github.com/user-attachments/assets/b64d8924-ce41-45a8-a64f-dc3b01f6b0bb" />

**TASK 4: When was the malicious domain name created?**
For this task i make use of  the whois.io whic h reveal the domain was created on the  **_21-02-2026_**
as shown in the screenshot below:

<img width="703" height="413" alt="OPEN SERVICE CHALLENGE TASK 4" src="https://github.com/user-attachments/assets/b1c14b06-80a9-4646-a703-847c7b11db20" />

TASK 5:According to the exposed service, what is the attack server's OS?
AS shown belown in the censys sreenshot the attacke operating system in Linux 

<img width="626" height="319" alt="OPEN SERVICE CHALLENGE TASK 5" src="https://github.com/user-attachments/assets/975631eb-9b60-4dce-a899-228df5a7412c" />


