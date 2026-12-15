# Current Task — updated 2026-12-15 00:57 SAST

## Status: 🟢 GREEN — 4h post-recovery · 7/7 active ports 200 · 9/9 hosts 200 · tunnel clean · River Whisperer moved to GitHub Pages (22:58) · 🔴 LaunchDaemon fix + auto-update still awaiting Mr D

### 00:57 SAST (Dec 15) — heartbeat: green; River Whisperer decommissioned locally at 22:58, site now on GitHub Pages
- **Ports 7/7 active → 200** (3000/3001/3015/8091/8092/8099/18789); **hosts 9/9 → 200**. **No :8080** — see below.
- **🆕 River Whisperer:** cloudflared-riverwhisperer exited `20:58:23Z`; its server + tunnel plists were **removed** (22→20 plists, 21→19 loaded), node :8080 down. Site now served by **GitHub Pages** behind Cloudflare (`x-github-request-id`, last-modified 19:21:39 GMT): `/`, `/calendar.html`, `/schedule.html` all 200; static, no API calls (bookings → WhatsApp). Not my change — flagged to Mr D (assume intended; no restore done).
- **Tunnel:** 0 errish today (7 procs); last real line = riverwhisperer 20:58:23Z (the shutdown).
- **Watchdog ok** 00:57:51 — balance 200, cny −0.37, **best_cny_equiv 63.19**, inference 200, gateway 200. Site monitor OK 00:50.
- **Spend:** 63.33 (21:47) → 63.26 (22:37) → 63.19 (23:37), flat after → −0.14/3h10m ≈ 0.044/h ≈ **1.06 CNY/day → ~60 days runway**.
- **Enrol** ok 00:59 — 106 cols / 2 subs / 0 pending / dryRun=false.
- **Traffic:** 0 site_hits today; last hit Dec 11 (outage Dec 11–14).
- **Host:** uptime 3d 13:13; load 2.56/2.23/2.06; disk 40% (24Gi free); AC; GW RSS 421MB; 0 failed jobs; FileVault On. Backup latest `2026-12-14_21-01`; **02:00 run pending → verify next heartbeat**.
- **🔴 Auto-update armed:** install=1, download=1; queue now **macOS Tahoe 26.7.4 (3.1GB, restart) + Safari 27.2**. LaunchDaemons migration (sudo) still open.
- **Next (02:5x):** confirm `2026-12-15_02-00` backup, spend rate, tunnel clean.

### 22:57 SAST (Dec 14) — heartbeat: 2h post-recovery, stable
- Ports 8/8 200; hosts 9/9 200; tunnel 0 errish today (last real errish 2026-12-10T22:09:06Z).
- Watchdog ok 22:57:34 — balance 200, cny −0.37, **best_cny_equiv 63.26**, inference 200, gateway 200. Site monitor OK 22:50.
- **Spend:** 64.11 (21:00) → 63.33 (21:47) → 63.26 (22:37) — −0.78 startup catch-up burst, then −0.07/50min (~2.0 CNY/day → ~31 days runway). No runaway job.
- Enrol ok — 106 cols / 2 subs / 0 pending.
- Host: uptime 3d 11:12, load 2.65/2.21/2.03 (settled), disk 39% (24Gi free), AC, 21/22 plists loaded, 0 launchd failures, FileVault On.
- **Open for Mr D:** LaunchDaemons migration (sudo), auto-update still armed (Safari 27.2), Ethernet en0.

## Previous entries (newest first)

### 20:57 SAST (Dec 14) — 🔴 HEARTBEAT AFTER 81h11m TOTAL OUTAGE — Mac rebooted to FileVault login screen, nobody logged in
- **What happened:** Mac **rebooted Fri Dec 11 11:46 SAST** (clean restart — no panic/reset diag; last heartbeat 10:48, last watchdog 11:43:37). It sat at the **login screen until Mon Dec 14 20:57** (= 81h11m). All 8 tunnels, dashboard-api, enrol, website, gateway are **user LaunchAgents → they only start at GUI login** → every service down the entire weekend.
- **Recovery:** automatic at **20:57:34** on login (21 plists back; gateway 20:57:34 → this heartbeat fired 20:57:57).
- **Now:** 8/8 ports 200; 9/9 hosts 200; tunnel 0 errish today (last real error still Dec 10 22:09Z); enrol ok 106 cols / 2 subs / 0 pending; site monitor OK 21:00; watchdog OK (manually run 21:00 — launchd runs=0 in boot storm) — balance 200, **best_cny_equiv 64.11**, inference 200, gateway 200.
- **Spend:** 64.18 (Dec 11 11:43) → 64.11 (Dec 14 21:00) = **−0.07 CNY over 81h down** ⇒ burn is almost entirely scheduled LLM work (heartbeats), not idle hosting.
- **Traffic:** 0 hits Dec 12–14 (site down); Dec 11 = 1 (own probe).
- **Host:** disk 36% (29Gi free); AC; en1 active 192.168.31.193, **en0 still inactive**; load 176→47→settling; GW RSS ~408MB (boot reading); 22 plists / 21 loaded (storefront not loaded, as before); **backups missed Dec 12–14** (last 2026-12-11_02-00; next 02:00 tonight).
- **OS:** still macOS 26.6.2; queued macOS 27.2.1 + Tahoe 26.7.3 **gone** after reboot — only **Safari 27.2** left. Auto-update still armed (install=1, download=1). FileVault **On** → auto-login impossible.
- **🔧 THE FIX (needs Mr D OK, sudo):** move critical services (8× cloudflared, dashboard-api, enrol, website/site-server, gateway) from user LaunchAgents to **system LaunchDaemons** → start at boot with no login. Then verify 8 ports + 9 hosts.

