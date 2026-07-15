![Enterprise Network Topology](Enterprise-Architecture.png)

This project demonstrates a secure, segmented enterprise network architecture designed and configured within Cisco Packet Tracer. The topology illustrates the practical application of zero-trust principles, network segmentation, and centralized infrastructure management across multiple physical and logical security zones.

The core of the security model relies on a Cisco ASA 5506-X Firewall, which acts as the default gateway for the highly trusted Internal Corporate Network. By forcing all internal user traffic through the firewall appliance before it can reach the public internet or external subnets, the design ensures strict packet inspection and enforces outbound security policies.

To protect public-facing assets, a dedicated Demilitarized Zone (DMZ) was established. This allows external internet traffic to access specific corporate servers without ever gaining visibility or access to the highly trusted internal network. If a server within the DMZ is compromised, the threat actor remains isolated from the corporate employee subnet.

The internal network is further modernized with an Enterprise Wireless implementation. Lightweight Access Points (LAPs) are dynamically managed by a centralized Wireless LAN Controller (WLC). This allows for scalable corporate Wi-Fi deployment while ensuring that all wireless laptops are subjected to the exact same rigorous firewall security policies as the hardwired workstations.

Finally, a remote branch office is connected across a simulated Wide Area Network (WAN) backbone. This branch houses a centralized AAA (Authentication, Authorization, and Accounting) server, ensuring that access to all switches and routers across the entire corporate infrastructure is governed by centralized identity management rather than vulnerable local passwords.
