# Current Task — updated 2026-12-16 00:58 SAST

## Status: 🟢 GREEN — ports 7/7 · hosts 10/10 · watchdog ok · backup ✅ · 0 errish today; only a single DNS-resolver timeout line on tracking (23:03, no conn drop) · 🔴 LaunchDaemon fix + auto-update still awaiting Mr D

### 00:58 SAST (Dec 16) — heartbeat: all green; new day, tunnel clean; one DNS resolver timeout on tracking at 23:03 (no reconnect); spend 1.79 CNY/day (~34 days runway)
- **Ports 7/7 → 200** (3000/3001/3015/8091/8092/8099/18789); **hosts 10/10 → 200** (0.10–0.22s).
- **Tunnel:** scanner shows **today 0 errish**, and yesterday closed with **0 further errish after 21:03:07Z** (3h54m quiet). One new line at **23:03 SAST** on **tracking** only: `ERR Failed to refresh DNS local resolver lookup region1.v2.argotunnel.com: i/o timeout` — **no** `Connection terminated`, no re-registration, tracking still serving (port 8099 & all hosts 200) → harmless resolver refresh hiccup. Earlier events stand: 19:07 tingaling (1s), 19:29 files/fred/enrol/tracking edge resets (1–15s), 22:02 DHCP lease renewal **clean**.
- **Log liveness:** tracking 23:03, enrol/files/fred 21:30, named 21:07, main/ngkerk 20:57 → all fresh enough (log only writes on events). 7 cloudflared procs.
- **Watchdog ok** 00:51 — balance 200, cny −0.37, **best_cny_equiv 61.41**, inference 200, gateway 200, alerted_at 0. Site monitor OK 00:50 (index-sEmt_7y6.js); 0 failed LaunchAgents (20 plists / 19 loaded).
- **Spend:** 61.49 (22:51) → **61.41 (00:51)** = −0.08/2h ⇒ 0.96 CNY/day window; day blended 63.19 (Dec 15 00:57) → 61.41 (Dec 16 00:51) = −1.78/23h54m ⇒ 0.074/h ≈ **1.79 CNY/day → ~34 days runway**.
- **Enrol** ok 00:58 — 106 cols / 2 subs / 0 pending / dryRun=false.
- **Backup** `2026-12-15_02-00` latest (next run 02:00 today). **Traffic:** 0 site_hits today (last Dec 11).
- **Host:** uptime 4d 13:12; load 2.59/2.34/2.25; disk 31% (35Gi free); AC; FileVault On.
- **🔴 Still open for Mr D:** LaunchDaemons migration (sudo) — the 81h-outage fix; auto-update armed (install=1, download=1), queue macOS 27.3 (11.5GB, restart) + Tahoe 26.7.4 (3.1GB, restart) + Safari 27.3. No restart yet (uptime 4d13h). Cloudflared 2026.5.2 vs latest 2026.12.0 (maintenance task).
- **Next (01:58):** ports/hosts, confirm 0 errish, spend trend, watchdog; check 02:00 backup ran.

## Status: 🟢 GREEN — ports 7/7 · hosts 10/10 · watchdog ok · backup ✅ · ✅ 22:02 DHCP renewal passed clean (0 errish 3h28m) · 2 small self-healed edge resets (19:07 tingaling, 19:29 files/fred/enrol/tracking) · 🔴 LaunchDaemon fix + auto-update still awaiting Mr D

