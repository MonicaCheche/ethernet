# 🌐 Zybo Z7-20 Ethernet lwIP Echo Server & Realtek PHY Guide

This guide details the complete hardware configuration in **Vivado**, software setup in **Vitis**, and troubleshooting steps required to get the lwIP TCP Echo Server running on a **Zybo Z7-20** board (Hardware Revision Rev D.0 or newer) with a direct PC connection.

---

## 🛠️ Step 1: Vivado Hardware Design

1. Create a new Vivado project targeting the **Zybo Z7-20** board.
2. Create a **Block Design** and add the **Zynq7 Processing System** IP core.
3. Run **Block Automation** to apply the preset board configurations.
4. Double-click the Zynq Processing System and ensure **Ethernet (ENET0)** is enabled (mapped to MIO pins), along with the appropriate clock and timer configurations required by the application.
5. Validate the design, generate the HDL wrapper, and **Generate Bitstream** (or directly export the hardware description file).
6. Export the hardware to generate the `.xsa` file:
   * Go to **File > Export > Export Hardware**, choose **Include bitstream**, and save it for Vitis.

---

## 💻 Step 2: Vitis Software Setup & lwIP Configuration

1. Open **Vitis** and import/create your Platform Component using the generated `.xsa` file.
2. Create an **Application Component** using the standard **`lwIP TCP Echo Server`** example template.
3. **Disable DHCP**: 
   * Since the Zybo board is connected directly to your PC (without an intermediate router or DHCP server), open the application/BSP settings (via `vitis-comp.json` or BSP configuration) and change `lwip_dhcp` from `true` (`1`) to `false` (`0`).
4. **Configure MAC & Static IP**:
   * Open `main.c` and update the hardware MAC address matching your Zybo board label:
     ```c
     unsigned char mac_ethernet_address[] = { 0x00, 0x18, 0x3e, 0x04, 0xe8, 0x35 };
     ```

---

## 🔍 Step 3: Debugging & Fixing Realtek PHY Issues (Rev D.0+ Boards)

### ⚠️ The Problem
When running the default template, the UART console logs an initialization failure:

```text
----- lwIP TCP echo server ------
TCP packets sent to port 6001 will be echoed back
Start PHY autonegotiation 
Waiting for PHY to complete autonegotiation.
autonegotiation complete 
Phy setup error 
Phy setup failure init_emacps
```

## Root Cause Analysis

    What is an Ethernet PHY? The Realtek chip on the board serves as the Physical Layer (PHY) chip. Its sole mission is to take data generated inside the Zynq chip and physically transmit it across the ethernet cable, or receive incoming electrical signals.

    Debugging with Breakpoints:

        Setting a breakpoint inside detect_phy() (located in xemacpsif_physpeed.c) confirms that the correct phy_reg, phy_address, and phy_id are found, successfully identifying the Realtek chip.

        Proceeding to get_IEEE_phy_speed() reveals an issue: reading register 0x11 returns value 0x28 (translating to 10 in bit fields), which indicates a 100 Mbps mismatch on newer board revisions (Rev D.0+), causing autonegotiation setup errors.

## 🛠️ The Solution

    According to Digilent community documentation for newer Zybo Z7-20 revisions, autonegotiation with the default Xilinx drivers often fails.

    Open xemacpsif_physpeed.c (or xaxiemacif_physpeed.c) and modify get_Realtek_phy_speed() (or bypass autonegotiation).

    Force the transmission speed directly to 1000 Mbps by bypassing the faulty autonegotiation logic.

## 🚀 Step 4: PC Network Configuration (Direct Connection)

Because there is no DHCP server (router) in a direct PC-to-Board connection, both devices are initially unaware of each other's network identity. You must manually assign static IP addresses within the same subnet.
1. Check PC Network Interfaces

Run the following command to check your computer's network interface names and states:
Bash

ip link show

    lo (Loopback Interface): Virtual internal interface (127.0.0.1) used for local self-communication.

    enp7s0 (Ethernet Interface): Physical wired interface used to connect your PC directly to the Zybo board. State UP and LOWER_UP indicate the physical link is active.

    wlp0s20f3 (Wi-Fi Interface): Wireless network card.

2. Configure PC Static IP

Since there is no automatic IP assignment via DHCP, add a static IP address in the 192.168.1.x subnet to your PC's ethernet interface:
Bash

sudo ip addr add 192.168.1.11/24 dev enp7s0

Verify the interface status and assigned IP:
Bash

ip a show dev enp7s0

Expected output snippet:
Plaintext

2: enp7s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
   link/ether 38:a7:46:47:b9:56 brd ff:ff:ff:ff:ff:ff
   inet 192.168.1.11/24 brd 192.168.1.255 scope global enp7s0

3. Expected Successful UART Output

After building and running the fixed firmware, your serial terminal should output:
Plaintext

----- lwIP TCP echo server ------
TCP packets sent to port 6001 will be echoed back
DEBUG: Bypassing autonegotiation, force 1000Mbps
Using default Speed from design
link speed for phy address 1: 1000
Board IP: 192.168.1.10
Netmask : 255.255.255.0
Gateway : 192.168.1.1
TCP echo server started @ port 7

🧪 Step 5: Testing the Connection

Test the communication from your PC using ping (which sends ICMP Echo Request packets to verify reachability):
Bash

ping 192.168.1.10

Connect to the echo server port via telnet:
```Bash

telnet 192.168.1.10 7
```
(Type any character, such as z, and verify that it echoes back immediately).
Plaintext
```Bash
Trying 192.168.1.10...
Connected to 192.168.1.10.
Escape character is '^]'.
z
z

