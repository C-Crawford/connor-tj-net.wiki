Big Important:

![image](https://github.com/user-attachments/assets/bbcb5e62-2600-4b31-9551-83713c2a4d36)

/21: 255.255.248.0 / 2046 usable hosts / increment x.x.8.0

/20: 255.255.240.0 / 4094 usable hosts / increment x.x.16.0

---

When subnetting, start with largest subnet first

---

IPv4 “exhaustion”
* All IPv4 addresses have been assigned by IANA
* Most organizations have their own limited Public IP addresses, or get some from
their ISP
* Organizations typically have more systems than public IP’s – So...

Must use Private IP Ranges for internal systems
* 10.0.0.0/8
* 172.16.0.0/12
* 192.168.0.0/24
* Private IP ranges are not routable on the Internet

Again, Champlain has 216.93.144.0/20
* Those IP’s are used on some subnets
* But lab subnets use 192.168.0.0/24 (like Skiff and Foster)
* Wireless and some other subnets use 172.16.0.0 networks
* NAT (Network Address Translation) is used to “map” private to public