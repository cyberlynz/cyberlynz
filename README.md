<div align="center">

<img src="./profile/banner.svg" alt="Lynx: cybersecurity, pentesting, SOC, homelab" width="100%"/>

# 👋 Hey, I'm Collins aka **Lynx**

**Aspiring Junior Penetration Tester · Red Team · Web App Security · TryHackMe Top 3%**

I break things in authorized labs, work out why, and write up how to fix them.

[![GitHub](https://img.shields.io/badge/-GitHub-0F172A?style=for-the-badge&logo=github&logoColor=2DD4BF)](https://github.com/cyberlynz)
[![TryHackMe](https://img.shields.io/badge/-TryHackMe-0F172A?style=for-the-badge&logo=tryhackme&logoColor=2DD4BF)](https://tryhackme.com/p/cyberlinx)

![Kali Linux](https://img.shields.io/badge/-Kali_Linux-0F172A?style=for-the-badge&logo=kalilinux&logoColor=2DD4BF) ![Linux](https://img.shields.io/badge/-Linux-0F172A?style=for-the-badge&logo=linux&logoColor=2DD4BF) ![Python](https://img.shields.io/badge/-Python-0F172A?style=for-the-badge&logo=python&logoColor=2DD4BF) ![Bash](https://img.shields.io/badge/-Bash-0F172A?style=for-the-badge&logo=gnubash&logoColor=2DD4BF) ![Burp Suite](https://img.shields.io/badge/-Burp_Suite-0F172A?style=for-the-badge&logo=burpsuite&logoColor=2DD4BF) ![Metasploit](https://img.shields.io/badge/-Metasploit-0F172A?style=for-the-badge&logo=metasploit&logoColor=2DD4BF) ![Wireshark](https://img.shields.io/badge/-Wireshark-0F172A?style=for-the-badge&logo=wireshark&logoColor=2DD4BF) ![Docker](https://img.shields.io/badge/-Docker-0F172A?style=for-the-badge&logo=docker&logoColor=2DD4BF) ![Git](https://img.shields.io/badge/-Git-0F172A?style=for-the-badge&logo=git&logoColor=2DD4BF)

**Jump to:** [🧭 At a glance](#glance) · [🧪 Lab stack](#lab) · [📊 Stats](#stats) · [🐧 Projects](#projects)

</div>

## <a name="glance"></a><img src="./profile/bar.svg" height="22" alt=""> At a glance

**Experience**

Ethical Hacking Intern at TechBiz Academy (completed 2026), Cybersecurity and Ethical Hacking Intern at NETWORKWALKS (remote, 2026) and cybersecurity trainee at TS Academy (2026).

**What I do**

Reconnaissance, enumeration, web application testing and vulnerability assessment, with risk-rated findings and remediation advice. SOC skills on the side.

**Working towards**

A junior penetration tester or red team role, and responsible bug bounty work.

**Practice**

Over 160 TryHackMe rooms completed.

**Certificates**

Cybersecurity, TS Academy (2026). Introduction to Cybersecurity, Cisco (2026).

## <a name="lab"></a><img src="./profile/bar.svg" height="22" alt=""> My Home Lab Stack

This is where I practise attacks on machines I'm allowed to break, work out what happened and write it up. It all runs on one desktop, so I make 16 GB of RAM count.

### 🖥️ Host and virtualisation

- **Host:** Windows desktop with 16 GB RAM
- **Hypervisor:** VirtualBox, running an isolated lab network ([setup write-up](https://github.com/cyberlynz/NETWORKWALKS-B083-WK1-PM1-CYBERSECURITY-LAB-SETUP))

### ⚔️ Attack box

- **OS:** Kali Linux virtual machine
- **Recon and scanning:** Nmap, Zenmap, Gobuster, whois, WhatWeb, dnsrecon ([recon write-up](https://github.com/cyberlynz/B083-W2-PM1-FOOTPRINTING-RECONNAISSANCE))
- **Web testing:** Burp Suite, SQLMap, Nikto
- **Exploitation and passwords:** Metasploit, Hydra, John the Ripper

### 🎯 Targets

- **Metasploitable 2:** service enumeration and exploitation practice
- **DVWA:** SQL injection, cross-site scripting and authentication testing ([lab notes](https://github.com/cyberlynz/TECHBIZ))

### 🛡️ SOC and monitoring

- **Wazuh:** SIEM practice, including fixing an indexer that would not start (memory settings, JVM heap, service timeout)
- **Also used in training:** Splunk, Microsoft Sentinel, Suricata, Wireshark, Nessus, VirusTotal

### 🤖 AI security

- **[AI Red Teamer](https://github.com/cyberlynz/Ai-RED-TEAMER):** labs on prompt injection, RAG exploitation, multi-agent and supply chain attacks
- **In progress:** PentestGPT on Kali with a free local Ollama model

## <a name="stats"></a><img src="./profile/bar.svg" height="22" alt=""> GitHub Stats

<div align="center">
  <img width="48%" alt="GitHub stats" src="./profile/stats.svg"/>
  <img width="48%" alt="Most used languages" src="./profile/top-langs.svg"/>
</div>
<div align="center">
  <img width="96%" alt="Contribution streak" src="./profile/streak.svg"/>
</div>

## <a name="projects"></a><img src="./profile/bar.svg" height="22" alt=""> Featured Security Work

<div align="center">

<a href="https://github.com/cyberlynz/TECHBIZ"><img src="./profile/tiles/techbiz-basic-pentesting.svg" width="48%" alt="TechBiz Academy — Basic Pentesting capstone"/></a>
<img src="./profile/tiles/apex-legacy-systems.svg" width="48%" alt="TS Academy — legacy systems capstone"/>
<a href="https://github.com/cyberlynz/NETWORKWALKS"><img src="./profile/tiles/mediroza-assessment.svg" width="48%" alt="Mediroza General Hospital assessment"/></a>
<a href="https://github.com/cyberlynz/Collins/tree/main/TryHackMe-Writeups"><img src="./profile/tiles/tryhackme-writeups.svg" width="48%" alt="TryHackMe writeups"/></a>
<a href="https://github.com/cyberlynz/NETWORKWALKS"><img src="./profile/tiles/networkwalks-internship.svg" width="48%" alt="NETWORKWALKS internship portfolio"/></a>
<a href="https://github.com/cyberlynz/Ai-RED-TEAMER"><img src="./profile/tiles/ai-red-teamer.svg" width="48%" alt="AI Red Teamer security project"/></a>

</div>

**TechBiz Basic Pentesting capstone:** completed an authorised TryHackMe Basic Pentesting assessment. The documented work covered version disclosure, a development directory exposure, SMB username enumeration, weak SSH password discovery, and review of an exposed SSH key and backup file.

**Apex Healthcare legacy systems capstone:** assessed Kioptrix and Metasploitable 2, documenting legacy service weaknesses, risk and remediation.

**Mediroza General Hospital assessment:** black-box assessment work covering web and network checks, including an exposed `/old` directory containing a database backup. Login testing and patient-portal assessment stayed within the authorised scope.

## <img src="./profile/bar.svg" height="22" alt=""> More Projects

- 🤖 **[AI Red Teamer](https://github.com/cyberlynz/Ai-RED-TEAMER)**: security labs on prompt injection, RAG, multi-agent, supply chain and model extraction.
- 🛡️ **[NetworkWalks Internship](https://github.com/cyberlynz/NETWORKWALKS)**: reconnaissance, network scanning, pentest reporting and password cracking.
- 🔎 **[Footprinting & Reconnaissance](https://github.com/cyberlynz/B083-W2-PM1-FOOTPRINTING-RECONNAISSANCE)**: six Kali tools, with commands and screenshot evidence.
- 🧪 **[Cybersecurity Lab Setup](https://github.com/cyberlynz/NETWORKWALKS-B083-WK1-PM1-CYBERSECURITY-LAB-SETUP)**: an isolated VirtualBox and Kali lab.
- ⚽ **[Demo FC Hub](https://github.com/cyberlynz/Demo-FC)**: football tournament management app built with React, TypeScript, Tailwind and Supabase.
