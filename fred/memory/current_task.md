# Current Task — updated 2026-12-09 00:48 SAST

## Status: ✅ GREEN — new day clean (0 tunnel errors) · 10/10 hosts 200 · disk 39%/25Gi free after midnight logrotate · cloudflared still 2026.5.2 · Wi-Fi-only network unchanged

### 00:48 SAST (Dec 9) — heartbeat: all green, no action needed
- Watchdog `ok` (00:41): balance 200 available=true, **cny −0.37**, best_cny_equiv **68.23** (−0.07 since 22:48), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; **10/10 hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk) + whatsapp & dashboard **200**.
- Enrol health `ok` (00:48) via **enrol.autoeffortless.com/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false).
- **Tunnel: 0 errish lines on Dec 9** across all 8 logs. Last errors Dec 8 22:30Z (enrol/tracking DNS retries) + 22:00–22:43Z QUIC/datagram noise — zero serving impact. Log mtimes: enrol/tracking 00:30, files 00:00 (rotate), fred 23:35, main 22:42, named 22:37, river 22:43 = quiet-but-healthy, not stale.
- Traffic: **0 pageviews today** so far (expected at 00:48). Dec 8 = **15** (last 16:20 /refund-policy/), Dec 7 = 5, Dec 6 = 1; 0 events. Source: `dashboard-api/data/autoeffortless.db` → `site_hits`.
- Disk **39% (25Gi free)** — up from 18Gi at 22:48 (midnight log rotation; logs dir 22M/23 files). Load 1.91/1.72/1.74; up 22d 21:38; backup latest `2026-12-08_02-00` (today's 02:00 pending); healthcheck `ok`; site monitor `OK` (00:40, render passed); **21 com.autoeffortless LaunchAgents**; DNS resolving (region1.v2.argotunnel.com + apple.com OK).
- **Network still Wi-Fi: en1 192.168.3.54, gw 192.168.3.1 — en0 inactive, no Ethernet.**
- cloudflared still **2026.5.2** (recommended 2026.12.0).
- Runway ~68.2 CNY-equiv ⇒ **~2 days**; top-up still manual.
- **ESCALATE to Mr D (unchanged, #1 risk):** (1) **Ethernet into en0**, (2) 5 GHz SSID, (3) cloudflared **2026.5.2 → 2026.12.0**, (4) offer `--protocol http2` fallback.

### 22:48 SAST (Dec 8) — heartbeat: all green, no action needed
- Watchdog `ok` (22:41): balance 200 available=true, **cny −0.37**, best_cny_equiv **68.30** (−0.14 since 20:48), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared tunnels** (fred, enrol, tracking, files, ngkerk, main, tingaling, riverwhisperer); **8/8 public hosts 200** + whatsapp & dashboard **200** (10/10).
- Enrol health `ok` (22:48) via **enrol.autoeffortless.com/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false).
- Tunnel errish counts flat vs 20:48 (enrol 707, files 679, fred 633, main 705, tracking 693, ngkerk 689, river 707) — bulk still the 06:45→08:37 outage. Stray Wi-Fi DNS `i/o timeout` retries continued: last per log tracking 20:30Z, ngkerk 20:25Z, main/fred/river 20:42Z, files 20:47Z → **quiet ~2h, zero serving impact**.
- **Housekeeping:** killed a stray orphaned `find /Users/deonvandenberg -maxdepth 4 -name cloudflared*.log` (pid 60113, running 2h) — leftover from an earlier heartbeat's log discovery; was burning disk I/O.
- cloudflared still **2026.5.2** (recommended 2026.12.0).
- Traffic: **15 pageviews today** (unchanged since 16:20), **0 events**. Dec 7 = 5, Dec 6 = 1. Source confirmed: `dashboard-api/data/autoeffortless.db` → `site_hits`.
- Disk **47% (18Gi free)**; load 1.52/1.63/1.65; up 22d 19:38; backup `2026-12-08` snapshot ✅; healthcheck `ok` (22:44); site monitor `OK` (22:40, render check passed); **22 com.autoeffortless LaunchAgents**; DNS resolving (region1.v2.argotunnel.com + apple.com OK).
- **Network still Wi-Fi: en1 192.168.3.54, gw 192.168.3.1 — en0 inactive, no Ethernet.** All DNS retries are a Wi-Fi symptom.
- Runway ~68.3 CNY-equiv ⇒ **~2 days**; top-up still manual.
- **ESCALATE to Mr D (unchanged, #1 risk):** (1) **Ethernet into en0**, (2) 5 GHz SSID, (3) cloudflared **2026.5.2 → 2026.12.0**, (4) offer `--protocol http2` fallback.

### 20:48 SAST (Dec 8) — heartbeat: all green, no action needed
- Watchdog `ok` (20:40): balance 200 available=true, **cny −0.37**, best_cny_equiv **68.44** (−0.08 since 18:48), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; **8/8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk); whatsapp.autoeffortless.com also **200**.
- Enrol health `ok` (20:48) via **enrol.autoeffortless.com/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false).
- Tunnel: **~4,588 errish today**, bulk still the 06:45→08:37 outage. Stray `Failed to refresh DNS local resolver (i/o timeout)` continues: last per log enrol 18:09:38Z, tracking 18:09:30Z, river 18:13:10Z, main 18:15:12Z, ngkerk 18:16:22Z, fred 17:30:13Z, files 18:35:32Z, named **18:49:34Z (=20:49 SAST)** — **zero serving impact, 8/8 200 throughout**. Named log mtime 20:49 ✅.
- cloudflared still **2026.5.2** (recommended 2026.12.0).
- Traffic: **15 pageviews today** (unchanged since 16:48; latest /refund-policy/ 16:20), **0 events**. Dec 7 = 5, Dec 6 = 1, Dec 5 = 1.
- Disk **46% (18Gi free)** — down 2Gi since 18:48 (20Gi); load 2.04/1.87/1.85; up 22d 17:38; backup `2026-12-08_02-00` ✅; healthcheck `ok` (20:44); site monitor `OK` (20:40); 21 LaunchAgents; DNS resolving (region1.v2.argotunnel.com + apple.com OK).
- **Network still Wi-Fi: en1 192.168.3.54, gw 192.168.3.1 — en0 inactive, no Ethernet.** All DNS retries are a Wi-Fi symptom.
- Runway ~68.4 CNY-equiv ⇒ **~2 days**; top-up still manual.
- **ESCALATE to Mr D (unchanged, #1 risk):** (1) **Ethernet into en0**, (2) 5 GHz SSID, (3) cloudflared **2026.5.2 → 2026.12.0**, (4) offer `--protocol http2` fallback.

### 18:48 SAST (Dec 8) — heartbeat: all green, no action needed
- Watchdog `ok` (18:40): balance 200 available=true, **cny −0.37**, best_cny_equiv **68.52** (−0.07 since 16:48), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; **8/8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` via **enrol.autoeffortless.com/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false).
- Tunnel: 4,629 errish today; bulk still the 06:45→08:37 outage. Stray `Failed to refresh DNS local resolver (i/o timeout)` retries now slightly **more frequent**: enrol 16:05Z, tingaling 16:09Z, ngkerk 16:30Z, riverwhisperer **16:39Z (=18:39 SAST)**; **zero serving impact — 8/8 200 throughout**. Named log mtime 18:09 today ✅.
- cloudflared still **2026.5.2** (recommended 2026.12.0; self-warned 12:47:57Z).
- Traffic: **15 pageviews today** (unchanged since 16:48; latest /refund-policy/ 16:20); Dec 7 = 5, Dec 6 = 1.
- Disk **44% (20Gi free)**; load 2.09/1.84/1.82; up 22d 15:39; backup `2026-12-08_02-00` ✅; DNS resolving (region1.v2.argotunnel.com + apple.com OK).
- **Network still Wi-Fi: en1 192.168.3.54, gw 192.168.3.1 — en0 inactive, no Ethernet.** Afternoon DNS retries are a Wi-Fi symptom.
- Runway ~68.5 CNY-equiv ⇒ **~2 days**; top-up still manual.
- **ESCALATE to Mr D (unchanged, #1 risk):** (1) **Ethernet into en0**, (2) 5 GHz SSID, (3) cloudflared **2026.5.2 → 2026.12.0**, (4) offer `--protocol http2` fallback.

### 16:48 SAST (Dec 8) — heartbeat: all green, no action needed
- Watchdog `ok` (16:39): balance 200 available=true, **cny −0.37**, best_cny_equiv **68.59** (−0.07 since 14:48), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; **8/8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` via **enrol.autoeffortless.com/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false).
- Tunnel: today ERR 601–672 per log = bulk still the 06:45→08:37 outage; since then only stray `Failed to refresh DNS local resolver (i/o timeout)` — last per log: files 12:55Z, fred 13:05Z, tracking 14:00Z, main 14:15Z, enrol 14:20Z → **quiet ~28 min**, zero serving impact (8/8 200 throughout).
- cloudflared still **2026.5.2** (latest 2026.12.0; self-warned 12:47:57Z).
- Traffic: **15 pageviews today** (up from 10 at 14:48; new: /SpecialNeeds ×2, /Apply, /, /refund-policy/ 16:20).
- Disk **44% (20Gi free)**; load 1.82/1.73/1.76; up 22d 13:38; healthcheck `ok` (16:43); 21 LaunchAgents; backup `2026-12-08_02-00` ✅; DNS resolving (region1.v2.argotunnel.com + apple.com OK).
- **Network still Wi-Fi: en1 192.168.3.54, gw 192.168.3.1 — en0 inactive, no Ethernet.**
- Runway ~68.6 CNY-equiv ⇒ **~2 days**; top-up still manual.
- **ESCALATE to Mr D (unchanged, #1 risk):** (1) **Ethernet into en0**, (2) 5 GHz SSID, (3) cloudflared **2026.5.2 → 2026.12.0**, (4) offer `--protocol http2` fallback.

### 14:48 SAST (Dec 8) — heartbeat: all green, no action needed
- Watchdog `ok` (14:39): balance 200 available=true, **cny −0.37**, best_cny_equiv **68.66** (−0.07 since 12:48), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; **8/8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` via **enrol.autoeffortless.com/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false).
- Tunnel: 4,593 errish today — bulk still in the 06:45→08:37 outage window; since then a thin trickle of `Failed to refresh DNS` retries (~1 per 10–20 min, last **12:25:09Z = 14:25 SAST**), **none in the last ~23 min**, and none affecting serving (8/8 hosts 200 throughout). All 8 log mtimes today (7×14:47, named 14:04 ✅ not stale).
- **cloudflared logged its own warning at 12:47:57Z:** `Your version 2026.5.2 is outdated. We recommend upgrading it to 2026.12.0.` — makes the upgrade escalation concrete.
- Traffic: **10 pageviews today** (new: /terms/ 13:06) — 0 events.
- Disk **44% (21Gi free)**; load 1.22/1.54/1.67; up 22d 11:38. Backup `2026-12-08_02-00` ✅. DNS resolving (region1.v2.argotunnel.com + apple.com OK).
- **Network still Wi-Fi: en1 192.168.3.54, default via 192.168.3.1 — no en0 Ethernet.**
- Runway ~68.7 CNY-equiv ⇒ **~2 days**; top-up still manual.
- **ESCALATE to Mr D (unchanged, #1 risk):** (1) **Ethernet into en0** — this morning's outage was pure Wi-Fi, (2) 5 GHz SSID, (3) cloudflared **2026.5.2 → 2026.12.0** (now self-reported), (4) offer `--protocol http2` fallback.

### 12:48 SAST (Dec 8) — heartbeat: all green, no action needed
- Watchdog `ok` (12:39): balance 200 available=true, **cny −0.37**, best_cny_equiv **68.73** (−0.07 since 10:48), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; **8/8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` via **enrol.autoeffortless.com/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false).
- Tunnel: 4,586 errish today — all inside the 06:45→08:37 outage window plus stray DNS retries; **last errish 10:43:59Z** (tingaling DNS retry, 3 lines total). No new errish in the last ~2h. Named log mtime **12:43 today** ✅ (not stale); files/main quiet but mtime today.
- Traffic: **9 pageviews today** (last at 09:53) — no new visitors since 10:48; 0 events.
- Disk **43% (21Gi free)**; load 1.62/1.55/1.58; up 22d 09:39. Backup `2026-12-08_02-00` ✅. Site monitor `OK` (12:40, 200 + render check).
- **Network still Wi-Fi: en1 192.168.3.54, default via 192.168.3.1 — no en0 Ethernet yet.**
- Runway ~68.7 CNY-equiv ⇒ **~2 days**; top-up still manual.
- **ESCALATE to Mr D (unchanged, #1 risk):** (1) **Ethernet into en0** — this morning's outage was pure Wi-Fi, (2) 5 GHz SSID, (3) cloudflared **2026.5.2 → 2026.12.0**, (4) offer `--protocol http2` fallback.

### 10:48 SAST (Dec 8) — heartbeat: all green, no action needed
- Watchdog `ok` (10:38): balance probe 200 available=true, **cny −0.37**, best_cny_equiv **68.80** (−0.57 since 08:48), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; **8/8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` via **enrol.autoeffortless.com/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false).
- Tunnel: 4,572 errish today all from the outage window; **only 3 since 10:28** (files/ngkerk/riverwhisperer stray DNS retries), **0 in main/fred/enrol/tracking/named**. Main tunnel registered 07:13Z quic (jnb06/dur01). Named log mtime **09:48 today** ✅ — not the stale-log trap.
- DNS healthy (region1.v2.argotunnel.com → 198.41.192.x, apple.com OK). en1 192.168.3.54, gw 192.168.3.1 (post-roam subnet).
- **Traffic: 9 pageviews today** (09:47–09:53: /PrePrimary ×4, /Home ×3, /refund-policy ×1), 0 events — first post-outage visitors.
- Disk **44% (20Gi free)**; load 1.86/1.67/1.53; up 22d 07:39. Backup `2026-12-08_02-00` 52 MB ✅.
- Runway ~68.8 CNY-equiv ⇒ **~2 days**; top-up still manual.
- **ESCALATE to Mr D (unchanged, #1 risk):** (1) **Ethernet into en0** — this morning's outage was pure Wi-Fi, (2) 5 GHz SSID, (3) cloudflared **2026.5.2 → 2026.12.0**, (4) offer `--protocol http2` fallback.

## Status: ✅ RECOVERED — ~2h internet/Wi-Fi outage 06:45→08:37 SAST, all green again · watchdog + site monitor both alerted · Ethernet fix now urgent (see 12:48 entry above for latest)

### 08:48 SAST (Dec 8) — heartbeat: ⚠️ REAL OUTAGE overnight, now recovered
- **~2h outage (06:45→08:37 SAST):** every cloudflared log starts `2026-12-08T04:45:21Z` (=06:45 SAST) with `sendmsg: network is unreachable` (en1), `timeout: no recent network activity`, then DNS `192.168.31.1:53 server misbehaving` → `i/o timeout`. **4,430 errish lines today** (main 645, enrol 660, tracking 645, riverwhisperer 643, ngkerk 625, files 619, fred 593).
- **Cause = local internet, not tunnels:** watchdog balance probe `http=000` for 06:47→08:28 (8 consecutive CRITICAL `provider_down` runs), gateway :18789 stayed 200 the whole time (loopback fine). First OK 08:38.
- **Clue:** DNS was on **192.168.31.1** during the failure; Mac is now on **192.168.3.54, router 192.168.3.1** → router/mesh rebooted or Mac roamed to a different SSID/subnet. Matches the known Wi-Fi/QUIC story.
- **Alerts fired correctly (no silent outage):** watchdog `provider_down→ok` at 08:38 → WhatsApp + email; site monitor `localnet→ok` at 08:40 → WhatsApp. Site monitor correctly suppressed the false site-alert while DNS was down on our Mac.
- **Now:** watchdog `ok` (08:48) balance 200 available=true, **cny −0.37**, best_cny_equiv **69.30**, inference 200, gateway 200. Tunnels re-registered 06:37Z on quic (jnb06/dur01); **8 cloudflared procs**; **8/8 public hosts 200**; enrol health `ok` (106 cols / 2 subs / 0 pending / dryRun=false); DNS resolving (dig apple.com OK).
- Disk **45% (20Gi free)**; load 1.66/1.44/1.52; up 22d 05:38. Backup present at 02:00.
- **Traffic today: 0 hits** (last hit 2026-12-07 ×5) — outage window cost nothing commercially.
- Runway ~69.3 CNY-equiv ⇒ **~2–3 days**; top-up still manual.
- **ESCALATE to Mr D — now the #1 risk:** (1) **Ethernet into en0** (biggest win — this outage was pure Wi-Fi), (2) 5 GHz SSID, (3) cloudflared **2026.5.2 → 2026.12.0** (installed version still old), (4) offer: switch tunnels to `--protocol http2` (survives UDP/QUIC loss; DNS still needs working Wi-Fi).

### 04:48 SAST (Dec 8) — heartbeat: all green, no action needed (pre-outage)
- Watchdog `ok` (04:47): balance probe 200 available=true, **cny −0.37**, best_cny_equiv **69.37** (−0.07 since 02:48 — negligible burn), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; **8/8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` via **/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false).
- Tunnel: **0 ERR today**; last ERR still **2026-12-07 14:28:55Z** ⇒ **~12h20m clean**; all cloudflared logs quiet since 16:29 SAST yesterday.
- Disk **44% (20Gi free)**; load 2.44/1.98/1.79; up 22d 01:38. Backup `2026-12-08_02-00` present, 52 MB, log says snapshot exists (no re-run needed).
- Runway: ~69.4 CNY-equiv ⇒ **~2–3 days**; top-up still manual.
- **Waiting on Mr D:** (1) Ethernet into en0, (2) 5 GHz SSID, (3) cloudflared 2026.5.2 → 2026.12.0, (4) fallback `--protocol http2`.

