# DC-2 – VulnHub Write-up

## 1. Lab Information

DC-2 is a beginner-level Boot2Root virtual machine available on VulnHub. The machine is designed to help beginners understand the basics of penetration testing, including network reconnaissance, web application enumeration, initial access and privilege escalation.

- **Platform:** VulnHub
- **Machine Name:** DC-2
- **Difficulty:** Beginner
- **Category:** Boot2Root
- **Status:** Completed with walkthrough assistance

## 2. Introduction

DC-2 was one of the machines I worked on as part of my practical cybersecurity learning journey.

The main objective was to explore the target machine, identify its running services, investigate the web application, gain initial access and eventually obtain root privileges.

This lab provided practical exposure to web enumeration and Linux privilege escalation.

## 3. Methodology

### 3.1 Reconnaissance

The first stage involved identifying the target machine on the network and understanding its basic network information.

### 3.2 Port Scanning

Nmap was used to identify open ports and discover the services running on the target machine.

```bash
nmap -sC -sV -p- <TARGET-IP>
```

This helped identify services that could be investigated further.

### 3.3 Enumeration

The web application was investigated to understand its structure and identify potentially useful information.

Since the machine uses WordPress, WPScan can be used to enumerate WordPress users.

```bash
wpscan --url http://dc-2/ -e u
```

CeWL can also be used to generate a custom wordlist from the website's content.

```bash
cewl http://dc-2/ -w passwords.txt
```

### 3.4 Initial Access

The next stage involved investigating the available SSH service and using discovered credentials to obtain access to the target machine.

The SSH service was available on a non-standard port.

```bash
ssh <USERNAME>@<TARGET-IP> -p 7744
```

### 3.5 Privilege Escalation

After gaining initial access, the restricted shell environment and available user permissions needed to be investigated.

The privilege escalation stage involved exploring the system's configuration and identifying an opportunity to obtain higher privileges.

The final objective was to gain root access to the machine.

**Note:** The methodology above is a reconstructed summary. The exact commands and exploitation sequence should be verified against the walkthrough before being presented as the steps personally performed.

## 4. Tools Used

- **Kali Linux:** Used as the penetration testing environment.
- **Nmap:** Used for network scanning and service identification.
- **WPScan:** Used for WordPress enumeration.
- **CeWL:** Used for generating custom wordlists.
- **SSH:** Used to connect to the target machine.
- **Linux Terminal:** Used for interacting with the target system.

## 5. Key Learnings

Through this lab, I gained an understanding of:

- Network reconnaissance and port scanning.
- Identifying services running on non-standard ports.
- WordPress enumeration using WPScan.
- Generating custom wordlists using CeWL.
- Understanding restricted Linux shells.
- Basic Linux privilege escalation concepts.
- The importance of enumeration during penetration testing.

## 6. Personal Experience

I completed DC-2 with walkthrough assistance. Although I needed guidance during the process, the lab helped me understand how web enumeration, initial access and privilege escalation are connected.

I also realised the importance of understanding each command instead of simply following instructions.

I plan to revisit this machine and reproduce the steps independently to improve my practical skills.

## 7. Conclusion

DC-2 was a useful beginner-level lab that introduced me to WordPress enumeration and Linux privilege escalation.

It helped me understand the importance of proper reconnaissance and enumeration before attempting exploitation.

This lab was another step in developing my practical VAPT skills.

---

**Disclaimer:** This write-up is for educational purposes only. All activities were performed in an authorised lab environment.
