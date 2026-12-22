# ITA14 - Ethical Hacking Reconnaissance Lab

## Project Overview
This project demonstrates passive and semi-passive reconnaissance techniques using Kali Linux.

The SentryCare website is a locally hosted practice website created for educational purposes.

## Environment
- Operating System: Kali Linux on WSL
- Web Server: Python SimpleHTTPServer
- HTTP Testing: cURL
- Domain Information: RDAP
- DNS Enumeration: DIG
- OSINT Tool: theHarvester
- Network Tool: Nmap

## Practical Activities

### 1. Local Web Server
Created a local SentryCare practice website at:
http://127.0.0.1:8000

### 2. Semi-Passive Reconnaissance
Collected HTTP headers and webpage HTML using cURL.

### 3. Passive Reconnaissance
- RDAP lookup using example.com
- DNS nameserver lookup using DIG
- DNS IPv4 lookup using DIG
- theHarvester using crt.sh

## Important Notes
- example.com was used only as a public demonstration domain.
- The local SentryCare website contains no real hospital or patient information.
- WHOIS TCP port 43 was unreachable in the test environment.
- No unauthorized network scanning or exploitation was performed.
- Active reconnaissance is not yet completed.

## Evidence
Raw command outputs and timestamps are stored in this repository.
