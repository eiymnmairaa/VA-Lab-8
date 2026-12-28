# IKB21403 – Vulnerability Analysis
# Doomsday CTF Lab: Network Reconnaissance and Vulnerability Assessment


- **Student Name:** [Iman Humairaa Binti Mohd Haz Hairul]
- **Student ID:** [52215125995]
- **Class:** L01-B01
- **Lab Platform:** VulnHub - Doomsday
- **Attacker Machine:** Kali Linux (VirtualBox)

---

## 1. Introduction

This report documents practical work on the Doomsday CTF virtual machine environment for Vulnerability Analysis. The purpose of this lab was to practise the early stages of a vulnerability assessment: setting up the virtual network and identifying the machines, then scanning the target and checking the services and web application that were available. 

Kali Linux was used as the attacker machine and the Doomsday virtual machine as the lab target. Checks were carried out inside VirtualBox and kept within the host-only lab network. The figures in this report show the configuration and the reconnaissance and enumeration work completed. 

At this stage, the evidence collected covers host discovery, port scanning, service detection, and web and basic web-security enumeration. No exploitation result, recovered flag, or proof that the Doomsday device was deactivated is included, as that work falls outside the scope of this enumeration-stage report.

---

## 2. Lab Objectives

The main objectives of this practical ware:

- onfigure the VirtualBox network so the lab machines can communicate privately. 
- Identify the active machines on the host-only network.
- Determine which ports are open, closed or filtered on the target. 
- Identify the services and versions running on the target. 
- Inspect the web server and enumerate directories that may need further investigation. 
- Run basic web security checks and record what they reveal. 
- Record the findings and explain what they mean from a vulnerability-assessment point of view. 

---

## 3. Lab Environment

| Component | Details |
|---|---|
| Attacker | Kali Linux running in VirtualBox |
| Target | VulnHub Doomsday Virtual Machine |
| Virtual Network | VirtualBox Host-only Adapter |
| Host-only Subnet | 192.168.56.0/24 |
| Host-only Adapter address | 192.168.56.1 |
| DHCP Server address | 192.168.56.100 |
| DHCP address Range | 192.168.56.101 - 192.168.56.254 |
| Kali host-only address observed | 192.168.56.102 |
| Target Address | 192.168.56.105 |

The Host-only Adapter was used to keep communication between the virtual machines on a private VirtualBox network. The DHCP server was enabled and configured with the address range shown above. Kali also had a second network interface for its normal NAT connection, while the host-only interface was used for communication with the lab machine. 

---

## 4. Tools Used

| Tool / Command | Purpose |
|---|---|
| VirtualBox | Run Kali Linux and Doomsday virtual machines |
| `ip a` | Check the IP addresses assigned to kali's network interfaces |
| `ping` | Test basic connectivity to the target |
| Nmap | Discover hosts and scan ports and services |
| WhatWeb | Identify basic web-server and website information |
| Gobuster | Enumerate common  web directories and files |
| `curl -i` | Inspect the HTTP response headers and page content |
| Nikto | Check the web server for common configuration issues |

---

## 5. Network Configuration and Host Discovery

The VirtualBox Host-only Network was configured with adapter address 192.168.56.1/24, and the DHCP server was enabled with a pool from 192.168.56.101 to 192.168.56.254. 

After starting the virtual machines, the attacker machine’s network interfaces were checked with the ip a command. The host-only interface (eth0) was assigned 192.168.56.102/24, confirming the attacker machine was correctly placed on the lab subnet alongside the target. 

```bash
ip addr
```

<img width="789" height="403" alt="image" src="https://github.com/user-attachments/assets/56dd9f29-d743-48ed-a820-dc319afe6294" />

*Figure 1. VirtualBox Host-only Network and DHCP server configuration.*

*Figure 2. Output of ip a showing the Kali host-only interface address.* 

---

## 6. Connectivity Checks

The ping command was used to confirm basic reachability of the target before scanning, using ping -c 4 192.168.56.105. 

```bash
ping -c 4 192.168.56.105
```
The target responded successfully, with 0 percent packet loss and roughly 1-2ms latency, confirming it was live and reachable over the host-only network. 

<img width="592" height="194" alt="image" src="https://github.com/user-attachments/assets/4a0664f3-7d9b-419d-bc29-d8da2414b876" />

*Figure 3. Successful ping response from the target host.*

---

## 7. Port and Service Enumeration

An initial full-range TCP port scan was run to avoid missing services outside Nmap’s default top-1000 ports, using nmap -p- -T4 192.168.56.105. 

```bash
nmap -p- -T4 192.168.56.105
```

Four open ports were identified: 22, 80, 110 and 30109. A follow-up scan added service and version detection and default scripts, using nmap -sV -sC -p 22,80,110,30109 192.168.56.105. 

