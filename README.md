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
