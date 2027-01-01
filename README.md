# Cisco Static Routing Lab

![Static Routing Topology](./Static_Routing_with%20switch.webp)

## 📌 Project Overview

This project demonstrates the implementation of **Static Routing** using Cisco Packet Tracer. The network consists of multiple routers, switches, and end devices configured to establish communication between different networks.

The primary objective is to understand how routers forward packets between remote networks using manually configured routing tables.

## 🎯 Project Objectives

- Understand the fundamentals of Static Routing.
- Configure IP addresses on router interfaces.
- Establish communication between multiple networks.
- Configure static routes manually.
- Verify end-to-end network connectivity.
- Develop practical CCNA networking skills.

## 📖 What is Static Routing?

Static Routing is a routing method in which network administrators manually configure routes on routers to reach remote networks.

Unlike Dynamic Routing, Static Routing does not automatically discover or update network routes.

## 💡 Why is Static Routing Needed?

- Provides administrative control over network traffic.
- Enables communication between remote networks.
- Reduces routing protocol overhead.
- Requires minimal processing resources.
- Provides predictable routing paths.
- Suitable for small and stable networks.

## 🛠️ Technologies & Tools

- Cisco Packet Tracer
- Cisco IOS
- Cisco CLI
- IPv4 Addressing
- Subnetting
- Static Routing

## 🌐 Network Topologies

### 1. Static Routing Without Switch

![Static Routing](./static_routing.webp)

### 2. Static Routing With Switch

![Static Routing With Switch](./Static_Routing_with%20switch.webp)

## 📋 IP Addressing Scheme

| Network | Subnet Mask |
|---|---|
| 172.26.0.0/24 | 255.255.255.0 |
| 172.26.1.0/24 | 255.255.255.0 |
| 172.26.2.0/24 | 255.255.255.0 |
| 172.26.3.0/24 | 255.255.255.0 |
| 10.26.0.0/30 | 255.255.255.252 |
| 10.26.0.4/30 | 255.255.255.252 |
| 10.26.0.8/30 | 255.255.255.252 |
| 10.26.0.12/30 | 255.255.255.252 |
| 10.26.0.16/30 | 255.255.255.252 |

## ⚙️ Configuration Steps

### Step 1: Create the Network Topology

- Add routers, switches, and PCs.
- Connect devices using appropriate cables.
- Assign network addresses to each segment.

### Step 2: Configure Router Interfaces

```cisco
enable
configure terminal
interface gigabitEthernet 0/0/0
ip address 172.26.0.1 255.255.255.0
no shutdown
exit
```

### Step 3: Configure Serial Interfaces

```cisco
interface serial 0/2/0
ip address 10.26.0.1 255.255.255.252
no shutdown
exit
```

Configure a clock rate on the DCE side of the serial connection if required.

### Step 4: Configure Static Routes

**Command Syntax:**

```cisco
ip route [Destination Network] [Subnet Mask] [Next Hop IP]
```

**Example:**

```cisco
ip route 172.26.1.0 255.255.255.0 10.26.0.2
```

Repeat the static route configuration on each router according to the network topology and next-hop addresses.

### Step 5: Configure End Devices

Configure each PC with:

- IP Address
- Subnet Mask
- Default Gateway

### Step 6: Verify Routing Configuration

```cisco
show ip route
show ip interface brief
show running-config
```

### Step 7: Test Network Connectivity

Use the following commands to verify communication between remote networks:

```bash
ping 172.26.1.2
tracert 172.26.1.2
```

### Step 8: Save the Configuration

```cisco
copy running-config startup-config
```

## 📊 Routing Table Codes

| Code | Description |
|---|---|
| C | Connected Route |
| L | Local Route |
| S | Static Route |
| S* | Candidate Default Route |

## 📚 Key Learning Outcomes

- Router interface configuration
- IPv4 addressing and subnetting
- Static route configuration
- Next-hop IP addressing
- Routing table verification
- Network connectivity troubleshooting
- End-to-end packet forwarding

## ⚖️ Advantages and Limitations

### Advantages

- Low resource consumption
- Predictable routing paths
- No dynamic routing protocol overhead
- Simple configuration for small networks

### Limitations

- Requires manual configuration.
- Does not automatically adapt to network failures.
- Difficult to maintain in large-scale networks.

## 🚀 Future Improvements

- Floating Static Routing
- Default Routing
- RIP Configuration
- EIGRP Configuration
- OSPF Configuration

## 👨‍💻 Author

**Md. Sabilul Bari**

- Network Engineering Enthusiast
- CCNA Learner
- GitHub: [sabilulbari](https://github.com/sabilulbari)

---

⭐ If you find this project helpful, consider giving this repository a star!
