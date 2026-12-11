# Current Task — updated 2026-12-11 00:48 SAST

## Status: 🟢 GREEN — tracking+ngkerk flaps STOPPED on their own at 22:03Z (self-reconnect after precheck) → 45 min clean · 9/9 hosts 200 · 8/8 ports 200 · 🔴 macOS auto-update STILL ARMED + AC (18th ask) · backup 02:00 ✅ · gateway RSS 711MB · disk 43% / 21Gi free · runway ~48 days · en0 inactive

### 00:48 SAST (Dec 11) — heartbeat: all green, flap resolved without restart
- **tracking & ngkerk: 0 failures 22:04Z→22:48Z (45 min).** Both had failed continuously 20:00Z→22:03Z (tracking 6–18 hits/10min, ngkerk 169 hits since 19:00Z), then at **22:03:08Z both dropped connIndex 0/1/2, ran a full precheck (QUIC + HTTP/2 + API all pass, `hard_fail=false`) and re-registered cleanly**. ⇒ Planned "restart those two services" **NOT needed** — self-healed; no blip taken.
- **Root cause remains the network change** (21:40 SAST new DHCP lease `192.168.31.193`, router `192.168.31.1`, 5GHz ch44). All other 5 connectors (main/fred/enrol/files/river-whisperer) clean since 19:40Z.
- **Service:** 8/8 ports 200; **9/9 hosts 200** (incl. theriverwhisperer.co.za, ngkerk, tingalingschools.com, app.autoeffortless.com).
- **Watchdog ok** 00:41:37 (balance 200, cny −0.37, best_cny_equiv **65.11**, inference 200, gateway 200, `alerted_at 0`) ⇒ −0.14/4h ⇒ **~48 days runway**. Site monitor **OK 00:40:10** (index-sEmt_7y6.js, render clean).
- **Enrol** `/api/enrol/health` ok 00:48:10 — 106 cols / 2 subs / 0 pending / dryRun=false, sheet configured.
- **Host:** backup `2026-12-10_02-00` ✅; disk **43% (21Gi free)**; load 1.84/1.76/1.72; uptime **24d 21:38**; Gateway RSS **711MB**; 21 autoeffortless plists loaded; AC power; no `/macOS Install Data`.
- **🔴 macOS auto-update still armed + AC (18th ask):** `AutomaticallyInstallMacOSUpdates=1`. Queued macOS 27.2.1 (11.2GB, restart) + Tahoe 26.7.3 (3.1GB, restart) + Safari 27.2. **Ask:** "off" = disable now; or name a window and I supervise + verify 9 tunnels / 21 agents / 9 hosts after.
- **Next:** watch for a third flap cluster; if tracking/ngkerk flap again *and* hosts drop, restart just those two. Otherwise promote the http2-fallback / Ethernet-to-en0 escalation as the real fix.

### 22:48 SAST (Dec 10) — heartbeat: network changed (new subnet + 5GHz), tunnels self-healed, 2 connector flaps
- **Root cause of today's errish (1799):** en1 got a **new DHCP lease at 21:40:35 SAST** — `yiaddr 192.168.31.193`, router `192.168.31.1`, `LastFailureStatus: network changed` (previous subnet was 192.168.3.x). Burst 19:40:29–19:40:36Z = `failed to dial to edge with quic: sendmsg: network is unreachable` (sockets still bound to old IP) → **every connector re-registered 19:40:42–19:41:11Z (≤36s)**. Zero user impact.
- **Wi-Fi now 5GHz ch44 (160MHz), 802.11ac** — was 2.4GHz-only. ✅ Standing escalation #3 partly resolved. `en0` still **inactive** (Ethernet still unplugged, escalation #2 open).
- **Post-change residual:** `tracking` connIndex=2 and one `ngkerk` connector cycling ~ every 5 min (`control stream encountered a failure while serving`). Last errish **20:49:47Z**; quiet 20:50–20:53Z. main/fred/enrol/files/river-whisperer clean since 19:40Z.
- **Service:** 8/8 ports 200; **9/9 hosts 200** — note River Whisperer public host is **theriverwhisperer.co.za** (not riverwhisperer.autoeffortless.com; my first probe used the wrong name → false 000, verified 200).
- **Watchdog ok** 22:41:19 (balance 200, cny −0.37, best_cny_equiv **65.25**, inference 200, gateway 200, `alerted_at 0`) ⇒ −0.07/2h ⇒ **~48 days runway**. Site monitor **OK 22:40:10** (index-sEmt_7y6.js, render clean).
- **Enrol** `/api/enrol/health` ok 22:49:38 — 106 cols / 2 subs / 0 pending / dryRun=false, sheet configured.
- **Local DNS oddity:** mDNSResponder not answering on `::1:53` **or** `127.0.0.1:53` (5/5 timeouts each) → source of `Failed to refresh protocol … lookup protocol-v2.argotunnel.com on [::1]:53`. Router 192.168.31.1 answers NOERROR. cloudflared falls back; non-fatal.
- **Host:** backup `2026-12-10_02-00` ✅; disk **45% (19Gi free)**; load 2.11/1.81/1.71; uptime **24d 19:40** (no reboot); Gateway RSS **697MB**; 31 plists / 21 loaded.
- **🔴 macOS auto-update still armed + AC (17th ask):** `AutomaticallyInstallMacOSUpdates=1`, `AutomaticDownload=1`; queued **macOS 27.2.1 (11.2GB, restart) + macOS Tahoe 26.7.3 (3.1GB, restart) + Safari 27.2**. No setting touched. **Ask:** "off" = disable both now; or name a window and I supervise + verify 9 tunnels / 21 agents / 9 hosts after.
- **Plan:** if tracking/ngkerk still flapping at 00:48 heartbeat, restart only those two cloudflared services (other connectors cover; ~2s blip).

