---
title: PacketFence Configuration
description: Create the roles, map them to VLANs on the network device and set up the registration network.
---

## Overview

Once the [installation](/docs/packetfence-install) and the [RADIUS connection](/docs/radius-connection) are done, PacketFence has to decide which VLAN a user gets. That takes three pieces: a **role** per group of users, a **role-to-VLAN map** on the network device, and a way to give a user a role (an authentication rule).

| Role     | VLAN | Used for                       |
| -------- | ---- | ------------------------------ |
| staff    | 10   | Staff and teachers             |
| students | 20   | Students                       |
| iot      | 30   | Printers and IoT devices (MAB) |
| guest    | 40   | Guests (role already existed)  |

The VLANs must exist in [OPNsense](/docs/opnsense-vlans-dhcp) and [Omada](/docs/omada-vlans) first.

---

## Create the roles

**Step 1, Roles:** in _Configuration > Policies and Access Control > Roles_ click **New Role**.

![pf-23-roles-list](./images/pf-23-roles-list.jpg)

**Step 2, Fill in:** a **Name** (`staff`) and a **Description** (`Staff and teachers (VLAN 10)`). Leave the rest on the defaults and click **Create**. Repeat for `students` and `iot`.

![pf-04-role-staff-created](./images/pf-04-role-staff-created.webp)

---

## Map roles to VLANs

PacketFence picks the switch entry that matches the address the RADIUS request comes from. Here that is `192.168.0.0/24`, which covers the AP.

**Step 1, Switch entry:** open _Configuration > Policies and Access Control > Network Devices > Switches_ and click `192.168.0.0/24`.

![pf-24-switches-list](./images/pf-24-switches-list.jpg)

**Step 2, Roles tab:** **Role by VLAN ID** is on, and every role has a VLAN field.

![pf-07-switch-roles-tab](./images/pf-07-switch-roles-tab.webp)

**Step 3, VLAN IDs:** `guest` 40, `iot` 30, `staff` 10, `students` 20 and `registration` 50. Leave `isolation` (3), `voice` (5) and `REJECT` (-1) as they are. Click **Save**.

![pf-08-role-vlan-filled](./images/pf-08-role-vlan-filled.webp)

After a successful login PacketFence now answers with `Tunnel-Type = VLAN (13)`, `Tunnel-Medium-Type = 802 (6)` and `Tunnel-Private-Group-Id` set to the role's VLAN. The Omada profile has VLAN assignment on, so the AP applies it.

<Callout type="warn" title="Switch type for role changes">
For a device to move from the registration VLAN to its role VLAN, PacketFence must be able to disconnect it. The `Generic` type cannot do that. Set the switch type to **Ruckus Wireless Controllers** with deauthentication method **RADIUS**, see [BYOD onboarding](/docs/byod-onboarding#make-the-role-move-work).
</Callout>

---

## Registration network

Unregistered devices are placed in VLAN 50, where PacketFence serves DHCP, DNS and the portal itself.

**Step 1, New VLAN:** in _Configuration > Network Configuration > Networks > Interfaces_ use **New VLAN** on the `eth1` row. VLAN `50`, IPv4 `192.168.50.10`, netmask `255.255.255.0`, type **Registration** and **Enable DHCP Server** on. `eth1` must be up first.

![pf-21-eth1-vlan50-registration-form](./images/pf-21-eth1-vlan50-registration-form.webp)

**Step 2, Narrow the range:** PacketFence creates the Layer 2 network `192.168.50.0` with `.10` to `.246`. Narrow it to `.100` to `.200` under _Layer2 Networks_.

**Step 3, Portal on eth0:** in the `eth0` interface add `portal` to **Additional listening daemon(s)**, save, and restart `haproxy-portal` and `iptables` under _Status > Services_.

![pf-19-eth0-portal-daemon](./images/pf-19-eth0-portal-daemon.webp)

<Callout type="warn" title="Portal on the management address">
This puts the portal next to the admin UI. That is fine for the lab. In production the portal belongs on its own interface, not on management.
</Callout>

---

## Give a user a role

- **Local users:** the role is chosen when the user is created, under _Users > Create > Single_, in the **Actions** section at the bottom (action _Role_).
- **Entra ID users:** an authentication rule on the source assigns the role, see [BYOD onboarding](/docs/byod-onboarding#the-openid-source-in-packetfence).

---

## Test

1. Create two local users, `staff-test` (role `staff`) and `student-test` (role `students`), and type the passwords yourself.
2. Connect to `NAC2` with each. The staff client should get `192.168.10.x` and the student client `192.168.20.x`.
3. Check _Auditing > RADIUS Audit Log_ for the role and VLAN, _Omada > Clients_ for the VLAN and _OPNsense > Dnsmasq > Leases_ for the address.

![pf-25-radius-audit-log](./images/pf-25-radius-audit-log.jpg)
