# Kioptrix: Level 1 – VulnHub

## 1. Lab Information

Kioptrix: Level 1 is a beginner-level Boot2Root machine hosted on VulnHub. It is designed to introduce beginners to practical penetration testing. The machine was completed with the assistance of a video walkthrough. The main objective was to identify vulnerabilities, gain initial access to the target system, and obtain root privileges.

## 2. Introduction

Kioptrix Level 1 is a vulnerable Linux virtual machine created for practicing penetration testing techniques.

The challenge involves discovering open ports, identifying running services, investigating potential vulnerabilities, exploiting a weakness, and gaining root access.

This was one of my early practical experiences with Linux penetration testing.

## 3. Methodology

### Step 1: Reconnaissance

The first step is to identify the target machine on the local lab network and determine its IP address.

### Step 2: Port Scanning

Nmap is used to discover open ports and identify the services running on the target.

```bash
nmap -sV -sC <TARGET-IP>
```

The scan helps identify available services and their versions for further investigation.

### Step 3: Enumeration

After identifying the open ports, the next step is to investigate the discovered services and look for potentially vulnerable software versions or configurations.

### Step 4: Vulnerability Analysis

Research the identified services to understand whether known vulnerabilities exist.

Potential vulnerability areas associated with Kioptrix Level 1 include:

- OpenSSL / mod_ssl vulnerabilities
- Samba vulnerabilities

The exact vulnerability and exploitation path used in my walkthrough are yet to be verified.

### Step 5: Exploitation

The exploitation phase involves investigating the identified vulnerability and reproducing the exploitation method demonstrated in the walkthrough.

### Step 6: Privilege Escalation

After gaining initial access, the next objective is to obtain root privileges and verify administrative access to the target machine.

The exact privilege escalation technique will be added after reconstructing the walkthrough.

## 4. Tools Used

- Kali Linux
- Nmap
- Linux Terminal
- Vulnerability research resources

## 5. Key Learnings

Through this lab, I was introduced to:

- Basic network reconnaissance.
- Identifying open ports and running services.
- Service enumeration.
- Understanding known software vulnerabilities.
- Basic exploitation methodology.
- Linux privilege escalation concepts.

## 6. Personal Experience

This was one of my first Boot2Root machines. I completed it with the assistance of a video walkthrough.

Although I needed guidance during the exploitation process, the lab helped me understand how reconnaissance, enumeration, vulnerability identification, and exploitation work together during a penetration testing engagement.

I plan to revisit this machine and reproduce the entire process independently to strengthen my practical understanding.

## 7. Conclusion

Kioptrix Level 1 was an important starting point in my hands-on cybersecurity journey. It introduced me to the basic methodology of Linux penetration testing and helped me understand the importance of proper enumeration before attempting exploitation.

**Disclaimer:** This lab was performed in an authorized, isolated virtual environment for educational purposes only.

**Reference:** [Kioptrix Level 1 walkthrough](https://youtu.be/31lfTFwg0QM)