```bash
nmap -sV -sC -p 22,80,110,30109 192.168.56.105
```
<img width="352" height="127" alt="figure 3" src="https://github.com/user-attachments/assets/04b0564e-5760-4bbb-852c-5f17efbaa8c4" />

*Figure 4. Full-range Nmap port scan showing the four open ports.*


<img width="379" height="314" alt="figure 4" src="https://github.com/user-attachments/assets/696f747c-c262-4054-b627-751a0e38a9ed" />

<img width="384" height="114" alt="figure 5" src="https://github.com/user-attachments/assets/6033f902-e362-42b2-82e3-64e4627b3d40" />

*Figure 5. Nmap service and version detection output.* 

|Port |State |Service / information observed |
|---|---|---|
|22/tcp | Open | SSH - OpenSSH 7.9p1 Debian 10+deb10u1 | 
|80/tcp | Open | HTTP - Apache httpd 2.4.38 Debian; page title The Stheno Corporation |
|110/tcp | Open | POP3 - responds +OK POP3 server ready; Nmap could not fully identify the exact implementation |
|30109/tcp | Open | Unidentified by Nmap - replies Verison Out Of Date (sic) to generic probes; service fingerprint submitted to Nmap but not matched to any known signature |

Nmap’s own output noted that the services on ports 110 and 30109 were unrecognized despite returning data, meaning both ports are active and responsive but do not match any service Nmap’s database can identify by signature alone. Port 30109 in particular appears to be a custom, non-standard service, given its unusual canned reply and the apparent typo in the banner text.

---

## 8. Web Server Enumeration

The web application on port 80 was reached via curl -i and a browser. The home page displayed a countdown screen headed Time until Doomsday Device is activated, with the title The Stheno Corporation, matching Nmap’s http-title fingerprint. Reviewing the page source showed the countdown logic was entirely client-side JavaScript (a file at resources/countdown.js reading a hidden, initially empty input field), with no server-side endpoint behind the display.

<img width="401" height="249" alt="figure 6" src="https://github.com/user-attachments/assets/2256ba50-bffb-483c-8cc8-06f3a25cf8ae" />

*Figure 6. The Doomsday countdown web page as displayed in the browser.* 

Directory and file enumeration was then run with gobuster, using gobuster dir -u http://192.168.56.105/ -w /usr/share/wordlists/dirb/common.txt -x php,txt,html. 

```bash
gobuster dir -u http://192.168.56.105/ -w /usr/share/wordlists/dirb/common.txt -x php,txt,html 
```
The scan reported several paths of interest, in addition to standard Apache 403 responses for .htaccess and .htpasswd variants: 

<img width="512" height="206" alt="figure 7" src="https://github.com/user-attachments/assets/1d44b54d-be15-47db-8eab-fcae6e5a68bf" />

*Figure 7. gobuster directory enumeration results.*

- /login/ - a custom login portal, with a username/password form posting to index.php 
- /phpmyadmin/ - phpMyAdmin, version 4.6.6deb4, disclosed in the page’s own JavaScript 
- /resources/ - static assets referenced by the home page (fonts, images, countdown.js) 
- /flag.php - present but returned an empty 200 response at this stage 
- /javascript/ - an empty directory listing 

The /login/ portal displayed a simple HTML form (Username and Password fields posting to index.php) with no visible hints in its source, and returned a generic Username/Password Does not exist message on an unauthenticated request. The /phpmyadmin/ page returned a standard phpMyAdmin login screen; its page source disclosed the exact version string PMA_VERSION 4.6.6deb4, which is useful for later checking against known advisories for that version line, though no such check was carried out as part of this enumeration-stage work.

<img width="520" height="335" alt="figure 8" src="https://github.com/user-attachments/assets/3cb7371c-8a56-42a2-befc-30c563c22f74" />

*Figure 8. The /login/ portal form.* 

*Figure 9. The phpMyAdmin login page, showing the disclosed version string.* 

---

## 9. Basic Web Security Checks

WhatWeb was run against the web server to collect basic fingerprinting information, using whatweb http://192.168.56.105. It confirmed Apache 2.4.38 on Debian and the page title The Stheno Corporation, consistent with the Nmap results. 

```bash
whatweb http://192.168.56.105
```
<img width="363" height="82" alt="figure 9" src="https://github.com/user-attachments/assets/f33b0b1b-4eb6-4bca-af1b-80da83617234" />

*Figure 10. WhatWeb output.* 


Nikto was then run for a basic web server security check, using nikto -h http://192.168.56.105. The scan took approximately 13 minutes and reported 8 items on the target.

```bash
nikto -h http://192.168.56.105
```