### 02:48 SAST (Dec 8) — heartbeat: all green, no action needed
- Watchdog `ok` (02:46): balance probe 200 available=true, **cny −0.37** ⇒ best_cny_equiv **69.44** (−0.07 since 00:48 — negligible burn), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; **8/8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` via **/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false).
- Tunnel: **0 ERR today**; last ERR remains **14:28:55Z Dec 7** ⇒ ~10h20m clean; all cloudflared logs quiet.
- Disk **44% (20Gi free)**; load 1.80/1.84/1.73; up 21d 23:38. **Backup `2026-12-08_02-00` completed OK** (52 MB — same as 12-07; earlier "626 MB" note was stale).
- Runway: ~69.4 CNY-equiv ⇒ **~2–3 days**; top-up still manual.
- **Waiting on Mr D:** (1) Ethernet into en0, (2) 5 GHz SSID, (3) cloudflared 2026.5.2 → 2026.12.0, (4) fallback `--protocol http2`.

### 00:48 SAST (Dec 8) — heartbeat: all green, no action needed
- Watchdog `ok` (00:46): balance probe 200 available=true, **USD 9.80 / CNY −0.37** ⇒ best_cny_equiv **69.51** (flat since 22:48 — zero burn overnight), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; **8/8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` via **/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false).
- Tunnel: last ERR remains **14:28:54Z Dec 7** ⇒ **~10h20m clean**; all cloudflared logs quiet (healthy — no writes when no errors). Site monitor `OK` (00:40, 200 + render check).
- Disk **44% (20Gi free)**; load 1.46/1.59/1.67; up 21d 21:38; backup newest 2026-12-07_02-00 (today's 02:00 run pending).
- Runway: USD 9.80 ≈ 69.5 CNY-equiv ⇒ **~2–3 days**; top-up still manual.
- **Waiting on Mr D:** (1) Ethernet into en0, (2) 5 GHz SSID, (3) cloudflared 2026.5.2 → 2026.12.0, (4) fallback `--protocol http2`.

### 22:48 SAST — heartbeat: all green, no action needed
- Watchdog `ok` (22:46): balance probe 200 available=true, **USD 9.80 / CNY −0.37** ⇒ best_cny_equiv **69.51** (−0.07 since 20:48; very light burn), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; **8/8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` via **/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false).
- Tunnel: today's ERR lines all inside the 14:26–14:29Z Wi-Fi/QUIC blip; **last ERR 14:28:55Z → ~8h20m clean**. Site monitor `OK` (22:40, 200 + render check).
- Disk **44% (20Gi free)**; load 1.67/1.55/1.55; up 21d 19:38; backup newest 2026-12-07_02-00.
- Runway: USD 9.80 ≈ 69.5 CNY-equiv ⇒ **~2–3 days** at historic burn; top-up still manual.
- **Traffic today:** negligible (5 pageviews, 0 new enrolments).
- **Waiting on Mr D:** (1) Ethernet into en0, (2) 5 GHz SSID, (3) cloudflared 2026.5.2 → 2026.12.0, (4) fallback `--protocol http2`.

### 20:48 SAST — heartbeat: all green, no action needed
- Watchdog `ok` (20:48, re-run manually): balance probe 200 available=true, **USD 9.80 / CNY −0.37** ⇒ best_cny_equiv **69.58** (−0.07 since 18:48; very light burn), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; **8/8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` via **/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false).
- Disk **44% (20Gi free)** — tightest yet (36Gi on Oct 23); load 1.73/1.77/1.71; up 21d 17:38.
- Tunnel: only benign WRN blips (last 14:28Z connection-terminated, self-reconnected). No ERR today.
- **Traffic today:** 6 hits on tingalingschools.com = **5 pageviews** (1 event). Negligible.
- Runway: USD 9.80 ≈ 70 CNY-equiv ⇒ **~2–3 days** at historic burn; top-up still manual.