### 10:48 SAST (Dec 11) — heartbeat: green ops, spend rate confirmed elevated (runway corrected), traffic silence confirmed real
- **Tunnel: 10h39m clean.** `heartbeat-tunnels.sh` → **today total errish 0** in all 8 logs. Last real errish anywhere: riverwhisperer **2026-12-10T22:09:06Z** (=00:09 SAST) context-canceled single request; tracking/ngkerk 22:03:08Z self-restart. **Named log FRESH:** `cloudflared-named.log` mtime **Dec 11 09:33**, 579377 bytes (was 579278 @08:00) ⇒ writing normally, no stale-inode repeat.
- **Service:** 8/8 ports 200 (3000/3001/3015/8080/8091/8092/8099/18789); **9/9 public hosts 200**.
- **Watchdog `ok`** 10:43:26 — balance 200, best_cny_equiv **64.33**, inference 200, gateway 200, `alerted_at 0`, updated 10:43 SAST.
- **🔴 SPEND RATE CONFIRMED — runway corrected to ~26–34 days (was quoted 48):** best_cny_equiv 65.11 (00:41) → 64.75 (06:42) → 64.54 (08:43) → **64.33 (10:43)**. Overnight 0.06/h; **two consecutive 2h windows at 0.105/h** (08:43→10:43 = −0.21 again, the threshold I set at 08:48). ⇒ 10h average **1.87 CNY/day → ~34 days**; sustained morning rate **2.52 CNY/day → ~26 days**. Workload unchanged, so this is heartbeat token volume + model pricing, not a runaway job. **I am no longer quoting 48 days.** Options: "trim" = drop heartbeat cadence 2h→3h (−33% burn, +~10 days runway) — one word and I do it; or leave as-is and re-measure at 12:48.
- **⚠️ Traffic:** **Dec 11 has exactly 1 hit and it is our own site monitor** (`/healthcheck-probe`, UA `curl/8.7.1`, 08:30:31) ⇒ **real pageviews = 0 on Dec 10 AND Dec 11** (Dec 9 = 7, Dec 8 = 15). Site itself healthy (monitor OK 10:40:08, bundle `index-sEmt_7y6.js`, render clean) ⇒ this is genuine visitor silence, not an outage. Probing internal `is_event`/`internal` flags next to rule out a tracker filter change.
- **Enrol** `/api/enrol/health` ok 10:48:12 — 106 cols / 2 subs / 0 pending / `dryRun=false`, sheet `1-RYoHZ_LOxT…`.
- **Host:** TM local snapshots current (newest `2026-12-11-100532`), daily backup log `2026-12-11` ✅ (skip-exists); disk **44% (20Gi free)**; load **1.61/1.54/1.61**; uptime **25d 07:39** (~2.7 days from 28d); Gateway RSS **728MB** (PID 18574, 725 @08:48 — flat sawtooth, threshold >2GB unchanged); **22** autoeffortless plists (21 loaded); **AC power**; **no `/macOS Install Data`** ⇒ nothing mid-install.
- **Network:** en0 still **inactive** (Ethernet unplugged — the open root cause of every QUIC flap).
- **🔴 macOS auto-update still armed + AC (24th ask):** `AutomaticallyInstallMacOSUpdates=1`, `AutomaticDownload=1`, `CriticalUpdateInstall=1`. Queued: **macOS 27.2.1 (11.2GB, restart) + macOS Tahoe 26.7.3 (3.1GB, restart) + Safari 27.2 (250MB)**. Untouched. **Ask (one word):** "off" = disable auto-install + auto-download now; or name a window and I supervise + verify 9 tunnels / 21 agents / 9 hosts after.
- **Next (12:48 heartbeat):** third spend window (does 0.105/h hold?), real-traffic filter check on site_hits, tunnel clean 12h+.