### 22:58 SAST (Dec 15) — heartbeat: all green; DHCP lease renewal passed with NO blip; tunnel quiet 3h28m; spend 1.86 CNY/day (~33 days runway)
- **Ports 7/7 → 200**; **hosts 10/10 → 200** (0.11–0.38s).
- **Tunnel:** 572 errish today (was 549) = +23. **(a) 19:07:18Z (21:07 SAST)** — tingaling connIndex=0 only, `timeout: no recent network activity`, re-registered in **1s**. **(b) 19:29:57–19:29:59Z (21:29–21:30 SAST)** — single conn each on files(c3)/fred(c1)/enrol(c0)/tracking(c2), `Application error 0x0 (remote)` = edge-side reset; re-registered **3s (enrol) / 1s (tracking) / 9s (fred) / 15s (files)**; main/tingaling/ngkerk untouched; other conns stayed up → no visible outage. **0 errish since 19:29:59Z (3h28m).**
- **✅ 22:02 DHCP lease renewal:** passed with **no errish / no blip** (lease_time 43200, yiaddr 192.168.31.193, server .1; lease renewed silently this time). Log mtimes 22:5x → live.
- **Watchdog ok** 22:51 — balance 200, cny −0.37, **best_cny_equiv 61.49**, inference 200, gateway 200, alerted_at 0. Site monitor OK 22:50. 19 autoeffortless LaunchAgents loaded.
- **Spend:** 61.56 (20:51) → **61.49 (22:51)** = −0.07/2h ⇒ 0.84 CNY/day window; day blended 63.19 (00:57) → 61.49 (22:51) = −1.70/21h54m ⇒ 0.078/h ≈ **1.86 CNY/day → ~33 days runway**.
- **Enrol** ok 22:58 — 106 cols / 2 subs / 0 pending / dryRun=false.
- **Backup** `2026-12-15_02-00` latest. **Traffic:** 0 site_hits today (last Dec 11).
- **Host:** uptime 4d 11:12; load 2.12/1.83/1.80; disk 31% (35Gi free); AC; FileVault On.
- **Note:** cloudflared **2026.5.2** vs latest **2026.12.0** (outdated warning in all 7 logs since 18:57Z) — maintenance task, not urgent.
- **🔴 Still open for Mr D:** LaunchDaemons migration (sudo) — the 81h-outage fix; auto-update armed (install=1, download=1), queue macOS 27.3 (11.5GB, restart) + Tahoe 26.7.4 (3.1GB, restart) + Safari 27.3. No restart yet (uptime 4d11h).
- **Next (23:58):** ports/hosts, confirm 0 errish since 19:29:59Z, spend trend, watchdog.

## Status: 🟢 GREEN — ports 7/7 · hosts 10/10 · watchdog ok · backup ✅ · ⚠️ busier tunnel night: 13s stall 19:47 + edge resets 20:33–20:42, all self-healed · 🔴 LaunchDaemon fix + auto-update still awaiting Mr D

### 20:58 SAST (Dec 15) — heartbeat: all green; tunnel event at 19:47 (13s, all conns) + edge resets to 20:42; spend ~1.97 CNY/day (~31 days runway)
- **Ports 7/7 → 200**; **hosts 10/10 → 200** (0.07–0.22s).
- **Tunnel:** 549 errish today (was 376) = 173 new. Three clusters: **(a) 17:47:10–17:47:43Z (19:47 SAST)** — all 4 conns × all 7 tunnels dropped with `timeout: no recent network activity` → 13–20s stall, re-registered by 17:47:43Z (local-side stall, not edge; not DHCP — lease renewed 10:02, next ~22:02). **(b) 17:57:45Z** main connIndex=0 single reset, re-registered immediately. **(c) 18:33–18:42Z (20:33–20:42 SAST)** staggered single-conn `0x0 (remote)` edge resets (fred 18:33→18:33:56, 18:35→18:35:03; enrol/named/ngkerk 18:33→18:33:48–34:01; files 18:42→18:42:34), all other conns up. **0 errish since 18:42:29Z** (~26 min). Log mtimes 20:57 → live.
- **🆕 cloudflared outdated warning at 18:57:50Z in all 7 logs:** running **2026.5.2**, latest **2026.12.0**. Not breaking anything; upgrade (brew) is a separate maintenance task — not done tonight.
- **Watchdog ok** 20:51 — balance 200, cny −0.37, **best_cny_equiv 61.56**, gateway 200, alerted_at 0. Site monitor OK 20:50 (index-sEmt_7y6.js); healthcheck OK 20:44.
- **Spend:** 61.63 (18:50 → flat to 20:00) → **61.56 (20:10 → flat to 20:51)** = −0.07/2h01m ⇒ 0.84 CNY/day window; day blended 63.19 (00:57) → 61.56 = −1.63/19h54m ⇒ 0.082/h ≈ **1.97 CNY/day → ~31 days runway**.
- **Enrol** ok 20:58 — 106 cols / 2 subs / 0 pending / dryRun=false.
- **Backup** `2026-12-15_02-00` latest. **Traffic:** 0 site_hits today (last Dec 11).
- **Host:** uptime 4d 09:12; load 1.72/1.86/1.89; disk 31% (36Gi free); AC; en1 192.168.31.193 active; 20 plists (19 loaded; storefront superseded by website on :8092, PID 6247); FileVault On.
- **Watch tonight:** ~22:02 DHCP lease renewal (lease 12h from 10:02:58) — may repeat the ~90s blip; self-healed each time so far.
- **🔴 Still open for Mr D:** LaunchDaemons migration (sudo) — the 81h-outage fix; auto-update armed (install=1, download=1), queue macOS 27.3 (11.5GB, restart) + Tahoe 26.7.4 (3.1GB, restart) + Safari 27.3. No restart yet (uptime 4d9h).
- **Next (21:58 + post-22:02 check):** ports/hosts, confirm 0 errish since 18:42, spend trend, watchdog, verify 22:02 lease + tunnel recovery.

