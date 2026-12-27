# ccna-labs
Cisco CCNA hands-on labs in Packet Tracer

## Lab 01: Switch Basic Configuration

Configured hostname, management IP, and passwords on a Cisco switch. Verified connectivity with ping from PC0.

![Lab 01](lab01-switch-basic.png)

*Figure 1: PC0 successfully pinging switch management IP 192.168.1.2*

### Objective
Configure basic switch security and management access, then verify connectivity from a host PC.

### Devices
- Switch0: Cisco 2960 switch
- PC0: 192.168.1.10 /24

### Configuration
- Set hostname to S1
- Configured management IP 192.168.1.2 /24 on VLAN1
- Set enable secret and console password
- Saved configuration

### Verification
- show ip interface brief
- show running-config
- ping 192.168.1.2 from PC0: successful

### Skills Learned
Cisco IOS CLI, hostname configuration, VLAN1 management IP, password security, and ping verification.
