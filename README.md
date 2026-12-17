Virtual Lab Setup – Kali Linux

1. Introduction

The objective of this project is to set up a safe and isolated cybersecurity practice lab using Kali Linux in Oracle VirtualBox.

2. Software Used

- Oracle VirtualBox
- Kali Linux VirtualBox Image
- Windows Host Operating System

3. Virtual Machine Configuration

- Operating System: Kali Linux (64-bit)
- Base Memory: 2048 MB (2 GB)
- Processors: 2 CPU Cores
- Network Adapter: NAT

4. Installation and Configuration

Kali Linux was downloaded and imported into Oracle VirtualBox. The virtual machine was configured with 2 GB RAM and 2 CPU cores. The default password was changed after logging in.

5. System Update

The system update and full-upgrade commands were started using the terminal. Due to network connectivity problems, the upgrade was interrupted and remains incomplete.

6. Network Types

NAT

NAT allows the virtual machine to access the internet through the host computer while keeping it separate from direct access by other devices on the local network.

Host-Only

Host-only networking allows communication between the host computer and the virtual machine. It is useful for isolated practice.

Bridged

Bridged networking connects the virtual machine to the same physical network as the host computer, making it appear as a separate device.

7. Snapshot

A snapshot named "Clean install" was created in VirtualBox to preserve the configured virtual machine state.

8. Importance of Lab Isolation

An isolated practice lab helps protect the host computer and other devices from unintended effects during cybersecurity experiments. NAT networking provides internet connectivity while limiting direct exposure to the local network. Host-only networking can be used for communication within a private lab. Testing should only be performed on systems for which permission has been granted.

9. Conclusion

A Kali Linux virtual lab was configured using Oracle VirtualBox. The virtual machine was assigned 2 GB RAM and 2 CPU cores, configured with NAT networking, and a snapshot was created. The system upgrade still needs to be completed after resolving the network connectivity issue.