# What is Networking?

## 1. Networking Fundamentals

A computer network consists of interconnected devices that communicate and share information.

The Internet is a global network made up of numerous smaller networks.

- **Private Network:** Connects devices within a limited environment, such as a home or organisation.
- **Public Network:** Enables communication across broader networks, including the Internet.

**Internet History:**
- **1960s:** ARPANET, an early precursor to the Internet, was developed.
- **1989:** Tim Berners-Lee proposed the World Wide Web (WWW).

## 2. IP Addresses

An IP (Internet Protocol) address is a logical identifier used to identify devices on a network.

### IPv4
- Uses a 32-bit addressing system.
- Consists of four numerical octets separated by periods.
- Each octet ranges from 0 to 255.
- Supports approximately 4.29 billion addresses.

Example: `192.168.1.10`

### Public vs Private IP Addresses

- **Public IP:** Identifies a network to other networks across the Internet.
- **Private IP:** Identifies devices within a private network.

Multiple devices on a private network can share the same public IP address when accessing the Internet.

### IPv6
- Uses a 128-bit addressing system.
- Supports approximately 2¹²⁸ addresses.
- Provides a significantly larger address space than IPv4.

## 3. MAC Addresses

A MAC (Media Access Control) address is a hardware identifier assigned to a network interface.

- Consists of 48 bits (12 hexadecimal characters).
- The first six characters identify the manufacturer (OUI).
- The last six identify the network interface within that allocation.

Example: `00:1A:2B:3C:4D:5E`

**MAC Spoofing:** The process of changing a device's apparent MAC address to impersonate another network interface. This can bypass poorly implemented MAC-based security controls.

## 4. Ping and ICMP

Ping is a network diagnostic utility used to test connectivity between devices.

It uses ICMP (Internet Control Message Protocol) to send messages to a target and measure response times.

**How it works:**
1. ICMP Echo Request is sent to the target.
2. The target responds with an ICMP Echo Reply.
3. Ping measures the round-trip time (RTT), usually in milliseconds.

Ping can help identify connectivity issues, response times, and packet loss. However, firewalls may block ICMP traffic.

**Basic Commands:**

```bash
ping 192.168.1.1
ping google.com
```

**Learning Source:** TryHackMe – What is Networking?

**Learning Path:** Pre Security