### 18:48 SAST — heartbeat: all green, no action needed
- Watchdog `ok` (18:45): balance probe 200 available=true, cny −0.37, best_cny_equiv **69.65** (−0.07 since 16:48; very light burn), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs** (fred/enrol/tracking/files/ngkerk/main/tingaling/riverwhisperer); **8/8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` via **/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false).
- **Tunnel: 0 ERR lines since 14:28:55Z** (~4h20m clean). Last errors = tail of the 14:26–14:29Z Wi-Fi/QUIC blip cluster.
- Site monitor `OK` (18:40, 200 + render check).
- Disk **43% (21Gi free)**; load 1.84/1.67/1.79; up 21d 15:38; backup newest 2026-12-07_02-00.
- Runway ~69.7 CNY-equiv ⇒ **~2–3 days**. Top open risk unchanged: manual top-up.

### 16:48 SAST (Dec 7) — heartbeat: all green; blips repeat, root cause confirmed as Wi-Fi
- Watchdog `ok` (16:45): balance probe 200 available=true, cny −0.37, best_cny_equiv **69.72** (−0.07 since 14:44; very light burn), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; **8/8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk).
- **Blip clusters today (all self-healed):** 08:12–08:16Z, 13:59Z, 14:14–14:16Z, 14:26–14:29Z (latest, ~84 err lines). Every conn re-registered within ~60 s; **0 ERR since 14:29Z**.
- **Root cause re-verified:** default route = **en1 Wi-Fi only**; en0/en8 Ethernet **inactive (no cable)**, en9 absent. Gateway ping avg 14.5 ms / max 20 ms (earlier 85 ms max). Wi-Fi UDP jitter kills QUIC idle conns → repeated blips.
- **Waiting on Mr D:** (1) plug Ethernet into en0 [free, fixes class], (2) move to 5 GHz SSID, (3) cloudflared 2026.5.2 → 2026.12.0, (4) fallback `--protocol http2`.
- Site monitor `OK` (16:40, 200 + render check).
- Disk **44% (20Gi free)**; load 2.00/1.82/1.73; up 21d 13:38; backup newest 2026-12-07_02-00.
- Runway ~69.7 CNY-equiv ⇒ **~2–3 days**. Top open risk unchanged: manual top-up.

### 14:48 SAST — heartbeat: all green, no action needed
- Watchdog `ok` (14:44): balance probe 200 available=true, cny −0.37, best_cny_equiv **69.79** (−0.07 since 12:44; very light burn), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; **8/8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` via **/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false).
- Tunnel errish today still **236 total = all inside 08:12–08:16Z QUIC blip**; nothing since (~6.5h clean). Site monitor `OK` (14:40, 200 + render check).
- Disk **44% (20Gi free)**; load 1.37/1.52/1.58; up 21d 11:38; backup newest 2026-12-07_02-00.
- Runway ~69.8 CNY-equiv ⇒ **~2–3 days**. Top open risk unchanged: manual top-up.

