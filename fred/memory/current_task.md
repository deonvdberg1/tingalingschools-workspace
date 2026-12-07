# Current Task — updated 2026-12-07 00:48 SAST

## Status: ✅ ALL GREEN — AI provider healthy · infra/sites/tunnels green · 1 pageview today

### 00:48 SAST — heartbeat: all green, no action needed
- Watchdog `ok` (00:42): balance 200 available=true, best_cny_equiv **70.50** (flat — no burn), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; all **8 public hosts 200**.
- Enrol health `ok` (106 cols / 2 subs / 0 pending / dryRun=false).
- Disk **43% (21Gi free)**; load 2.33/2.12/1.94; up 20d 21:38; last cloudflared err stale (Dec 6 10:46Z).

### 22:48 SAST (Dec 6) — heartbeat: all green, no action needed
- Watchdog `ok` (22:41): balance probe 200 available=true, best_cny_equiv **70.50** (flat — no burn today), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 cloudflared procs**; all **8 public hosts 200** (app, autoeffortless.com, fred, files, tingalingschools, enrol health, theriverwhisperer.co.za, ngkerk).
- Enrol health `ok` (106 cols / 2 subs / 0 pending / dryRun=false).
- Disk **43% (21Gi free)**; load 1.78/1.69/1.68; up 20d 19:38; **1 pageview today** (first of the day — negligible).

### 20:48 SAST — heartbeat: all green, no action needed
- Watchdog `ok` (20:41): balance 200 available=true, best_cny_equiv **70.57** (unchanged — no burn today), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; **8 unique cloudflared tunnels, no duplicates**; 6 public hosts 200 + enrol health `ok` (106 cols / 2 subs / 0 pending / dryRun=false).
- Disk **43% (21Gi free)**; load 1.69/1.63/1.69; up 20d 17:38; 0 traffic today.

### 18:48 SAST — heartbeat: all green, no action needed
- Watchdog `ok` (18:41): balance probe 200 available=true, best_cny_equiv **70.57** (~same as 16:48, no burn today), inference 200, gateway 200.
- Ports 3000/3001/3015/8080/8091/8092/8099/18789 all **200**; 8 cloudflared procs; 7/8 public hosts 200 + enrol `/api/enrol/health` **ok** (106 cols / 2 subs / 0 pending / dryRun=false) — earlier "404" was my wrong path guess.
- Disk **43% (21Gi free)** stable; load 1.60/1.71/1.68; up 20d 15:38; no tunnel errors in tails; 0 traffic today.
- Runway unchanged: USD 9.97 ≈ 70.6 CNY-equiv ⇒ ~2–3 days at historic burn.

### 16:48 SAST — heartbeat: DeepSeek outage CLOSED, watchdog false-alarm bug fixed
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