## Status: 🟢 GREEN — ports 7/7 · hosts 10/10 · watchdog ok · backup ✅ · ⚠️ 2 edge QUIC reset bursts (17:35, 17:41) self-healed · 🔴 LaunchDaemon fix + auto-update still awaiting Mr D

### 18:58 SAST (Dec 15) — heartbeat: all green; edge QUIC resets at 17:35/17:41 self-healed in seconds; spend 2.09 CNY/day (~29 days runway)
- **Ports 7/7 → 200**; **hosts 10/10 → 200** (0.12–0.47s).
- **Tunnel:** 376 errish today (up from 316) = 60 new across all 7 tunnels. Two bursts of `failed to accept QUIC stream: Application error 0x0 (remote)` (edge-side, 1 conn per tunnel each): **15:35:46Z** and **15:40:56–15:41:33Z**. Re-registered in 2–25s (e.g. fred 17s, files 5s, enrol 2s, tracking 2s, main 9s+18s, named 1–12s). Other conns stayed up → no visible outage. 0 errish since 15:41:33Z (3h16m). No local network error this time (unlike the 10:02 DHCP blip) → Cloudflare edge resets, not ours.
- **Watchdog ok** 18:50 — balance 200, cny −0.37, **best_cny_equiv 61.63**, gateway 200, alerted_at 0. Site monitor OK 18:50; healthcheck OK 18:44; 0 failed LaunchAgents.
- **Spend:** 61.70 (16:50) → **61.63 (18:50)** = −0.07/2h ⇒ 0.84 CNY/day window; day blended 63.19 (00:57) → 61.63 = −1.56/17h53m ⇒ 0.087/h ≈ **2.09 CNY/day → ~29 days runway**.
- **Enrol** ok 18:58 — 106 cols / 2 subs / 0 pending / dryRun=false.
- **Backup** `2026-12-15_02-00` latest. **Traffic:** 0 site_hits today (last Dec 11).
- **Host:** uptime 4d 07:12; load 1.90/1.91/1.97; disk 30% (37Gi free); AC; 20 plists / 19 loaded; FileVault On.
- **Watch tonight:** ~22:02 DHCP lease renewal (LeaseStart 10:02:58) — may repeat the ~90s tunnel blip; self-healed twice so far.
- **🔴 Still open for Mr D:** LaunchDaemons migration (sudo) — the 81h-outage fix; auto-update armed (install=1, download=1), queue macOS 27.3 (11.5GB, restart) + Tahoe 26.7.4 (3.1GB, restart) + Safari 27.3. No restart yet (uptime 4d).
- **Next (20:58):** ports/hosts, confirm 0 errish since 15:41, spend trend, watchdog, watch 22:02 lease.

## Status: 🟢 GREEN — ports 7/7 · hosts 10/10 · 0 errish since 12:33Z (2h24m) · watchdog ok · backup ✅ · 🔴 LaunchDaemon fix + auto-update still awaiting Mr D