### 12:48 SAST — heartbeat: all green, no action needed
- Watchdog `ok` (12:44): balance probe 200 available=true, cny −0.37, best_cny_equiv **69.86** (flat since 10:48; inference 200, gateway 200).
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs** (fred/enrol/tracking/files/ngkerk/main/tingaling/riverwhisperer); **8/8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` via **/api/enrol/health** (106 cols / 2 subs / 0 pending / dryRun=false) — note: path is `/api/enrol/health`, not `/health`.
- Tunnel errish today 236 total = **all inside 08:12–08:16Z QUIC blip**; last err 08:15:56Z, nothing since (~4.5h clean). Site monitor `OK` (12:40, HTTP 200 + render check).
- Disk **44% (20Gi free)**; load 1.56/1.58/1.59; up 21d 9:38; backup newest 2026-12-07_02-00.
- Runway ~69.9 CNY-equiv ⇒ **~2–3 days**. Top open risk unchanged: manual top-up.

### 10:48 SAST — heartbeat: all green, river fix holding
- Watchdog `ok` (10:43): balance probe 200 available=true, cny −0.37, best_cny_equiv **69.93** (−0.22 since 08:48 — normal burn), inference 200, gateway 200.
- **River fix holding:** 4/4 conns registered 08:33Z post-kickstart, **0 ERR since 08:34Z** (~2h15m), site 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; 8/8 public hosts **200** (app, autoeffortless.com, fred, files, tingalingschools, enrol health `ok` 106 cols/2 subs/0 pending/dryRun=false, theriverwhisperer.co.za, ngkerk).
- Tunnel errish today **264 = all inside the 08:12–08:16Z QUIC blip** (handled at 10:35); nothing since.
- Disk **44% (20Gi free)**; load 1.61/1.62/1.70; up 21d 7:39; backup newest 2026-12-07_02-00; site monitor `OK` (10:40); healthcheck exit 0.
- Runway ~69.9 CNY-equiv ⇒ **~2–3 days**. Top open risk unchanged: manual top-up.

### 08:48 SAST — heartbeat: all green, no action needed
- Watchdog `ok` (08:43): balance probe 200 available=true, best_cny_equiv **70.15** (−0.14 since 08:00 — negligible), inference 200, gateway 200. **~17h clean since outage fix.**
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; all **8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol health, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` (106 cols / 2 subs / 0 pending / dryRun=false); healthcheck exit 0; site monitor `OK` (08:40).
- Disk **44% (20Gi free — down 1Gi)**; load 2.02/1.87/1.75; up 21d 5:38. Backup newest 2026-12-07_02-00. Tunnel errish today: **0**.
- Runway unchanged: ~70 CNY-equiv ⇒ **~2–3 days** at historic burn. Top open risk (top-up is manual).