|No.| Nikto finding | 
|---|---|
|1 | Anti-clickjacking X-Frame-Options header not present |
|2 | X-Content-Type-Options header not set | 
|3 | Apache/2.4.38 appears outdated (current at the time was at least Apache/2.4.54) |
|4 | PHPSESSID cookie on /login/ created without the HttpOnly flag | 
|5 | Uncommon header x-ob_mode found on /phpmyadmin/changelog.php | 
|6 | Apache default file /icons/README found |
|7 | /phpmyadmin/ directory confirmed | 
|8 | Server returns a valid response to junk HTTP methods, which may cause false positives in other tools |

<img width="437" height="238" alt="figure 10" src="https://github.com/user-attachments/assets/84134399-8e44-4750-984c-dcbd5228861e" />

*Figure 11. Nikto scan output.* 

---

## 10. Findings and Initial Analysis

Based on the scans and checks completed, the following findings were recorded: 

| No. | Finding | Evidence / Observation | Initial interpretation |
|---|---|---|---|
| 1 | Multiple services are exposed | SSH, HTTP, POP3 and an unidentified service were all open on 192.168.56.105 | Each exposed services the attack surface and should be reviewed individually |
| 2 | A custom, unidentified service listens on port 30109  | Nmap reported the port as open but could not match it to a known service signature; it returns a fixed Version Out Of Date reply | Further protocol-level investigation is requaried before its purpose or risk can be assessed | |
| 3 | Web server andapplication versions are disclosed | Apache 2.4.38 and Debian in HTTP reponses; phpMyAdmin 4.6.6deb4 in its page source | Version banners can help identify software that may need patch verification againts known advisories |
| 4 | Sensitive-looking web paths are discoverable | gobuster found /login/, /phpmyadmin/ and /resources/, among others | These paths should be reviewed for access control and unnecessary exposure before any further testing |
| 5 | The countdown pages's logic is entirely client-side | Review of the page source and resources/countdown.js showed no server-side endpoint behind the displayed timer | The feature is cosmetic and does not by itself expose additional attack surface |
| 6 | Several recommended HTTP security headers are  missing | Nikto reported missing X-Frame-Options and X-Content-Type-Options headers| The web configuration could be improved,although missing headers alone do not confirm an exploitable vulnerability |
| 7 | A session cookie lacks the HttpOnly flag | Nikto reported PHPSESSID on /login/ created without HttpOnly | This increases risk if a client-side scripting vulnerability were later found on the same page |

---

## 11. Limitations

There are several limitations in the evidence and scope of this report:

- The custom service on port 30109 was identified as open but not analysed at the protocol level; its exact purpose, authentication method and any vulnerabilities remain unconfirmed.
- The POP3 service on port 110 was identified as open and responsive, but its spesifics implementation was not fingerprinted by Nmap and was not probed futher.
- Directory enumaration identified discoverable paths such as /login/ and /phpmyadmin/, but this does not by itself demostrate that those paths allow unauthorised access or are exploitable.
- phpMyAdmin's disclosed version (4.6deb4) was noted but not checked againts vulnerability databases as part of this stage.
- Nikto's findings (missing headers, the cookie flag) idicate configuration weaknesses but were not tested for actual exploitability.
- No exploitation, credential testing, privilege escalation, or flag retrieval is included in this report; all findings here are pre-exploitation observations only.
These limitation matter because a scan or enumaration result is only an indiction that something may need futher checking. It should not be treated as proof of an exploitable vulnerability until that next stage of testing is carried out.
---

## 12. Conclusion

This practical configured a VirtualBox host-only network to connect the Kali machine with the Doomsday lab environment, identified the active target host, checked network interfaces and routes, and used Nmap to investigate the target’s services. The web page was then inspected, WhatWeb and curl were used to collect HTTP information, gobuster was used to find directories, and Nikto was run for basic web-server checks.

The target exposed SSH, HTTP and POP3, as well as a custom, unidentified service on port 30109. The web server disclosed its own and phpMyAdmin’s version strings, several web paths of interest were discoverable, and several recommended security headers were reported missing. These results give a clear starting point for further investigation, but they do not prove that the identified items can be exploited.

Overall, this lab helped practise the reconnaissance and enumeration stages of vulnerability assessment and reinforced why findings at this stage need to be verified before being described as confirmed vulnerabilities.

---

## 13. References

- [VulnHub - Doomsday](https://www.vulnhub.com/entry/doomsday-1,413/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Gobuster - GitHub](https://github.com/OJ/gobuster)
- [Nikto - GitHub](https://github.com/sullo/nikto)
- [WhatWeb - GitHub](https://github.com/urbanadventurer/WhatWeb)

---
