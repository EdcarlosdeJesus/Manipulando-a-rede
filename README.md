# Manipulating the Network


### Tools :hammer_and_wrench:

- Kali Linux :desktop_computer:
- ETTERCAP :space_invader:
- Metasploitable

# Introduction
Ettercap is a comprehensive suite for Man-in-the-Middle attacks; it features live connection sniffing, real-time content filtering, and many other capabilities.

# Modes of Operation
- IP-based: Packets are filtered based on their source and destination IP addresses.
- MAC-based: Packets are filtered based on their MAC address—useful for sniffing connections passing through a gateway.
- ARP-based: Uses ARP poisoning to sniff traffic on a LAN between two hosts (full-duplex).
- PublicARP: Uses ARP poisoning to sniff traffic on a LAN from a victim host to all other hosts (half-duplex).

# Practice
Launch Kali as root and start Ettercap using the command ```ettercap -G```, as shown in the image below.

![image](https://github.com/user-attachments/assets/6292d8ad-e41e-43fa-bd83-6fc540de8772)

---

The first step is to scan for hosts. Afterward, define your targets using the IP address(es) you have chosen. ![image](https://github.com/user-attachments/assets/ab4f8741-7384-4605-9307-26f4560fcdb7)

---
The next step is to start my sniffer, but first, we need to execute a command in our terminal to enable traffic forwarding.

`ip_forward` is set to 0 by default; by changing it to 1, we can enable traffic forwarding.

Command: ```echo 1 > /proc/sys/net/ipv4/ip_forward```

![image](https://github.com/user-attachments/assets/d5773760-2bb2-4f04-b302-ebe5bed31236)

---
We need to perform ARP poisoning to confuse the hosts' routing tables, allowing us to capture the traffic.

By acting as a "man-in-the-middle" from my Kali Linux machine, I will be able to capture all traffic between my Windows 7 machine and my Metasploitable instance.

![image](https://github.com/user-attachments/assets/25fa0311-edcd-4a62-8568-750b5ebf1263)

![image](https://github.com/user-attachments/assets/d1a70f64-7c46-4a2f-9bd9-5ab00de6087d)

---
Using Wireshark, we can observe—by applying an ARP filter—that there is an exchange occurring between the Windows 7 machine and our Metasploitable instance. ![image](https://github.com/user-attachments/assets/123ad0ae-fd8a-418a-b1d1-2da82af982d7)


![image](https://github.com/user-attachments/assets/f5bf2b1c-990d-4fb5-b4ac-6df71ea4057d)