### 08:00 SAST — heartbeat: all green, no action needed
- Watchdog `ok` (07:53): balance probe 200 available=true, best_cny_equiv **70.29** (flat — no burn), inference 200, gateway 200. **~17h clean since outage fix.**
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; all **8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol health, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` (106 cols / 2 subs / 0 pending / dryRun=false).
- Tunnel errish today: **0** (last real: Dec 6 17:24Z riverwhisperer context-canceled — harmless).
- Disk **43% (21Gi free)**; load 2.39/1.90/1.73; up 21d 4:51. Backup newest 2026-12-07_02-00. Traffic 1 hit today.
- Runway unchanged: ~70 CNY-equiv ⇒ **~2–3 days** at historic burn. Top open risk (top-up is manual).

### 06:48 SAST — heartbeat: all green, no action needed
- Watchdog `ok` (06:43): balance probe 200 available=true, best_cny_equiv **70.29** (flat — no burn), inference 200, gateway 200. **~14h clean since outage fix.**
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; all **8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol health, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` (106 cols / 2 subs / 0 pending / dryRun=false).
- Disk **43% (21Gi free)**; load 1.95/1.83/1.79; up 21d 3:38. Backup newest 2026-12-07_02-00. Site monitor `OK` (06:40).
- Runway unchanged: ~70 CNY-equiv ⇒ **~2–3 days** at historic burn. Top open risk (top-up is manual).

