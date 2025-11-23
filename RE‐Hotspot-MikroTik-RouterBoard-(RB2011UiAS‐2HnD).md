# RE-Hotspot MikroTik RouterBoard (RB2011UiAS-2HnD)

**Configuration + Access + Maintenance Playbook (2025-11-23)**

This document explains **what this RouterBoard does**, **how it is configured**, **how to access it (with redundancy)**, and **how to troubleshoot common failures**.
It is written so that a future admin can recover the device even if IP access breaks again.

---

## 1. Purpose / Intent of the Device

This MikroTik (`RB2011UiAS-2HnD`) provides a **guest Wi-Fi hotspot** that is:

1. **Internet-enabled only during defined hours**
2. **Isolated from the building LAN**
   (prevents guests from discovering building devices: Netgear switches, sound consoles, wireless mic receivers, racks, etc.)
3. **Simple to administer and recover**

---

## 2. Hardware + Software Inventory

* **Model**: MikroTik RouterBoard `RB2011UiAS-2HnD`
* **RouterOS generation**: v6-series syntax (SNTP/NTP client)
* **Ports**:

  * `ether1` renamed **Wan** → upstream/building network
  * Other ether ports bridged for admin LAN
  * `wlan1` → guest hotspot AP
* **Wireless**:

  * `wlan1` in **ap-bridge** mode
  * SSID: **RE Hotspot** (sometimes shown as `RE_Hotspot`)

---

## 3. Logical Topology (High Level)

```
[Building Network / Upstream Router]
                |
             (ether1)
             [Wan]
                |
        +----------------+
        | MikroTik RB2011|
        +----------------+
          |           |
     [bridge]   [wirelessBridge]
   Admin LAN         Guest LAN
  192.168.88.0/24   192.168.50.0/24
          |           |
   Wired admin ports  wlan1 (RE Hotspot)
```

### Key invariant:

**Guests live ONLY on 192.168.50.0/24** and are **NATed out via Wan**.
**Admins live ONLY on 192.168.88.0/24** and can manage the router.

---

## 4. Interfaces, Bridges, and Membership

### 4.1 Interfaces

* **Wan** = `ether1`

  * DHCP client enabled to get upstream IP.
* **wlan1**

  * Guest access point.

### 4.2 Bridges

* **bridge** (admin LAN bridge)

  * Contains most Ethernet ports.
  * Management IP belongs here.
* **wirelessBridge** (guest bridge)

  * Contains `wlan1`.
  * Guest subnet belongs here.

### 4.3 Bridge Ports (expected)

* `wlan1` → `wirelessBridge`
* multiple ether ports → `bridge`
* `Wan` (`ether1`) is **NOT** in any bridge.

---

## 5. IP Addressing Plan

### 5.1 Admin / Wired LAN

* **Subnet**: `192.168.88.0/24`
* **Router mgmt IP**: `192.168.88.1/24` on **bridge**
* **DHCP for admins**: enabled on bridge

  * pool: `192.168.88.10–192.168.88.254` (approx.)

### 5.2 Guest Wi-Fi LAN

* **Subnet**: `192.168.50.0/24`
* **Gateway**: `192.168.50.1/24` on `wirelessBridge`
* **DHCP for guests**: enabled on `wirelessBridge`

  * pool: `192.168.50.10–192.168.50.254`

### 5.3 WAN / Upstream

* **Interface**: `Wan` (ether1)
* **Addressing**: upstream DHCP

  * e.g., `192.168.0.193/24` (dynamic)

---

## 6. DHCP Configuration

### 6.1 Guest DHCP (wirelessBridge)

* Interface: `wirelessBridge`
* Network:

  * `address=192.168.50.0/24`
  * `gateway=192.168.50.1`
  * `dns-server=192.168.50.1,1.1.1.1`

### 6.2 Admin DHCP (bridge)

* Interface: `bridge`
* Network:

  * `address=192.168.88.0/24`
  * `gateway=192.168.88.1`
  * `dns-server=192.168.88.1,1.1.1.1`

---

## 7. Routing + NAT

### 7.1 Default Route

* Default route installed via WAN DHCP client (or static backup):

  * gateway = upstream router (e.g., `192.168.0.1`)

### 7.2 NAT

One explicit NAT rule exists:

* **Masquerade guest subnet out Wan**

  * `src-address=192.168.50.0/24`
  * `out-interface=Wan`
  * `action=masquerade`

This is what gives guests Internet while keeping them unroutable from upstream.

---

## 8. Firewall Rules (Security + Schedule)

### 8.1 Isolation (Guests → Building LAN)

Explicit forward drop rule:

* **Drop anything from guests to upstream LAN**

  * `src=192.168.50.0/24`
  * `dst=192.168.0.0/24`
  * action: drop
    This prevents guest discovery of building devices even if a future admin mis-bridges.

### 8.2 Time-Based Guest Internet Schedule

Schedule is enforced in the **forward chain** for guest subnet.

**Current policy (simple + reliable):**

* **Mon–Sat:** guests **blocked** from Internet
  `00:01 → 06:29`
* **Sunday:** guests **allowed all day**

Implementation:

* forward drop rule matching:

  * `src-address=192.168.50.0/24`
  * time window `0h1m-6h29m, mon–sat`
  * action `drop`

---

## 9. Time Sync (Critical for Schedule)

This router uses RouterOS v6 SNTP/NTP client.

### 9.1 Timezone

* `America/Toronto`
* autodetect disabled to prevent upstream override.

### 9.2 SNTP/NTP client

* enabled
* unicast mode
* servers:

  * `0.ca.pool.ntp.org`
  * `1.ca.pool.ntp.org`

Verification commands:

