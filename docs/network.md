## Network and DNS


How the network guard routes traffic, handles DNS, and responds when the tunnel is unavailable.



### Network design


Bastille combines a WireGuard tunnel, nftables firewall rules, NetworkManager, and a local DNSCrypt resolver. The intended setup sends ordinary network traffic through a configured VPN tunnel and limits direct uplink traffic to what is needed to establish that tunnel and obtain network configuration.



### WireGuard configuration


The installed template contains placeholders. You must supply working provider credentials and an endpoint before a tunnel can connect. Its full-tunnel route uses `AllowedIPs = 0.0.0.0/0, ::/0`; persistent keepalive is set to 25 seconds. DNS is handled locally by DNSCrypt, so a provider DNS line is not needed in the template. Never publish a real private key or configuration containing credentials.



### Firewall and failure behavior


The nftables rules use a default-deny approach for routed traffic. They allow loopback, DHCP, the WireGuard handshake over the physical interface, and traffic through the tunnel. Plain DNS and selected unencrypted web ports are blocked. The design restricts encrypted resolver traffic to the DNSCrypt service identity and the tunnel. Exact behavior depends on the active rules and configuration shipped in the installed release.


A VPN is not an anonymity service. A missing tunnel can interrupt connectivity. Do not assume that every application, protocol, or device is covered without reviewing the current firewall rules and testing the actual network path.



### DNSCrypt


The local resolver listens on `127.0.0.1:53`. The current configuration uses DNS-over-HTTPS resolvers, requires DNSSEC validation, and prefers resolvers declaring a no-logging policy. Filtering is enabled from a configured list. Resolver operators and policy statements remain third-party dependencies; “no logging” is a resolver policy, not a guarantee that can be independently enforced by the client.



### Troubleshooting


- Confirm that the network is connected and the system clock is reasonably accurate.
- Check the WireGuard endpoint and keys locally; redact them before sharing logs.
- Check the network guard and DNSCrypt service status using the system service manager.
- If DNS works but applications do not, check whether the application uses a nonstandard port or its own resolver.


Use the [distro issue tracker](https://github.com/bastille-linux/bastille/issues) for reproducible problems. Include release and hardware details, but not private configuration.