## Previous entries (newest first)

### 20:48 SAST (Dec 10) — heartbeat: all green, 5h57m clean, 16th auto-update ask
- **Tunnel:** last failure line of any kind **11:10:06Z** (`datagram manager` WRN, non-fatal). Grep for `control stream encountered a failure|Serve tunnel error` in all 5 logs for **13:00Z→18:48Z = 0 hits** ⇒ clean since restart (12:51Z). Remaining noise = `Failed to refresh DNS local resolver` (main 122 / tracking 131 / fred 198 / enrol 202 / files 216 lifetime) = router/ISP resolver, zero impact.
- **Service:** 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **9/9 public hosts 200**.
- **Watchdog `ok`** (20:41): balance 200 available, cny −0.37, inference 200, gateway 200, `alerted_at 0`. Site monitor **OK 20:40** (bundle index-sEmt_7y6.js, render clean).
- **Enrol health `ok`** (20:48:54): 106 cols / 2 subs / 0 pending / dryRun=false, sheet configured.
- **Backup `2026-12-10_02-00` ✅**; disk **44% (20Gi free)**; load 2.06/1.76/1.75; uptime **24d 17:39**; no `/macOS Install Data`.
- **Gateway RSS 694MB** PID 18574 (694 @20:48, 653 @18:48) — sawtooth/GC, no leak; restart threshold >2GB unchanged.
- **Traffic:** 0 site_hits today; Dec 9 closed 7, Dec 8 15, Dec 7 5.
- **Network:** en1 active 192.168.3.54, en0 **inactive**, 2.4GHz — unchanged root cause.
- **🔴 macOS AUTO-UPDATE STILL ARMED, on AC:** `AutomaticallyInstallMacOSUpdates=1`, `AutomaticDownload=1`, `CriticalUpdateInstall=1`; queued **macOS Tahoe 26.7.3 (3.1GB, restart) + macOS 27.2.1 (11.2GB, restart) + Safari 27.2**. No setting touched.
  - **Ask (16th, one word):** "off" = disable auto-install + auto-download now; or name a window and I supervise + verify 9 tunnels / 21 loaded agents / 9 hosts after.
- **ESCALATE to Mr D (16th):** (1) macOS auto-update/reboot armed + AC, (2) **Ethernet into en0** (root cause of every QUIC/DNS flap), (3) 5 GHz SSID, (4) cloudflared 2026.5.2 → 2026.12.0, (5) `--protocol http2` fallback.

### 18:48 SAST (Dec 10) — heartbeat: all green, 5h58m clean, 15th auto-update ask
- Tunnel: last real failure 12:50:39Z (pre-restart); 0 ctrl-stream hits 13:00Z→23:00Z. Watchdog ok (18:20/18:30/18:40), **best_cny_equiv 65.46** (16:40: 65.53 ⇒ −0.07/2h ⇒ **~0.8–1.3 CNY/day ⇒ ~48 days**). Ports 8/8, hosts 9/9. Enrol `ok` (106 cols/2 subs). Backup ✅, disk 44% (20Gi free), load 1.71, uptime 24d 15:38. Gateway RSS 653MB. Gateway auto-update armed (15th ask). 31 plists / 21 loaded — nothing missing. 0 traffic today.

### 12:48 SAST (Dec 10) — heartbeat: green service, ⚠️ 13min tunnel conn-index flap (no impact)
- Blip 10:36–10:50Z: main connIndex=1 looping (21 failures) + tracking connIndex=3 (24 failures); 3/4 indexes healthy each. fred/enrol/files recovered cleanly at 10:36–10:41Z. **No restart** — service 200 throughout, 9/9 hosts 200 sampled 3× during flap. Historical ctrl-stream clusters Nov 5/6, Nov 13/14/15 (ISP/Wi-Fi path, not config). Watchdog ok; **best_cny_equiv 65.75**. Auto-update armed (12th ask). Backup ✅, disk 44%, load 1.38, uptime 24d 09:38, GW RSS 705MB.
