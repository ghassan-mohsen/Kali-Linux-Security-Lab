# Kali Linux Security Lab

## 1. Project Overview

This project is a hands-on cybersecurity lab designed to practice security testing techniques, understand attack methods, and monitor security events using Wazuh.

The lab uses Kali Linux as the security testing machine, Metasploitable2 as the intentionally vulnerable target, and Ubuntu Server running Wazuh as the centralized monitoring server.

The main objectives are:

- Practice network reconnaissance and service discovery.
- Identify potential vulnerabilities in a controlled environment.
- Perform authorized security tests against an intentionally vulnerable target.
- Understand how exploitation techniques affect a target system.
- Monitor and analyze security events using Wazuh.

All security tests were performed within an isolated VMware virtual network.

---

## 2. Lab Architecture

The lab consists of three virtual machines.

| Virtual Machine | Role | IP Address |
|---|---|---|
| Kali Linux | Security testing machine | `192.168.174.131` |
| Metasploitable2 | Intentionally vulnerable target | `192.168.174.133` |
| Ubuntu Server | Wazuh monitoring server | `192.168.174.135` |

### Monitoring Architecture

Suricata runs on Kali Linux and monitors network traffic through the `eth0` interface.

The Suricata EVE JSON log is collected by the Wazuh Agent and forwarded to the Wazuh Manager for security event analysis.

**Event flow:**

Suricata → Wazuh Agent → Wazuh Manager → Wazuh Indexer → Wazuh Dashboard

The Metasploitable2 machine is the testing target. It does not have a Wazuh Agent installed. Therefore, monitoring of the target's network activity is performed through Suricata on Kali Linux.

---

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| Nmap | Network discovery and port scanning |
| Gobuster | Web directory and file discovery |
| Nikto | Web server security assessment |
| Metasploit Framework | Vulnerability investigation and controlled exploitation |
| Metasploitable2 | Intentionally vulnerable testing target |
| Suricata | Network traffic monitoring and threat detection |
| Wazuh | Security event collection, monitoring, and analysis |
| VMware | Virtual lab environment |

---

## 4. Phase 1 — Kali Linux Tools

The first phase focused on learning and practicing the main security tools available in Kali Linux.

### Nmap

Used for network discovery, port scanning, and service identification.

### Gobuster

Used to discover web directories and files on the target web server.

### Nikto

Used to assess the target web server and identify potentially exposed files, server information, and security configuration issues.

### Metasploit Framework

Introduced the Metasploit console, module selection, module options, and vulnerability checking.

---

## 5. Phase 2 — Isolated Security Testing

Security tests were performed against the Metasploitable2 machine at `192.168.174.133`.

### Network and Service Discovery

A full TCP port scan identified 30 open TCP ports and several services running on the target.

The scan revealed multiple services, including FTP, SSH, HTTP, Samba, MySQL, PostgreSQL, and UnrealIRCd.

### Anonymous FTP Testing

Anonymous FTP login was accepted by the target.

The FTP directory listing showed only the current and parent directory entries. No additional files were exposed in the listing.

### UnrealIRCd Vulnerability Investigation

The UnrealIRCd service running on port `6667` was investigated using the relevant Metasploit module.

The module reported that the target appeared vulnerable to the UnrealIRCd backdoor issue.

### Controlled Remote Code Execution

A harmless command was executed through the vulnerable service to verify remote command execution.

The command was:

`id > /tmp/p3-rce-proof.txt`

The output was verified on the target through an SSH connection.

The verification showed:

`uid=0(root) gid=0(root)`

This confirmed that the command executed with root privileges on the intentionally vulnerable target.

---

## 6. Phase 3 — Understanding Attack Techniques

This phase focused on understanding the security testing activities and their potential impact.

### Reconnaissance

Reconnaissance involves collecting information about a target, including its open ports, running services, and exposed web resources.

### Vulnerability Identification

Service versions and exposed resources were examined to identify potential weaknesses.

### Exploitation

The UnrealIRCd backdoor was used in a controlled test to understand how a vulnerable service could allow remote command execution.

### Security Impact

The successful command execution demonstrated the potential impact of a remote code execution vulnerability.

The command ran with root privileges, demonstrating the importance of securing exposed services and keeping software updated.

