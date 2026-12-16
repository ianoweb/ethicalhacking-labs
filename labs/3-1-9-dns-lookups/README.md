# Lab 3.1.9 – DNS Lookups: Passive Reconnaissance with nslookup, dig and whois

## Summary

- **Verdict:** Public DNS and registration data was enough to map Cisco's name servers, the address range they sit in, and the third-party services behind netacad.com, without touching any host belonging to the targets.
- **Severity:** Informational
- **Confidence:** High. Every finding below is backed by a screenshot from my Kali terminal.

## Objectives

- Use `nslookup` to obtain domain and IP address information.
- Use `whois` to find IP address registration information.
- Compare the output of `nslookup` and `dig`.
- Perform reverse DNS lookups.

## Environment and scope

| Item | Detail |
|---|---|
| Platform | NetAcad Ethical Hacker Kali VM, terminal as user `kali` |
| Resolver | Lab network DNS server `192.168.3.1`, and Google Public DNS `8.8.8.8` where stated |
| Tool versions | `dig` 9.18.16-1-Debian |
| Targets | `cisco.com`, `netacad.com`, `72.163.5.201` (ns1.cisco.com) |
| Date | 16 December 2026 |

The scope was limited to passive reconnaissance: DNS queries and ARIN registration data only. No scanning or connection to the targets' own hosts took place.

## Method and observations

### 1. nslookup: A and AAAA records for cisco.com

I read the `man nslookup` page, then started `nslookup` in interactive mode and entered `cisco.com`. The answer was non-authoritative and returned both an IPv4 and an IPv6 address.

![nslookup cisco.com returning A and AAAA records](screenshots/01-nslookup-cisco-a-aaaa.png)

*Screenshot 01: `cisco.com` resolves to 72.163.4.185 (A) and 2001:420:1101:1::185 (AAAA).*

### 2. nslookup: name servers for cisco.com

With `set type=ns`, I queried `cisco.com` again.

![nslookup NS query for cisco.com](screenshots/02-nslookup-cisco-ns.png)

*Screenshot 02: five name servers returned: ns1, ns2 and ns3 on cisco.com, and a28-64.akam.net and a3-64.akam.net.*

### 3. nslookup: addresses of the Cisco name servers

With `set type=a`, I resolved each Cisco name server.

![nslookup A lookups for ns1, ns2 and ns3](screenshots/03-nslookup-cisco-dns-server-ips.png)

*Screenshot 03: ns1.cisco.com is 72.163.5.201, ns2.cisco.com is 64.102.255.44 and ns3.cisco.com is 173.37.146.41.*

### 4. nslookup: netacad.com through Google DNS

I used the one-line syntax to send the query to `8.8.8.8` instead of the local resolver.

![nslookup netacad.com against 8.8.8.8](screenshots/04-nslookup-netacad-google-dns.png)

*Screenshot 04: Google DNS returned 50.17.9.173 and 32.195.193.153 for `netacad.com`.*

### 5. nslookup: ANY query for netacad.com

I set the query type to `any` to pull as much record data as possible for `netacad.com`.

![nslookup ANY query for netacad.com](screenshots/05-nslookup-netacad-any-records.png)

*Screenshot 05: TXT, MX, SOA, NS and A records returned in one response from the local resolver.*

### 6. whois: IP registration for 72.163.5.201

I ran `whois` on the address of ns1.cisco.com.

![whois output for 72.163.5.201](screenshots/06-whois-cisco-ip-registration.png)

*Screenshot 06: ARIN shows 72.163.0.0/16, NetName CISCO-GEN-7, as a direct allocation to Cisco Systems, Inc.*

### 7. dig: default query for cisco.com

I ran `dig cisco.com` with no record type.

![dig cisco.com default query](screenshots/07-dig-cisco-domain-lookup.png)

*Screenshot 07: only the A record (72.163.4.185) came back, with QUESTION and ANSWER sections and a 115 msec query time.*

### 8. dig: NS records through Google DNS

I used `dig cisco.com @8.8.8.8 NS` to send the NS query to Google DNS.

