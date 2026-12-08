# Current Task — updated 2026-12-08 00:48 SAST

## Status: ✅ ALL GREEN — provider + infra + 8/8 sites up · ~10h clean since last QUIC blip · Wi-Fi fix still pending Mr D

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
