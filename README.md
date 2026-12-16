# Ethical Hacking Labs Portfolio

This repository holds my hands-on ethical hacking labs, completed in the Kali Linux environment from the Cisco Networking Academy Ethical Hacker course. Each lab is written up as a short case study, with the commands I ran, the screenshots from my own terminal, my findings, and a mapping to MITRE ATT&CK.

## Labs

| Lab | What it shows | Tools | Write-up |
|---|---|---|---|
| 3.1.9 – DNS Lookups | **Passive reconnaissance** of cisco.com and netacad.com using only public DNS and registration data, including forward lookups, name server discovery, IP range registration and reverse DNS | nslookup, dig, whois, Kali Linux | [Read the write-up](https://github.com/ianoweb/ethicalhacking-labs/blob/main/labs/3-1-9-dns-lookups/README.md) |

## How each write-up is structured

Every lab follows the same layout so the write-ups are easy to compare:

1. **Summary** – verdict, severity and confidence
2. **Objectives** – what the lab set out to do
3. **Environment and scope** – the systems, tools and targets involved
4. **Method and observations** – the steps I ran, with inline screenshots
5. **Findings** – what the evidence shows
6. **Recommendations** – how the organisation reviewed could reduce exposure
7. **MITRE ATT&CK mapping** – the techniques the lab exercised
8. **Limitations and reflection** – the scope of the lab and my closing thoughts

## Skills covered so far

- DNS enumeration with **nslookup** and **dig**
- Reading A, AAAA, NS, MX, TXT, SOA and PTR records
- IP range and organisation lookups with **whois**
- Reverse DNS lookups
- Mapping reconnaissance activity to **MITRE ATT&CK**
- Writing SOC-style case studies backed by terminal evidence

## Contact

<img src="assets/linkedin.png" alt="LinkedIn" height="20"> [LinkedIn](https://www.linkedin.com/in/ian-otieno-ke/)

<img src="assets/gmail.png" alt="Gmail" height="20"> [kagotian@gmail.com](mailto:kagotian@gmail.com)