### 16:58 SAST (Dec 15) — heartbeat: all green; tunnels quiet 2h24m; balance flat since 16:00; spend ~2.3 CNY/day (~27 days runway)
- **Ports 7/7 → 200** (3000/3001/3015/8091/8092/8099/18789); **hosts 10/10 → 200** (autoeffortless 0.19s · app 0.17s · enrol 0.10s · fred 0.18s · files 0.18s · ngkerk 0.12s · whatsapp 0.17s · store 0.17s · snowman 0.18s · tingalingschools 0.15s).
- **Tunnel:** 316 errish today, unchanged since **12:33:39Z** (14:33 SAST edge QUIC reset) → **0 errish for 2h24m**. Log mtimes: 5× main-side 10:03, named+ngkerk 14:33 → all live (not stale).
- **Watchdog ok** 16:50 — balance 200, cny −0.37, **best_cny_equiv 61.70**, inference 200, gateway 200, alerted_at 0. Site monitor OK 16:50 (index-sEmt_7y6.js). Healthcheck ok 16:58. 0 failed LaunchAgents.
- **Spend:** 61.91 (14:50) → **61.70 (16:00)** then **flat 16:00–16:50** (5 checks) ⇒ −0.21/2h10m ⇒ 0.097/h ≈ **2.3 CNY/day**; day blended 63.19 (00:57) → 61.70 (16:50) = −1.49/15h53m ⇒ 0.094/h ≈ **2.25 CNY/day → ~27 days runway**. Note: balance appears to settle in steps, so single 1h flats are normal.
- **Enrol** ok 16:58 — 106 cols / 2 subs / 0 pending / dryRun=false.
- **Backup** `2026-12-15_02-00` latest. **Traffic:** 0 site_hits today (last Dec 11).
- **Host:** uptime 4d 05:12; load 2.42/2.07/1.96; disk 37Gi free (30% on /); AC; 20 plists / 19 loaded; FileVault On.
- **Watch tonight:** ~22:02 DHCP lease renewal (LeaseStart 10:02:58) — may repeat the ~90s tunnel blip; self-healed both times so far.
- **🔴 Still open for Mr D:** LaunchDaemons migration (sudo) — the 81h-outage fix; auto-update armed (install=1, download=1), queue macOS 27.3 (11.5GB, restart) + Tahoe 26.7.4 (3.1GB, restart) + Safari 27.3. No restart yet (uptime 4d).
- **Next (17:58):** ports/hosts, confirm 0 errish since 12:33, spend trend, watchdog, watch 22:02 lease.

### 14:58 SAST (Dec 15) — heartbeat: all green; brief edge QUIC reset 14:33 self-healed; spend 2.2 CNY/day (~28 days runway)
- **Ports 7/7 → 200**; **hosts 10/10 → 200** (autoeffortless, app, enrol, fred, files, ngkerk, whatsapp, store, snowman, tingalingschools; theriverwhisperer 000 = decommissioned).
- **Tunnel:** 316 errish today = 307 (10:02 DHCP blip) + **9 new at 12:33:37Z on `tingaling` + `ngkerk` only** — `failed to accept QUIC stream: Application error 0x0 (remote)` (edge-side reset, one conn each). Re-registered **1s (ngkerk) / 16s (tingaling)**; other conns stayed up → no visible outage. **0 errish since 12:33:39Z.** Log mtimes 14:33 → live.
- **Watchdog ok** 14:50 — balance 200, cny −0.37, **best_cny_equiv 61.91**, inference 200, gateway 200, alerted_at 0. Site monitor OK 14:50 (index-sEmt_7y6.js). 0 failed LaunchAgents.
- **Spend:** 62.05 (12:49) → **61.91 (14:50)** = −0.14/2h01m ⇒ 1.66 CNY/day; day blended 63.19 (00:57) → 61.91 = −1.28/13h53m ⇒ 0.092/h ≈ **2.21 CNY/day → ~28 days runway**.
- **Enrol** ok 14:58 — 106 cols / 2 subs / 0 pending / dryRun=false.
- **Backup** `2026-12-15_02-00` latest. Traffic: 0 site_hits today (last hit Dec 11).
- **Host:** uptime 4d 03:12; load 1.99/1.92/1.89; disk 49% (16Gi free); AC; 20 plists / 19 loaded; FileVault On.
- **Watch tonight:** ~22:02 DHCP lease renewal (LeaseStart 10:02:58) — may repeat the ~90s tunnel blip; self-healed last time.
- **🔴 Still open for Mr D:** LaunchDaemons migration (sudo) — the 81h-outage fix; auto-update armed (install=1, download=1), queue macOS 27.3 (11.5GB, restart) + Tahoe 26.7.4 (3.1GB, restart) + Safari 27.3.
- **Next (15:58):** ports/hosts, confirm 0 errish, spend trend, watchdog, watch 22:02 lease.

