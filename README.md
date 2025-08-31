 ### Network Configuration for Linux VM

This guide provides steps to manually configure network connectivity in a Linux virtual machine, such as those running in UTM on macOS.
Features

Manual network interface activation
DHCP-based IP address assignment
Compatible with UTM and similar virtualization tools

Prerequisites

A Linux VM (e.g., Ubuntu) set up in UTM
UTM configured with Shared Network or Bridged mode
Root or sudo privileges in the VM

Network Setup
To configure networking in your Linux VM:

Identify available network interfaces:
```
ip link
```
Note: Replace eth0 with your interface name (e.g., ens33) if different.
Activate the network interface: 
````
sudo ip link set eth0 up
````

Request an IP address via DHCP:
````
sudo dhclient eth0
````
Verify network connectivity:
```
ping 8.8.8.8
```
If successful, you should see responses from Google's DNS server.

Troubleshooting

No IP assigned: Ensure UTM's network mode is correctly set and the host network is active.
Interface name mismatch: Use ip link to confirm the correct interface name.
Firewall issues: On macOS, allow UTM and its helper processes (QEMUHelper, QEMULauncher) in the firewall settings.

Contributing
Contributions are welcome! Submit pull requests or open issues. See CONTRIBUTING.md for details.
License
MIT License
