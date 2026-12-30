# Proxmox VE – NIC Bonding Configuration (Active-Backup Mode)

---

## Project Overview

This project demonstrates how to configure NIC Bonding in Proxmox VE using two physical network interfaces in Active-Backup mode.

The main objective is to provide network redundancy. If the primary network interface fails or its LAN cable is disconnected, the secondary network interface automatically takes over.

---

## Technologies Used for this project

* Proxmox VE
* Linux Networking
* NIC Bonding (Active-Backup Mode)
* Linux Bridge (vmbr0)
* ifupdown2
* Linux Command Line

---

## Step-by-Step Implementation

---

### Step 1: Connect Both LAN Cables

Connect two physical LAN cables to the Proxmox server.

* LAN Cable 1 → nic1
* LAN Cable 2 → nic2

Both switch ports must carry the same VLAN/network.

If two separate switches are used, they must provide the same Layer-2 network.

![LAN_Cable_Connection](Images/LAN_Cable_Connection.png)

---

### Step 2: Take Network Configuration Backup

Before making any network configuration changes, take a backup of the existing network configuration.

```bash
cp /etc/network/interfaces /etc/network/interfaces.backup
```

Verify backup:

```bash
ls -l /etc/network/interfaces.backup
```

![Network_Backup](Images/Network_Backup.png)

---

### Step 3: Edit Network Configuration

Open the network configuration file:

```bash
nano /etc/network/interfaces
```

Add the following configuration:

```ini
auto lo
iface lo inet loopback

auto nic1
iface nic1 inet manual

auto nic2
iface nic2 inet manual

iface nic3 inet manual
iface nic4 inet manual
iface nic0 inet manual

auto bond0
iface bond0 inet manual
        bond-slaves nic1 nic2
        bond-mode active-backup
        bond-miimon 100
        bond-primary nic1

auto vmbr0
iface vmbr0 inet static
        address 192.168.x.x/24
        gateway 192.168.x.1
        bridge-ports bond0
        bridge-stp off
        bridge-fd 0

source /etc/network/interfaces.d/*
```

Save the configuration:

* Press Ctrl + O
* Press Enter
* Press Ctrl + X

**Note:** Verify actual NIC names and preserve any existing required network settings.

![Network_Configuration](Images/Network_Configuration.png)

---

### Step 4: Validate Network Configuration

Before applying the configuration, check for errors.

```bash
ifquery --check -a
```

* Check the command output.
* Resolve any configuration errors.
* Do not proceed until the configuration is validated.

![Network_Validation](Images/Network_Validation.png)

---

### Step 5: Apply Network Configuration

From the physical Proxmox server console, execute:

```bash
ifreload -a
```

This command applies the updated network configuration using ifupdown2.

**Important:** Use the physical console to avoid losing remote Proxmox access if the network configuration is incorrect.

![Apply_Network_Configuration](Images/Apply_Network_Configuration.png)

---

### Step 6: Verify Bonding Status

Check the bonding configuration:

```bash
cat /proc/net/bonding/bond0
```

Expected output:

```text
Bonding Mode: fault-tolerance (active-backup)
Currently Active Slave: nic1
```

Verify that both interfaces show:

```text
MII Status: up
```

* nic1 – Primary network interface
* nic2 – Backup network interface

![Bond_Status](Images/Bond_Status.png)

---

### Step 7: Verify Server IP Address

Check the IP address assigned to the Proxmox bridge:

```bash
ip addr show vmbr0
```

Expected IP address:

```text
192.168.x.x/23
```

![IP_Address_Verification](Images/IP_Address_Verification.png)

---

### Step 8: Verify Default Gateway

Check the routing table:

```bash
ip route
```

Expected output:

```text
default via 192.168.x.1 dev vmbr0
```

Verify gateway connectivity:

```bash
ping 192.168.x.1
```

![Gateway_Verification](Images/Gateway_Verification.png)

---

### Step 9: Start Continuous Ping for Failover Testing

From another computer connected to the same network, execute:

```bash
ping 192.168.x.x
```

This helps monitor network connectivity during the failover test.

![Continuous_Ping](Images/Continuous_Ping.png)

---

### Step 10: Disconnect Primary NIC

Before disconnecting the primary NIC, verify the active slave:

```bash
cat /proc/net/bonding/bond0
```

Expected:

```text
Currently Active Slave: nic1
```

Now physically disconnect the LAN cable connected to nic1.

The backup interface should automatically become active.

![Primary_NIC_Disconnected](Images/Primary_NIC_Disconnected.png)

---

### Step 11: Verify Secondary NIC Failover

Execute:

```bash
cat /proc/net/bonding/bond0
```

Expected output:

```text
Currently Active Slave: nic2
```

This confirms that nic2 has taken over from nic1.

Also verify that the continuous ping remains successful or resumes after a brief interruption.

![NIC_Failover](Images/NIC_Failover.png)

---

### Step 12: Rollback Configuration If Bonding Fails

If the bonding configuration fails, restore the original network configuration.

Restore the backup:

```bash
cp /etc/network/interfaces.backup /etc/network/interfaces
```

Apply the restored configuration:

```bash
ifreload -a
```

Verify the IP address:

```bash
ip addr
```

Verify the routing table:

```bash
ip route
```

Confirm that the original network connectivity has been restored.

![Network_Rollback](Images/Network_Rollback.png)

---

## Useful Linux Commands

| Command | Description |
|---|---|
| `ip addr` | Display IP addresses |
| `ip route` | Display routing table |
| `ip link show` | Check network interface status |
| `ip -s link` | Display network statistics |
| `cat /proc/net/bonding/bond0` | Check bonding status |
| `ifquery --check -a` | Validate network configuration |
| `ifreload -a` | Apply network configuration |
| `ping 192.168.x.1` | Test gateway connectivity |

---

## NIC Bonding Workflow

1. Connect two LAN cables to the Proxmox server.
2. Take a backup of the existing network configuration.
3. Configure bond0 in Active-Backup mode.
4. Configure nic1 as the primary interface.
5. Configure nic2 as the backup interface.
6. Configure vmbr0 with the server IP address.
7. Validate and apply the network configuration.
8. Verify bonding status and network connectivity.
9. Disconnect the primary NIC.
10. Verify automatic failover to the secondary NIC.

---

## Final Result

* NIC bonding successfully configured in Proxmox VE.
* Active-Backup mode successfully implemented.
* nic1 configured as the primary interface.
* nic2 configured as the backup interface.
* Server IP and gateway successfully verified.
* Automatic NIC failover successfully tested.
* Network redundancy achieved.

---

## Notes

* Always take a backup before modifying network configuration.
* Verify physical NIC names before applying changes.
* Both switch ports must provide the same Layer-2 network.
* Perform network changes using the physical console or out-of-band management.
* Test failover before using the configuration in a production environment.