### 12:58 SAST (Dec 15) — heartbeat: all green; tunnels quiet since 10:03; spend 2.3 CNY/day (~27 days runway)
- **Ports 7/7 → 200**; **hosts 9/9 → 200** (autoeffortless 0.22s · app 0.11s · enrol 0.13s · fred 0.10s · files 0.11s · ngkerk 0.19s · whatsapp 0.09s · store 0.10s · snowman 0.18s · tingalingschools 0.07s · theriverwhisperer 0.46s). Note: `ngkerk.org` is NOT ours (parked, cert mismatch) — our host is `ngkerk.autoeffortless.com`.
- **Tunnel clean:** 307 errish today are ALL from the 10:02–10:03:33 DHCP blip; **0 errish after 08:03:33Z** in all 7 logs. Last real errish = `2026-12-15T08:03:02Z` (fred). 7 cloudflared procs (riverwhisperer decommissioned).
- **Watchdog ok** 12:49 — balance 200, cny −0.37, **best_cny_equiv 62.05**, inference 200, gateway 200, alerted_at 0. Site monitor OK 12:50 (index-sEmt_7y6.js). Healthcheck OK 12:43.
- **Spend:** 62.20 (10:49) → **62.05 (12:49)** = −0.15/2h ⇒ 0.075/h ≈ **1.80 CNY/day**; day blended 63.19 (00:57) → 62.05 = −1.14/11h52m ⇒ 0.096/h ≈ **2.31 CNY/day → ~27 days runway**.
- **Enrol** ok 12:58 — 106 cols / 2 subs / 0 pending / dryRun=false.
- **Backup** `2026-12-15_02-00` latest; skip-exists guard working.
- **Host:** uptime 4d 01:12; load 1.81/1.86/1.97; disk 47% (18Gi free); AC; 20 plists / 19 loaded; FileVault On.
- **🔴 Still open for Mr D:** LaunchDaemons migration (sudo) — the 81h-outage fix; **auto-update armed** (install=1, download=1), queue macOS 27.3 (11.5GB, restart) + Tahoe 26.7.4 (3.1GB, restart) + Safari 27.3.
- **Watch tonight:** ~22:02 DHCP lease renewal — may repeat the ~90s tunnel blip (self-healing last time).
- **Next (13:5x):** ports/hosts, confirm 0 errish, spend trend, watchdog, watch 22:02 lease.

### 10:58 SAST (Dec 15) — heartbeat: green; 90s network blip at 10:02 self-healed (DHCP lease renewal); spend ~2.4 CNY/day
- **Ports 7/7 → 200**; **hosts 9/9 → 200** (all re-checked after the blip).
- **⚠️ Tunnel blip 10:02:00–10:03:31 SAST** (08:02–08:03:31Z): all 7 tunnels dropped QUIC (`sendmsg: network is unreachable` + local DNS `[::1]:53` refused) → 307 errish lines today across the 7 logs, then **all re-registered by 10:03:31**. **Cause: en1 DHCP lease renewed 10:02:58** (`LeaseStartTime 12/15 10:02:58`, same IP 192.168.31.193, lease 12h). Self-healed, no restart needed; 0 errish since. **Watch ~22:02 for a repeat.** riverwhisperer still 0.
- **Watchdog ok** 10:49 — balance 200, cny −0.37, **best_cny_equiv 62.20**, inference 200, gateway 200, alerted_at 0. Site monitor OK 10:50 (index-sEmt_7y6.js).
- **Spend:** 62.41 (08:49) → **62.20 (10:49)** = −0.21/2h ⇒ 0.105/h ≈ **2.52 CNY/day**. Day blended 63.19 (00:57) → 62.20 = −0.99/9h52m ⇒ 0.100/h ≈ **2.41 CNY/day → ~25.8 days runway**.
- **Enrol** ok 10:58 — 106 cols / 2 subs / 0 pending / dryRun=false.
- **Backup** `2026-12-15_02-00` latest.
- **Host:** uptime 3d 23:12; load 2.25/2.10/2.09; disk 46% (18Gi free); AC; 20 plists / 19 loaded; 7 cloudflared procs; FileVault On.
- **🔴 Auto-update still armed** — `AutomaticallyInstallMacOSUpdates=1`, `AutomaticDownload=1`; queue unchanged: macOS 27.3 (11.5GB, restart) + Tahoe 26.7.4 (3.1GB, restart) + Safari 27.3. **LaunchDaemons migration (sudo) still open — the 81h-outage fix.**
- **Next (11:5x):** ports/hosts, confirm 0 errish since 10:03, spend trend, watchdog.