### Evidence and Indicators

The project examined network traffic, HTTP requests, FTP activity, IRC communication, and security monitoring events.

---

## 7. Phase 4 — Wazuh Security Monitoring

The fourth phase focused on observing and investigating network security events generated during the testing activities.

Suricata monitored network traffic on Kali Linux and generated EVE JSON events. The Wazuh Agent collected these events and forwarded them to the Wazuh Manager.

### Nmap Monitoring

The Nmap HTTP script scan generated Suricata alerts with the signature:

`ET SCAN Possible Nmap User-Agent Observed`

- Suricata Signature ID: `2024364`
- Wazuh Rule ID: `86601`
- Wazuh Alert Level: `3`

The alert included the Nmap Scripting Engine User-Agent and identified communication from Kali Linux to the Metasploitable2 web server.

The basic SYN scan generated network flow events but did not trigger the same Nmap signature.

### Gobuster Monitoring

Gobuster HTTP activity was visible in Wazuh archives.

An observed event included:

- Source: `192.168.174.131`
- Destination: `192.168.174.133`
- Destination port: `80`
- User-Agent: `gobuster/3.8.2`
- Requested path: `/server-status`
- HTTP status: `403`

The network activity was recorded, but no Gobuster-specific alert was identified during the investigation.

### Nikto Monitoring

Nikto testing generated HTTP activity that was visible in Wazuh archives.

An observed event involved access to:

`/phpMyAdmin/Documentation.html`

The event was correlated with the Nikto scan by its requested URL and timing. However, the User-Agent did not definitively identify Nikto as the source of that individual request.

### FTP Monitoring

The anonymous FTP test generated an FTP event in Wazuh.

The event included the `LIST` command and the directory listing response.

This demonstrated that FTP activity could be observed through network monitoring.

### UnrealIRCd Monitoring

During the Metasploit vulnerability check, Suricata generated an IRC alert:

- Suricata Signature ID: `2002024`
- Signature: `ET CHAT IRC NICK command`
- Wazuh Rule ID: `86601`
- Wazuh Alert Level: `3`

The event showed IRC communication from Kali Linux to the target on port `6667`.

This alert identified IRC activity, not the backdoor exploitation itself.

### Remote Code Execution Monitoring

The UnrealIRCd backdoor test was performed using a controlled command payload.

The command execution was verified on Metasploitable2 through SSH.

Network monitoring can provide evidence of IRC communication, but the actual command execution on the target is not directly confirmed by endpoint logs because no Wazuh Agent is installed on Metasploitable2.

---

## 8. Key Findings

The project demonstrated the following findings:

1. The target exposed multiple network services and open ports.
2. Anonymous FTP access was permitted.
3. The target's web server exposed information and resources that required further security review.
4. UnrealIRCd was identified as vulnerable to the backdoor issue.
5. Controlled remote command execution was successfully verified with root privileges.
6. Suricata detected the Nmap HTTP User-Agent during the Nmap script scan.
7. Gobuster, FTP, and IRC network activities were visible in Wazuh archives.
8. Not every recorded network event generated a security alert.
9. Wazuh monitoring provided useful network evidence, but target-side endpoint visibility was limited because Metasploitable2 did not have a Wazuh Agent.

---

## 9. Lessons Learned

Through this project, I gained practical experience in:

- Using Kali Linux security tools.
- Performing network reconnaissance and service discovery.
- Identifying potentially vulnerable services.
- Conducting controlled security testing in an isolated environment.
- Understanding remote code execution and its potential impact.
- Monitoring network activity using Suricata.
- Collecting and investigating security events through Wazuh.
- Distinguishing between network events, security alerts, and confirmed exploitation.
- Analyzing security evidence from a SOC analyst perspective.

---

## 10. Project Scope and Safety

This project was conducted in an isolated VMware virtual lab using an intentionally vulnerable target.

All testing activities were limited to the lab machines under my control.

The project was created for educational purposes and practical cybersecurity skill development.

---

## 11. Evidence

Screenshots documenting the tools, security testing activities, and Wazuh monitoring results are organized in the `screenshots` directory.

Each screenshot provides visual evidence of a specific activity or finding during the project.