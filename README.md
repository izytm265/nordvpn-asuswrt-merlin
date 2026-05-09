# NordVPN Asus Merlin Setup Guide: How to Install NordVPN on AsusWRT-Merlin Firmware, Which Routers Are Compatible, OpenVPN vs WireGuard Explained, and How to Enable Split Tunneling — Plus Full Plan Comparison

If you've been running Asus Merlin firmware and you've been trying to get NordVPN working on it, you're not alone. This is one of the most common questions in the SNBForums community, and there's a reason for that: the combination is genuinely powerful, but the setup isn't exactly a one-click affair. Between tracking down the right `.ovpn` file, figuring out service credentials, and getting DNS to behave, there are about four different spots where things can go sideways.

This guide walks through all of it. By the end, your whole home network — every phone, TV, console, laptop — runs through NordVPN without touching a single device individually.

---

## Why Bother Putting NordVPN on Your Router?

Installing NordVPN at the router level solves a very specific problem: not every device in your house can run a VPN app. Your PlayStation? No NordVPN app. Your smart TV? Same story. Your kid's Chromebook on basic firmware? Probably not. Your network-attached storage box? Definitely not.

When NordVPN lives on the router, every device on the Wi-Fi inherits the VPN connection automatically. You get consistent, whole-home privacy coverage without juggling individual apps or burning through device connection slots.

There's a practical bonus too. NordVPN allows up to 10 simultaneous device connections per account. If you have 12 devices and you're running the app on each one, you're over the limit. Running it on the router counts as a single connection, then covers everything downstream.

---

## What Is AsusWRT-Merlin, and Why Does It Matter?

AsusWRT-Merlin is a community-built firmware for Asus routers, maintained by developer RMerlin. It's built on top of Asus's own firmware but adds meaningful extras: a more capable OpenVPN client, WireGuard client support on newer models, VPN Director for per-device routing rules, and a generally more stable experience.

Stock Asus firmware has an OpenVPN client too, but it's more limited. Merlin adds features like:

- **VPN Director** — granular per-device or per-IP routing (send specific devices through VPN, others through regular WAN)
- **Kill Switch** — drop internet access if the VPN tunnel goes down, preventing accidental exposure
- **Cipher Negotiation** — lets the router and VPN server agree on the best available encryption without manual fiddling
- **WireGuard client** — available on supported models, for significantly faster throughput

If you're serious about VPN-at-the-router, Merlin is the firmware you want.

---

## Compatible Asus Routers for NordVPN

Most Asus routers running Merlin firmware can connect to NordVPN via OpenVPN. Popular models confirmed to work include the RT-AX86U, RT-AX68U, RT-AX88U, RT-AC86U, RT-AC68U, and the gaming-focused GT series.

A few things to note:

- The **RT-AC66U (non-B1)** and **RT-N66U** are not supported by NordVPN's service.
- Standard AsusWRT and Merlin routers do **not** support NordLynx (NordVPN's WireGuard-based protocol) natively — you connect via OpenVPN UDP/TCP instead.
- WireGuard client support in Merlin exists but requires disabling NAT acceleration, which can cap throughput around 300 Mbps and create a CPU bottleneck. For most home users on connections under 300 Mbps, OpenVPN is actually the more pragmatic choice at the router level.

---

## Step-by-Step: How to Set Up NordVPN on Asus Merlin (OpenVPN)

### Step 1 — Get Your NordVPN Service Credentials

This trips up a lot of people. The username and password you use to log into your NordVPN account are **not** the credentials you enter into the router. Manual setup uses separate service credentials.

Log into your Nord Account, click NordVPN, then go to **Manual setup** and click **Service credentials**. Copy the username and password displayed there. Keep that tab open.

### Step 2 — Download the OpenVPN Configuration File

Still in your Nord Account, navigate to the **NordVPN server recommendation page**. Click **Recommended Server** to have NordVPN suggest the fastest server based on your location. Then click **Show Available Protocols** and hit **Download Config** next to **OpenVPN UDP**.

This downloads an `.ovpn` file to your computer. Don't open or modify it — just know where it is.

UDP is generally recommended over TCP for speed. If you experience connection instability, you can try a TCP config file instead.

### Step 3 — Log Into the Merlin Control Panel

Open a browser on any device connected to your router and navigate to `192.168.1.1`. If that doesn't work, try `192.168.50.1` or type `router.asus.com` directly into the address bar. Enter your admin credentials (default is `admin` / `admin` if you haven't changed them, though you absolutely should).