### 08:58 SAST (Dec 15) — heartbeat: all green; blended spend 2.4 CNY/day (~26 days runway)
- **Ports 7/7 → 200**; **hosts 9/9 → 200**.
- **Tunnel:** 0 errish today (8 logs); last real errish remains riverwhisperer 2026-12-14T20:58:23Z (decommission).
- **Watchdog ok** 08:49 — balance 200, cny −0.37, **best_cny_equiv 62.41**, gateway 200, alerted_at 0. Site monitor OK 08:50; healthcheck OK 08:43.
- **Spend:** 63.19 (00:57) → 62.55 (07:58) → **62.41 (08:49)** = −0.78 / 7h52m ⇒ 0.099/h ≈ **2.38 CNY/day → ~26 days runway**. Overnight window was ~1.4/day; variance is heartbeat/inference count per hour. Watch the daily average, not single windows.
- **Enrol** ok 08:58 — 106 cols / 2 subs / 0 pending / dryRun=false.
- **Backup** `2026-12-15_02-00` latest (skip-exists guard working).
- **Host:** uptime 3d 21:12; load 1.90/1.89/1.86; disk 45% (20Gi free); AC; 20 plists / 19 loaded; FileVault On.
- **🔴 Auto-update still armed** — queue: macOS 27.3 (11.5GB, restart) + Tahoe 26.7.4 (3.1GB, restart) + Safari 27.3. **LaunchDaemons migration (sudo) still open — the 81h-outage fix.**
- **Next (09:5x):** ports/hosts, tunnel clean, spend trend vs 2.4/day, watchdog.



## Status: 🟢 GREEN — ports 7/7 · hosts 9/9 · tunnel 0 errish · watchdog ok · backup ✅ · 🔴 LaunchDaemon fix + auto-update still awaiting Mr D

### 08:00 SAST (Dec 15) — heartbeat: all green; spend ~1.4 CNY/day; updates unchanged
- **Ports 7/7 → 200** (3000/3001/3015/8091/8092/8099/18789); **hosts 9/9 → 200** (0.10–0.38s).
- **Tunnel:** 0 errish today across all 8 logs; last real errish riverwhisperer 2026-12-14T20:58:23Z.
- **Watchdog ok** 07:58:57 — balance 200, cny −0.37, **best_cny_equiv 62.55**, inference 200, gateway 200, alerted_at 0. Site monitor OK 08:00:09 (bundle index-sEmt_7y6.js).
- **Spend:** 62.62 (06:48) → **62.55 (07:58)** = −0.07/1h10m ⇒ ⌀0.06/h ≈ **1.44 CNY/day → ~43 days runway** (4h window earlier 2.16/day; blended ≈1.8/day → ~35 days).
- **Enrol** ok 08:00 — 106 cols / 2 subs / 0 pending / dryRun=false.
- **Backup** `2026-12-15_02-00` latest.
- **Host:** uptime 3d 20:14; load 2.32/2.31/2.14; disk 44% (20Gi free); AC; 20 plists / 19 loaded; 0 failed jobs; FileVault On.
- **Traffic:** 0 site_hits today (last hit Dec 11).
- **🔴 Auto-update still armed** — queue: macOS 27.3 (11.5GB, restart) + Tahoe 26.7.4 (3.1GB, restart) + Safari 27.3. **LaunchDaemons migration (sudo) still open — the 81h-outage fix.**
- **Next (09:5x):** ports/hosts, tunnel clean, spend trend, watchdog.

### 06:57 SAST (Dec 15) — heartbeat: all green; spend slightly up (~2.2 CNY/day, ~29 days runway); updates unchanged
- **Ports 7/7 → 200** (3000/3001/3015/8091/8092/8099/18789); **hosts 9/9 → 200** (ngkerk gave one transient 000, then 3/3 200 in 0.08–0.11s; files/tracking/app/store/snowman all 200).
- **Tunnel:** 0 errish today across cloudflared logs; 8 cloudflared procs.
- **Watchdog ok** 06:48:44 — balance 200, cny −0.37, **best_cny_equiv 62.62**, inference 200, gateway 200, alerted_at 0. Site monitor OK 06:50 (bundle index-sEmt_7y6.js).
- **Spend:** 62.98 (02:48) → 62.83 (04:48) → **62.62 (06:48)** = −0.36 / 4h ⇒ 0.09/h ≈ **2.16 CNY/day → ~29 days runway**. Up from 1.7 — extra heartbeat/probe runs; watch if it keeps climbing.
- **Enrol** ok 06:58 — 106 cols / 2 subs / 0 pending / dryRun=false.
- **Backup** `2026-12-15_02-00` present; later invocations correctly skipped.
- **Host:** uptime 3d 19:12; load 2.20/2.07/2.03; disk 44% (20Gi free); AC; FileVault On.
- **🔴 Auto-update still armed** — queue unchanged: macOS 27.3 (11.5GB, restart) + Tahoe 26.7.4 (3.1GB, restart) + Safari 27.3. LaunchDaemons migration (sudo) still open — the 81h-outage fix.
- **Next (07:5x):** ports/hosts, tunnel clean, spend rate trend, watchdog.