![dig NS query against 8.8.8.8](screenshots/08-dig-cisco-ns-google-dns.png)

*Screenshot 08: Google DNS returned the same five name servers with a TTL of 1800.*

### 9. dig: reverse lookup of 72.163.5.201

I ran `dig -x 72.163.5.201` to find the hostname behind the address.

![dig reverse lookup of 72.163.5.201](screenshots/09-dig-reverse-lookup-72-163-5-201.png)

*Screenshot 09: the PTR record for 201.5.163.72.in-addr.arpa points to ns1.cisco.com.*

## Findings

1. **Name servers are spread across address ranges and providers.** cisco.com uses three Cisco-run servers in different ranges (72.163.5.201, 64.102.255.44, 173.37.146.41) plus two Akamai servers.
2. **Forward and reverse DNS agree for ns1.** ns1.cisco.com resolves to 72.163.5.201 (screenshot 03), and the PTR lookup of that address returns ns1.cisco.com (screenshot 09).
3. **The address belongs to a registered Cisco block.** Whois places 72.163.5.201 inside 72.163.0.0 – 72.163.255.255 (72.163.0.0/16), NetName CISCO-GEN-7, a direct allocation to Cisco Systems, Inc. registered on 2006-10-24, with role-based technical and NOC contacts.
4. **nslookup and dig use different defaults.** `nslookup cisco.com` returned both A and AAAA records (screenshot 01), while `dig cisco.com` returned only the A record (screenshot 07).
5. **A single ANY query exposed how netacad.com is run.** The response showed:
   - four name servers on Amazon Route 53 (awsdns);
   - five MX records, all pointing to Google mail servers;
   - an SPF record that includes Google and Amazon SES and ends in `~all`;
   - domain verification TXT records for Google, LinkedIn, Facebook and IdenTrust.
6. **Answers were consistent across resolvers.** `netacad.com` returned the same two A addresses from Google DNS (screenshot 04) and from the local resolver (screenshot 05).

### Additional observations

- The first `dig cisco.com` query returned the warning "recursion requested but not available" from the local resolver, while the later queries through the same server resolved normally.
- Query times varied: 115 msec for the local default query, 355 msec for the NS query through Google DNS, and 903 msec for the reverse lookup.

## Recommendations

For an organisation with records like those I reviewed:

1. Review TXT records on a schedule and remove verification tokens for services that are no longer in use, since they reveal which third-party platforms the organisation has used.
2. Once every legitimate sender is confirmed, consider tightening an SPF record that ends in `~all` to `-all`.
3. Keep name servers on separate address ranges and providers, as seen for cisco.com.
4. Keep role-based contacts in registration data, as seen in the ARIN record, rather than named individuals.

## MITRE ATT&CK mapping

| Tactic | Technique | Where it appeared in this lab |
|---|---|---|
| Reconnaissance (TA0043) | T1590.002 Gather Victim Network Information: DNS | nslookup and dig queries for cisco.com and netacad.com |
| Reconnaissance (TA0043) | T1590.005 Gather Victim Network Information: IP Addresses | Name server addresses and the 72.163.0.0/16 range |
| Reconnaissance (TA0043) | T1596.001 Search Open Technical Databases: DNS/Passive DNS | NS, ANY and reverse lookups |
| Reconnaissance (TA0043) | T1596.002 Search Open Technical Databases: WHOIS | `whois 72.163.5.201` |

## Limitations and reflection

**Limitations**

- The lab was limited to passive DNS and registration queries against cisco.com, netacad.com and 72.163.5.201.
- Whois output and reverse lookups were captured for 72.163.5.201 only.
- dig queries were captured for the A and NS record types only.
- The ANY query for netacad.com was captured against the local resolver at 192.168.3.1.

**Reflection**

Which tool would I use to begin a passive reconnaissance effort against a targeted domain, and why?

I would begin with nslookup because it provides a simple way to discover a domain's IP addresses and DNS records. I would then use dig to obtain more detailed DNS information and whois to investigate domain and IP address registration details.

**Reference:** Cisco Networking Academy, Ethical Hacker, Lab 3.1.9 – DNS Lookups.