### Step 4 — Configure the OpenVPN Client

In the left sidebar, click **VPN**, then go to the **OpenVPN Clients** tab (labeled **VPN Client** on some firmware versions).

Click **Add Profile** at the bottom of the page.

Fill in the following:

| Field | Value |
|---|---|
| Description | A name for this connection (e.g., "NordVPN US") |
| Automatic Start at Boot | **Yes** (to reconnect automatically on reboot) |
| Accept DNS Configuration | **Strict** (lets NordVPN's DNS handle resolution, prevents DNS leaks) |
| Redirect Internet traffic through tunnel | **Yes (All)** or **VPN Director** (for per-device rules) |
| Kill Switch | **Yes** (recommended) |
| Username | Your NordVPN service credential username |
| Password | Your NordVPN service credential password |

Click **Choose File** next to the upload option, select the `.ovpn` file you downloaded in Step 2, and click **Upload**.

Most fields will auto-populate from the config file. The username and password fields are the only ones you'll need to fill in manually.

### Step 5 — Configure DNS Settings

In the left sidebar, click **WAN**. Find the **Connect to DNS Server automatically** field and set it to **No**. Then fill in NordVPN's DNS servers:

- **DNS Server 1:** `103.86.96.100`
- **DNS Server 2:** `103.86.99.100`

Click **Apply** and wait a few seconds for the settings to save.

### Step 6 — Activate the Connection

Go back to the VPN Client tab. Your newly created profile should appear. Click **Activate**. Within a few seconds, a blue checkmark should appear in the **Connection Status** column.

To verify you're connected, visit any IP-check website. Your displayed IP address should be different from your normal ISP-assigned address and will reflect the NordVPN server's location.

---

## VPN Director: The Merlin Feature That Changes Everything

VPN Director is Merlin's name for policy-based routing — the ability to decide which devices use the VPN tunnel and which go through regular WAN.

A common use case: you want your laptop and phone through NordVPN at all times, but your smart TV goes directly to the internet for better streaming performance (since some platforms detect and block VPN connections). Or you want your VoIP device to skip the VPN entirely because voice quality degrades with added latency.

To set this up, when configuring your OpenVPN client, set **Redirect Internet traffic through tunnel** to **VPN Director** rather than **Yes (All)**. Then navigate to the **VPN Director** tab and add rules:

- **All devices through VPN:** Source IP `192.168.1.0/24`, Interface `VPN`
- **Specific device through WAN:** Source IP `192.168.1.x` (your device's IP), Interface `WAN`

Order matters — more specific rules should come before broader ones.

This is one area where Merlin's firmware meaningfully outperforms stock Asus firmware, and it's the feature that makes router-level VPN genuinely flexible rather than all-or-nothing.

---

## OpenVPN vs WireGuard on Asus Merlin: An Honest Breakdown

WireGuard is significantly faster than OpenVPN in lab tests — speed benchmarks show WireGuard consistently outperforming OpenVPN by over 75% on high-speed connections, with some tests showing 900+ Mbps via WireGuard versus 220 Mbps via OpenVPN on a gigabit connection.

That said, on Asus Merlin at the router level, the calculus is different.

To use WireGuard on Merlin, you need to disable NAT acceleration. Once you do that, your router's NAT processing falls back to software mode, which caps overall throughput at roughly 300–350 Mbps regardless of protocol. At that point, you're not gaining much from WireGuard's speed advantage — you're just adding complexity.

**The practical recommendation:** If your home internet connection is under 200 Mbps, WireGuard might still give you slightly better results due to lower CPU overhead. If your connection is 300 Mbps or more, OpenVPN UDP on Merlin is the more stable and straightforward choice — and the speed difference in real-world router use is minimal.

If you want WireGuard's full speed benefit with NordVPN, the better approach is running the NordVPN native app (which uses NordLynx, their WireGuard implementation) directly on devices rather than at the router level.

---

## NordVPN Plans: Full Comparison

NordVPN offers four plan tiers. Every plan includes access to 6,000+ servers across 110+ countries, AES-256 encryption, a no-logs policy, a kill switch, and up to 10 simultaneous device connections. The tiers differ in the extras bundled on top.

| Plan | Key Features | Monthly (1-month) | Monthly avg (1-year) | Monthly avg (2-year) | Get Started |
|---|---|---|---|---|---|
| **Basic** | VPN + Threat Protection (ad/malware blocking) | $12.99 | $4.59/mo ($68.85/yr) | from $3.09/mo |  [Get NordVPN Basic](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144) |
| **Plus** | Basic + Threat Protection Pro + NordPass password manager + Data Breach Scanner | $13.99 | $5.49/mo ($82.35/yr) | from $3.59/mo |  [Get NordVPN Plus](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144) |
| **Complete** | Plus + 1TB NordLocker encrypted cloud storage | $14.99 | $6.49/mo ($97.35/yr) | from $4.99/mo |  [Get NordVPN Complete](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144) |
| **Prime** | Complete + NordProtect (identity theft insurance up to $1M, dark web monitoring, cyber extortion protection) — US only | $16.59 | $8.09/mo ($127.35/yr) | from $6.99/mo |  [Get NordVPN Prime](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144) |

All plans come with a **30-day money-back guarantee** — no risk to try it out. Two-year plans offer the best monthly rate and often include bonus months as part of promotional offers.

For most Asus Merlin users who are primarily interested in the VPN functionality, **Basic** covers everything you need for router-level setup. If you want the better ad and malware protection layer and a solid password manager thrown in, **Plus** adds meaningful value for only a dollar or two more per month.

👉 [View current NordVPN deals and pricing](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144)

---

## Troubleshooting Common Issues

**The VPN connects but traffic isn't routing through it.** This often happens when using VPN Director rules incorrectly. Check that your routing rules are ordered with the more specific rule (e.g., a single device going to WAN) listed below the broader rule (the whole subnet going to VPN). Also verify that "Redirect Internet traffic through tunnel" is set to "VPN Director" rather than "No."

**DNS leaks showing my real location.** Set Accept DNS Configuration to **Strict** (not Exclusive or Disabled) in the OpenVPN client settings, and confirm that your WAN DNS is set to NordVPN's servers (`103.86.96.100` and `103.86.99.100`) rather than auto-detect.

**The router uses VPN credentials from NordVPN website login, but it still shows "Authentication Failed."** Manual configuration uses a separate credential set, not your email and password. Log into your Nord Account, go to Manual setup under NordVPN, and retrieve the distinct service credentials from there.

**Short window of unprotected traffic on router reboot.** This is a known behavior in Merlin's OpenVPN implementation — there's a brief gap while the VPN is initializing at boot before the tunnel is fully established. Enabling the Kill Switch helps, but it doesn't fully eliminate the window. For high-security environments, a startup script workaround exists in the SNBForums community.

---

## Is This Setup Worth It?

Running NordVPN on Asus Merlin is the right call if you have devices in your home that can't run a VPN app — game consoles, smart TVs, streaming sticks, IoT devices — and you want consistent coverage across all of them without managing individual apps.

The setup takes maybe 20-30 minutes the first time, and once it's done, it runs automatically in the background. Every reboot, every device, the VPN is just there.

Combined with VPN Director, you get a level of control over which traffic goes where that you simply can't get from device-level apps alone. Want your work laptop to bypass the VPN so you can access your corporate network? Done. Want your gaming console to go direct because latency matters? Easy. Want everything else locked behind NordVPN? That too.

👉 [Start protecting your whole network with NordVPN](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144) — all plans come with a 30-day money-back guarantee, so there's nothing to lose testing it with your Merlin setup.
