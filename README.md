# Framewell — beta downloads & feedback

**More FPS. Lower ping. Less lag — measured, not promised.**

Framewell is a Windows game optimizer that measures your PC and connection
first, then fixes what's actually costing you ping, FPS, and performance —
with before/after numbers for every change, and undo for every fix.

This repo hosts **beta downloads and issue reports**. The source code lives
in a private repo during beta.

## What it does
- **Best-server scan** — ranks game regions by lowest stable ping from your
  connection (Marvel Rivals, Valorant, Fortnite, Dead by Daylight).
- **Lag diagnosis** — router vs ISP vs server vs your own PC, with evidence.
  (Example from the dev's PC: 46 ms ping to Singapore, still rubber-banding —
  traced to 2.4 GHz Wi-Fi at home. A ping subscription would have fixed
  nothing; the fix was free.)
- **Local lag & performance fixes** — adapter power-saving, QoS marking,
  background-app trim, debloat — each with exact preview, one-click undo,
  and a before/after test.
- **Monitor** — FPS/frametime from real captures (no capture = it says so,
  never an invented number), latency/jitter, GPU thermals, route verdict.
- **Real-time task manager** — every process, live CPU/memory, end/priority
  controls with protected core/game/security lists.

## What it doesn't do (honest list)
- No in-game overlay yet (roadmap #1).
- No "+30% FPS" promises. If a fix changes nothing on your PC, Framewell
  shows you that too.
- No touching game files, game memory, or anti-cheat surfaces. Ever.
- No account, no telemetry in the beta. Diagnostics stay on your PC.

## Download (beta)
Latest build: see [Releases](../../releases) — portable ZIP, ~11 MB.
Keep the support folder next to `Framewell.exe`. Uninstall = delete folder.

> ⚠️ **SmartScreen warning is expected.** Framewell beta is not code-signed
> yet, so Windows will show "Windows protected your PC" the first time.
> That's expected for a new indie tool, not a virus detection. Click
> **More info → Run anyway** only if you downloaded it from this repo's
> official release and the SHA-256 checksum matches (see CHECKSUMS.md).
> If that makes you uncomfortable, wait for the signed release — no hard
> feelings.

## System requirements
- Windows 10/11, 64-bit
- WebView2 runtime (preinstalled on most Windows 11; free from Microsoft)
- ~50 MB disk
- Admin rights only when you apply a fix (asked per fix, never silently)
- NVIDIA GPU for full thermal readings; other GPUs degrade gracefully

## Known issues (beta)
- No in-game overlay yet.
- Apps tab detection is weak in the current build (being fixed).
- Server scan takes ~1–2 minutes (regions probed one at a time).
- Unsigned build → SmartScreen warning (above).
- FPS shown only after a capture session; no always-on counter yet.
- Thermal readings best on NVIDIA/ASUS; may be missing elsewhere.

## Feedback
- **Discord (fastest):** beta server invite opens with Wave 0 — link will
  be posted here and on https://framewellgg.vercel.app. Channels:
  #before-after for ping/FPS numbers, #bug-reports, #feature-requests.
- **GitHub issues:** use the bug / performance-report templates here.
- "No change" results are useful data. Report them.

## Privacy
Framewell runs locally. Your diagnostics, process list, and settings never
leave your PC — there's no account and no telemetry in the beta. Network
tests ping public probe hosts in game-server cities (that's the point of
the test) and nothing else. See SECURITY.md.

## Roadmap
In-game FPS/frametime/ping overlay → per-game auto-profiles (apply on
launch, restore on exit) → session performance reports → signed release
(Microsoft Store). Beta testers shape the order.