### 04:48 SAST — heartbeat: all green, no action needed
- Watchdog `ok` (04:42): balance probe 200 available=true, best_cny_equiv **70.36** (flat — no burn), inference 200, gateway 200. **6h+ clean since outage fix.**
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; 7 public hosts all **200**.
- Enrol health `ok` (106 cols / 2 subs / 0 pending / dryRun=false).
- Disk **43% (21Gi free)**; load 1.85/1.67/1.65; up 21d 1:38. Tunnel errish today: **0** (last real: Dec 6 17:24Z riverwhisperer context-canceled — harmless).
- **1 pageview today** (04:48) — negligible.
- Runway unchanged: ~70 CNY-equiv ⇒ **~2–3 days** at historic burn. Still the top open risk (top-up is manual).

### 02:48 SAST — heartbeat: all green, no action needed
- Watchdog `ok` (02:42): balance probe 200 available=true, USD-equiv **70.43 CNY** (flat — no burn overnight), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; all **8 public hosts 200**.
- Enrol health `ok` (106 cols / 2 subs / 0 pending / dryRun=false).
- Disk **43% (21Gi free)**; load 1.56/1.70/1.70.

### 00:48 SAST — heartbeat: all green, no action needed
- Watchdog `ok` (00:42): balance 200 available=true, best_cny_equiv **70.50** (flat — no burn), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; all **8 public hosts 200**.
- Enrol health `ok` (106 cols / 2 subs / 0 pending / dryRun=false).
- Disk **43% (21Gi free)**; load 2.33/2.12/1.94; up 20d 21:38; last cloudflared err stale (Dec 6 10:46Z).

