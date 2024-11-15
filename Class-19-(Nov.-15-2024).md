Cyber-Attack Method:
1: Reconnaissance: Find a target
2: Probe: Identify vulnerabilities
3: Exploit: Use vulnerabilities to attack target

Reconnaissance: Reconning Champlain

We can find out the following using simple methods:
* Champlain domain registrations
* Registered IP addresses
* Whose accounts might be useful
* * Sec staff, high ranking people, etc
* What vendors used for software / hardware

IANA: Internet Assigned Numbers Authority: Responsible for global coordination of IP addresses

Divided into 5 regions:
* AfriNIC: Africa
* APNIC: Asia / Pacific
* ARIN: North America
* LACNIC: Latin America / Caribbean
* RIPE: Europe / Middle East / Central Asia

Each region has a whois service

---

Network Defense Methods:
* Access Control: Use network connections and routing devices to control access to
a system
* * How is a system connected to a network?
* * * Not connected (Best defense)
* * * Private network (Not in the internet)
* * * Public (On the internet)
* * Router access control:
* * * Routing Rules: Control how devices can communicate
* * * Access Control Lists (ACLs): Drop certain types of traffic (Spoofed addresses / certain protocols)
* * Network Access Translation (NAT): Uses a internal private IP that is then translated to a public IP when communicating via internet
* Firewalls: Prevents certain types of network traffic from passing through it
* Intrusion Detection (IDS): Monitors network traffic for patterns that look like cyberattacks
* Intrusion Prevention (IPS): Same as IDS but can block/drop attakcs
* * Signature-Based: Looks for known bad activity, blocks vulnerability probes, exploits, malicious traffic
* * Reputation-Based: Maintains constantly updated list of "bad" IPs and blocks traffic from them
* * Anomaly-Based: Inspects traffic, establishes baseline, blocks anomalous / abnormal activity
* * * Mainly looks for high amounts of traffic to stop spam / DDoS
* * Stealthwatch: Sits on network border and blocks worms / bots / spam engines / DDoS
* * Palo Alto Layer 7 Firewall IPS: Subscription Based, blocks compromise attempts, keeps eye on big company blacklists. Offers protection by combining anomaly based and signature based
* VPNs: Encrypted remote access, prevents network traffic sniffing
* Secure Wireless: Authenticated and Encrypted wireless network prevents eavesdropping

---

CIA triad:
* Confidentiality
* Integrity
* Availability

---

Amplification Attack Prevention:
* Restrict types of queries / query sources
* Use firewalls / network defenses

---

Troubleshooting Methodologies

Stages:
* Gather Information
* Analyze the Problem
* Eliminate Possible Causes
* Formulating a Hypothesis
* Test the Hypothesis
* Solve the Problem

---

Distance Vector vs Link State
* Distance Vector: Determines best route based on distance / hop count
* Link state: Determines route based on just what is on / off

---

Access points: Connected to router, broadcasts SSID, extends network range