```routeros
/system clock print
/system ntp client print
/log print where topics~"ntp"
```

---

## 10. Services / Platform Hardening

### 10.1 Disabled services (attack surface reduced)

* telnet
* ftp
* api
* api-ssl

### 10.2 Restricted services (mgmt subnet only)

* ssh → `192.168.88.0/24`
* winbox → `192.168.88.0/24` (if enabled)
* www (WebFig) → `192.168.88.0/24` (optional but recommended)

Check with:

```routeros
/ip service print
```

### 10.3 MAC-level admin limited to LAN

MAC telnet / mac-winbox only on LAN list:

```routeros
/tool mac-server print
/tool mac-server mac-winbox print
```

This prevents guests from discovering/administering device over L2.

---

## 11. Access / Administration (Redundant Paths)

### Access Rule of Thumb:

Try the simplest method first; fall back only if needed.

---

### 11.1 Normal Access (recommended)

**From a wired admin port (bridge)**

1. Plug laptop into any LAN port on the router.
2. Ensure macOS Ethernet is **Automatic (DHCP)**.
3. You should receive a `192.168.88.x` address.
4. Open WebFig (browser):

   * `http://192.168.88.1`
5. Login with admin credentials.

---

### 11.2 SSH Access (CLI)

From admin LAN:

```bash
ssh josiah@192.168.88.1
```

---

### 11.3 Emergency Access (if IP access breaks)

#### A) MAC Telnet (Layer-2, bypasses IP/firewall)

From a LAN port only:

```bash
sudo mactelnet -l
sudo mactelnet <MAC>
```

Login as admin user.

This works even if:

* IP addresses are misconfigured
* DHCP is off
* firewall blocks input

#### B) Hardware Reset (last resort)

Use only if configuration is unrecoverable or known disposable.

1. Power off
2. Hold reset button
3. Power on while holding
4. Release when LED flashes

Factory defaults after reset:

* Admin IP `192.168.88.1`
* DHCP enabled
* SSID defaults restored
* **Schedule + isolation erased** → must reapply config.

---

## 12. Routine Maintenance

### 12.1 Backup config

Before any changes:

```routeros
/export hide-sensitive file=backup_YYYYMMDD
```

Store exported text in your documentation repo.

### 12.2 Verify schedule health monthly

```routeros
/system clock print
/system ntp client print
/ip firewall filter print where comment~"GUEST SCHEDULE"
```

---

## 13. Common Configuration Changes

### 13.1 Change SSID / Wi-Fi password

```routeros
/interface wireless set wlan1 ssid="NEW_SSID"
/interface wireless security-profiles set default wpa2-pre-shared-key="NEW_PASSWORD"
```

### 13.2 Change schedule

Modify the time rule only; do not touch NAT/bridges.

Example to *change time window*:

```routeros
/ip firewall filter set [find comment~"GUEST SCHEDULE"] \
  time=17h-23h59m,mon,tue,wed,thu,fri
```

### 13.3 Add another guest AP

Add wireless interface to `wirelessBridge` and ensure it uses the same security profile & SSID policy.

---

# 14. Troubleshooting (Quick Triage)

## Symptom A: “Wi-Fi connects but no Internet”

**Most likely causes (in order):**

1. **Clock wrong** → schedule blocking guests unintentionally

   * Fix: enable SNTP, confirm date/day.
   * Check:

     ```routeros
     /system clock print
     /system ntp client print
     ```
2. **NAT rule disabled/missing**

   * Check:

     ```routeros
     /ip firewall nat print
     /ip firewall nat print stats
     ```
3. **Guest DHCP not handing out correct gateway/DNS**

   * Guest should get:

     * IP `192.168.50.x`
     * GW `192.168.50.1`
   * Check:

     ```routeros
     /ip dhcp-server print
     /ip dhcp-server network print
     /ip dhcp-server lease print
     ```
4. **WAN not getting upstream IP**

   * Check:

     ```routeros
     /ip dhcp-client print
     /ip address print where interface=Wan
     /ping 8.8.8.8 interface=Wan
     ```

---

## Symptom B: “Admin laptop gets self-assigned IP on Ethernet”

Means **no DHCP on admin LAN** or wrong port.

1. Verify you’re plugged into a LAN port (bridge), not ether1.
2. Check DHCP server:

   ```routeros
   /ip dhcp-server print
   ```
3. If missing, recreate admin DHCP on bridge.

---

## Symptom C: “Cannot ping / open 192.168.88.1”

1. Confirm laptop IP:

   * should be `192.168.88.x`
2. Confirm mgmt IP is on bridge:

   ```routeros
   /ip address print where address~"192.168.88.1"
   ```
3. If IP access still blocked, use MAC Telnet.

---

## Symptom D: “Guests can see building devices”

This should never happen if isolation rule exists.

1. Confirm guest subnet is separate bridge:

   ```routeros
   /interface bridge port print
   ```
2. Confirm explicit isolation drop is present:

   ```routeros
   /ip firewall filter print where comment~"guest -> building"
   ```

If missing, re-add immediately.

---

## Symptom E: “Schedule seems wrong”

1. Check time/date/day:

   ```routeros
   /system clock print
   ```
2. Check SNTP sync:

   ```routeros
   /system ntp client print
   ```
3. Check time rule counters:

   ```routeros
   /ip firewall filter reset-counters [find comment~"GUEST SCHEDULE"]
   /ip firewall filter print stats where comment~"GUEST SCHEDULE"
   ```

---

## Symptom F: Total lockout

Use **MAC Telnet from LAN**.
If MAC tools fail, do hardware reset and reapply config from backup export.

---

If you want, I can also turn this into a “single-page quickstart” plus a separate “full config export with annotations” for your repo.