### 08:48 SAST (Dec 11) — heartbeat: all green, 10h39m clean, spend-rate + traffic flags, 23rd auto-update ask
- Tunnel clean (0 errish today, last real riverwhisperer 22:09:06Z); 8/8 ports, 9/9 hosts 200; named-log inode verified same-file (quiet, not stale); watchdog ok 08:43 best_cny_equiv 64.54; enrol ok 106 cols/2 subs; backup ✅; disk 44%; load 2.41; uptime 25d 05:39; RSS 725MB; AC; traffic 0 for Dec 10+11; auto-update armed (23rd ask).

### 08:00 SAST (Dec 11) — heartbeat: all green, 8h clean, named-log inode VERIFIED (not stale), 22nd auto-update ask
- Tunnel clean since 00:03; 0 errish today; 8/8 ports, 9/9 hosts 200; watchdog ok 07:52 (best_cny_equiv 64.75); enrol ok (106 cols/2 subs); backup ✅; disk 44%; uptime 25d 04:51; RSS 709MB; AC; 0 traffic Dec 10+11; auto-update armed (22nd ask).

### 06:48 SAST (Dec 11) — heartbeat: all green, 6h45m clean, 21st auto-update ask, morning summary
- **Tunnel: clean since 00:03.** Last failure line per log: tracking **22:03:08Z** (=00:03 SAST self-restart), enrol/files/fred/main **19:40:28Z** network-change burst. ⇒ **6h45m with zero new failure lines**. 10 cloudflared procs alive. No restart needed.
- **Service:** 8/8 ports 200 (3000/3001/3015/8080/8091/8092/8099/18789); **9/9 public hosts 200** (autoeffortless.com, app., enrol., fred., files., ngkerk., whatsapp., tingalingschools.com, theriverwhisperer.co.za).
- **Watchdog `ok`** 06:42 — balance 200 available, cny **−0.37**, best_cny_equiv **64.75**, inference 200, gateway 200, `alerted_at 0`. Balance flat 00:48→06:48 ⇒ spend ~nil overnight ⇒ **~48 days runway** holding.
- **Site monitor OK** 06:40:08 — bundle `index-sEmt_7y6.js`, render clean.
- **Enrol** `/api/enrol/health` ok 06:48:10 — 106 cols / 2 subs / 0 pending / `dryRun=false`, sheet configured (`1-RYoHZ_LOxT…`).
- **Host:** backup snapshot **2026-12-11** ✅ ("already exists — skipping"); disk **44% (20Gi free)**; load **2.49/2.02/1.88**; uptime **25d 03:38** (no reboot, ~2.5 days from 28d); Gateway RSS **719MB** (718 @04:48 — flat/sawtooth, threshold >2GB unchanged); **22** autoeffortless plists (21 loaded); **AC power**; **no `/macOS Install Data`** ⇒ nothing mid-install.
- **Traffic:** 0 site_hits so far today (early morning; Dec 9 closed 7, Dec 8 15).
- **Network:** en1 **active** 192.168.31.193 (5GHz, post-21:40 network change); en0 **inactive** (Ethernet still unplugged).
- **🔴 macOS auto-update still armed + AC (21st ask):** `AutomaticallyInstallMacOSUpdates=1`, `AutomaticDownload=1`, `CriticalUpdateInstall=1`; `softwareupdate -l` still lists **macOS 27.2.1 (11.2GB, restart) + macOS Tahoe 26.7.3 (3.1GB, restart) + Safari 27.2**. No setting touched. **Ask (one word):** "off" = disable auto-install + auto-download now; or name a window and I supervise + verify 9 tunnels / 21 agents / 9 hosts after.
- **Morning summary surfaced to Mr D** at 06:48 (first reasonable hour since the ask began).
- **Next (08:48 heartbeat):** 08:00 daily traffic report cron fires; confirm tunnel still quiet + balance delta for 8h runway math.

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

### 21:01 SAST (Dec 14) — heartbeat: post-outage stability confirmed, all green
- 8/8 ports 200, 9/9 hosts 200, tunnel 0 errish today, watchdog ok (cny −0.37, equiv 64.11), site monitor ok, enrol ok (106 cols/2 subs), disk 38% (26Gi free), AC, load settling (14.37 from 176 login storm), uptime 3d 9:15, 21/22 plists, backup last Dec 11 (next 02:00).
- **Open for Mr D:** LaunchDaemon migration (reboot = 81h outage risk), auto-update still armed (Safari 27.2 queued), Ethernet en0.