### 04:57 SAST (Dec 15) — heartbeat: all green, spend ~1.7 CNY/day, auto-update queue grew (macOS 27.3)
- **Ports 7/7 → 200**; **hosts 9/9 → 200** (enrol.autoeffortless.com gave two transient 000s on a burst, then 5/5 200 in 0.07–0.17s).
- **Tunnel:** 0 errish today across all 5 cloudflared logs; last real error still 2026-12-10. 7 procs.
- **Watchdog ok** 04:48:25 — balance 200, cny −0.37, **best_cny_equiv 62.83**, inference 200, gateway 200. Site monitor OK 04:50; healthcheck OK 04:43.
- **Spend:** 62.98 (02:48) → 62.83 (~03:00, heartbeat charge) → **flat to 04:48**. Overnight 63.26 (22:37) → 62.83 = −0.43 / 6h11m ⇒ 0.0695/h ≈ **1.7 CNY/day → ~37 days runway**.
- **Enrol** ok 04:57 — 106 cols / 2 subs / 0 pending / dryRun=false.
- **Backup** `2026-12-15_02-00` + git `f8c6ee5` confirmed; second run skipped (guard).
- **Host:** uptime 3d 17:12; load 2.39/2.15/2.05; disk 44% (20Gi free); AC; 20 plists / 19 loaded; FileVault On.
- **Traffic:** 0 site_hits today; last hit Dec 11 (1).
- **🔴 Auto-update still armed** — queue now **macOS 27.3 (11.5GB, restart) + Tahoe 26.7.4 (3.1GB, restart) + Safari 27.3**. LaunchDaemons migration (sudo) still open — the 81h-outage fix.
- **Next (06:5x):** ports/hosts, tunnel clean, spend, watchdog, auto-update.

### 02:57 SAST (Dec 15) — heartbeat: all green, 02:00 backup confirmed, spend steady ~1.6 CNY/day
- **Ports 7/7 → 200** (3000/3001/3015/8091/8092/8099/18789); **hosts 9/9 → 200**.
- **Tunnel:** 0 errish today (all logs); last real line still riverwhisperer 2026-12-14T20:58:23Z (the decommission). 7 cloudflared procs.
- **Watchdog ok** 02:48:07 — balance 200, cny −0.37, **best_cny_equiv 62.98**, inference 200, gateway 200, alerted_at 0. Site monitor OK 02:50 (bundle index-sEmt_7y6.js, render clean).
- **✅ Backup 02:00:** snapshot `backups/2026-12-15_02-00` created 02:00:01 (full copy) + git push commit `f8c6ee5` "Fred auto-backup 2026-12-15 02:00:00 SAST". Second invocation correctly skipped (idempotency guard).
- **Spend:** 63.19 (00:57) → 62.98 (01:07, one heartbeat charge) → **flat to 02:48**. Overnight 63.26 (22:37) → 62.98 (02:48) = −0.28 / 4h11m ≈ 0.067/h ≈ **1.6 CNY/day → ~39 days runway**.
- **Enrol** ok 02:58 — 106 cols / 2 subs / 0 pending / dryRun=false.
- **Host:** uptime 3d 15:12; load 1.98/2.05/2.04; disk 43% (21Gi free); AC; TM snapshots current (01:13, 02:13); 20 plists / 19 loaded; FileVault On.
- **Traffic:** 0 site_hits today (last hit Dec 11).
- **🔴 Still open for Mr D:** LaunchDaemons migration (sudo) — the fix for the 81h weekend outage; auto-update armed (macOS Tahoe 26.7.4 3.1GB restart + Safari 27.2). Unchanged.
- **Next (03:5x / 04:5x heartbeat):** ports/hosts, tunnel clean, spend rate, watchdog.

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
