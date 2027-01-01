# Intro to LAN

## Local Area Network (LAN) Topologies

Network topology describes how devices are physically or logically connected within a network. Common LAN topologies include star, bus, and ring topologies.

### Star Topology

A **star topology** connects individual devices to a central networking device, typically a switch or hub. It is one of the most commonly used network topologies because of its reliability and scalability.

- Data travelling between devices passes through the central networking device.
- **Advantages:**
  - Easily scalable, allowing additional devices to be connected as network requirements grow.
  - Individual device or cable failures generally do not affect other connected devices.
  - Centralised connectivity makes network management easier.
- **Disadvantages:**
  - Requires more cabling and dedicated networking equipment, making it relatively expensive.
  - Larger networks require additional maintenance.
  - The central networking device represents a single point of failure. If it fails, connected devices lose network connectivity.

### Bus Topology

A **bus topology** connects multiple devices to a single communication cable known as the **backbone cable**. Devices share this connection to transmit and receive data.

- Data travels along the shared backbone cable to reach its destination.
- **Advantages:**
  - Relatively inexpensive to implement.
  - Requires less cabling and dedicated networking equipment.
  - Simple to establish in smaller network environments.
- **Disadvantages:**
  - Simultaneous network traffic can cause congestion and bottlenecks.
  - Troubleshooting can be difficult because devices share the same communication medium.
  - The backbone cable represents a single point of failure. If it breaks, network communication is disrupted.

### Ring Topology

A **ring topology** connects devices directly to one another, forming a closed loop. Each device forwards data to the next device until it reaches its intended destination.

In a token-based ring network, devices use a token to control access to the communication medium. A device must obtain the token before transmitting its own data.

- **Advantages:**
  - Requires relatively little cabling compared to a star topology.
  - Controlled access to the communication medium can reduce network collisions.
  - Traffic follows a predictable path, which can simplify troubleshooting.
- **Disadvantages:**
  - Data may need to pass through multiple devices before reaching its destination.
  - A failed device or broken connection can disrupt communication across the entire ring.
  - Adding or removing devices can affect network operation.

## Networking Devices

### Switches

A **network switch** is a dedicated networking device that connects multiple devices, such as computers and printers, within a LAN using Ethernet connections.

Switches are commonly used in larger networks, including businesses and schools, where numerous devices require network connectivity.

Switches are available with different numbers of ports, including 4, 8, 16, 24, 32, and 64.

Unlike hubs, which forward incoming data to all connected ports, switches maintain a record of connected devices and their associated ports using a **MAC address table**.

When a switch receives an Ethernet frame, it uses the destination MAC address to determine the appropriate port and forwards the frame accordingly. This reduces unnecessary network traffic.

Switches can also be interconnected with other switches and networking devices to provide additional connectivity and alternative paths within a network.

### Routers

A **router** is a networking device responsible for connecting different networks and forwarding data between them.

Routers use **routing** to determine the appropriate path for data to travel from one network to another.

Routing involves selecting paths through interconnected networks to ensure that data reaches its intended destination.

Routers are particularly important when devices need to communicate with systems outside their local network.

## Subnetting

**Subnetting** is the process of dividing a larger network into smaller logical networks called **subnets**.

For example, a business may have different departments, such as Accounting, Finance, and Human Resources. Subnetting allows network administrators to organise devices into separate network segments based on their requirements.

Subnetting is achieved by dividing an IP address into network and host portions using a **subnet mask**.

An IPv4 address and its subnet mask each consist of 32 bits, represented as four octets ranging from 0 to 255.

Subnets involve three important addressing concepts:

### Network Address

The **network address** identifies a particular network or subnet.

For example, a device with the IP address `192.168.1.100` and a `/24` subnet prefix belongs to the network identified by:

`192.168.1.0`

### Host Address

The **host address** identifies an individual device within a subnet.

For example, `192.168.1.100` identifies a particular device within the `192.168.1.0/24` network.

### Default Gateway

The **default gateway** is the IP address of a networking device, typically a router, that provides access to other networks.

When a device needs to communicate with an IP address outside its local subnet, it forwards the traffic to its default gateway.

The gateway commonly uses an available host address within the subnet, often the first or last usable address, such as `192.168.1.1` or `192.168.1.254` in a typical `/24` network.

### Benefits of Subnetting

Subnetting provides several advantages:

- **Efficiency:** Organises network resources and reduces unnecessary network traffic.
- **Security:** Allows network segments to be separated and access between them to be controlled.
- **Control:** Gives network administrators greater control over network organisation and management.

## Address Resolution Protocol (ARP)

The **Address Resolution Protocol (ARP)** is used in IPv4 networks to associate an IP address with the corresponding MAC address of a device on the local network.

Devices use IP addresses for logical identification and MAC addresses for communication over the local network.

ARP allows devices to discover the MAC address associated with a particular local IPv4 address.

Devices maintain an **ARP cache**, which stores previously discovered IP-to-MAC address mappings for future communication.

### How ARP Works

ARP uses two primary message types:

**1. ARP Request**

When a device needs to discover the MAC address associated with an IP address, it broadcasts an ARP request across the local network.

The request essentially asks:

"Which device owns this IP address, and what is its MAC address?"

**2. ARP Reply**

The device that owns the requested IP address responds with an ARP reply containing its MAC address.

The requesting device can then store this IP-to-MAC address mapping in its ARP cache for future communication.

## Dynamic Host Configuration Protocol (DHCP)

The **Dynamic Host Configuration Protocol (DHCP)** automatically assigns IP addresses and other network configuration information to devices when they connect to a network.

Without DHCP, IP addresses and network settings would need to be configured manually on individual devices.

DHCP typically operates through a four-step process known as **DORA**:

### 1. DHCP Discover

A device connecting to a network broadcasts a DHCP Discover message to locate available DHCP servers.

### 2. DHCP Offer

A DHCP server responds with a DHCP Offer message containing an available IP address and proposed network configuration.

### 3. DHCP Request

The device responds with a DHCP Request message to indicate that it wants to use the offered IP address.

### 4. DHCP Acknowledgement (ACK)

The DHCP server sends a DHCP ACK message confirming the assignment.

The device can now use the assigned IP address and begin communicating on the network.

---

**Learning Source:** TryHackMe – Intro to LAN

**Learning Path:** Pre Security