### 16:48 SAST (Dec 6) — heartbeat: DeepSeek outage CLOSED, watchdog false-alarm bug fixed
- 🔴→✅ **Provider outage (Dec 5 09:36 → Dec 6 15:40, ~30h):** watchdog `balance_empty` / `is_available=false` every 10 min. Recovered 15:40 (USD top-up now shows **USD 9.97**, CNY −0.37). Verified live: `/user/balance` is_available=true + 1-token infer **HTTP 200** (`deepseek-flash`, "OK").
- 🐞 **Watchdog bug fixed (root cause of alert spam):** `scripts/api-watchdog.sh` judged low balance on **CNY only** → with CNY −0.37 it re-alerted "low_balance" every 2h forever (9 emails today alone). Now computes **max spendable balance across currencies in CNY-equivalent** (USD×7.1) and warns only if that is < 30. State file now `status:"ok"`; recovery email sent 16:48. Backup: `backups/api-watchdog.sh.bak-2026-12-06`.
- **Traffic:** **0 hits today** (Dec 5 = 1, Dec 4 = 5). So the outage hit no live customers — the AI paths (portal chat / WhatsApp auto-reply / site AI / DocChat) were down but idle.
- **Tunnels:** fleet-wide QUIC blip **12:45–12:48 SAST** (main/files/fred/enrol/tracking/ngkerk/river) — all self-reconnected; last errish **10:47:02Z** ⇒ ~6h clean. 8 cloudflared procs. All 8 public hosts **200** (app, autoeffortless.com, fred, files, tingalingschools, enrol health, theriverwhisperer.co.za, ngkerk).
- **Infra green:** healthcheck `ok` @16:38; ports 3000/3001/3015/8080/8091/8092/8099/18789 all 200; 21 LaunchAgents (only api-watchdog nonzero — it exits 1 on warnings by design, now exit 0); enrol health ok (106 cols / 2 subs / 0 pending / dryRun=false); backups newest 2026-12-06_02-00 (626 MB); disk **43% (21Gi free)**; load 1.70/1.68/1.66; up **20d 13:38**; 0 app errors.
- ⏳ **Note:** disk free fell to 21Gi (was 36Gi on Oct 23) — monitor; cloudflared **2026.5.2** vs latest **2026.12.0** (all 7 tunnels; needs Mr D's go-ahead in a quiet window).

### Open blockers (unchanged unless noted)
1. **DeepSeek balance runway** — USD 9.97 ≈ 70 CNY-equiv; historic burn ~23 CNY/day ⇒ **~2–3 days**. Watchdog now warns at 30 CNY-equiv (~1 day).
2. **No fallback provider** (plan ready in `memory/fallback-model-plan.md`, not applied).
3. Reboot cause + P1 LaunchDaemon migration approval.
4. UPS (R1,293) — power protection.
5. Fallback DNS.
6. QUIC→http2 trial awaiting go.

### Recently completed (see `memory/2026-12-06.md` + `memory/task_history.md`)
- 15:35 — River Whisperer full up-check (origin/public/functional/AI/tunnel) ✅
- Oct 23 11:20 — DeepSeek ran dry as projected (recurring risk; top-up discipline still manual)
