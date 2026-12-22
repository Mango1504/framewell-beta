# Security & privacy — Framewell beta

## Privacy (what leaves your PC)
- **Nothing by default.** No account, no telemetry, no analytics in the beta.
  Diagnostics, process lists, and settings stay on your PC.
- **Network tests** ping public probe hosts in game-server cities and your
  router/ISP hops — that's the measurement you asked for. No payload data,
  no identifiers.
- **Screenshots/reports you share** in Discord or GitHub issues are your
  choice; check them for private info first.

## What Framewell touches on your PC
- Reads: processes, services, startup apps, network adapter settings,
  GPU/thermal sensors, active connections (to find your game server —
  no game-memory reading, no injection).
- Changes (only with your click, each with preview + undo): adapter
  power-saving, QoS DSCP marking, background-app trim, debloat removals,
  service start types. Admin rights are requested per fix, never silently.
- Never: game files, game memory, anti-cheat surfaces, security settings
  (Defender/firewall stay on), other people's data.

## Download integrity
Beta builds are unsigned (SmartScreen will warn). Integrity comes from
downloading **only** from this repo's Releases and verifying the published
SHA-256 checksum — see CHECKSUMS.md. Report any other "Framewell download"
source to us; it isn't ours.

## Reporting a security issue
Please don't post exploit details publicly. Use GitHub's private
vulnerability reporting on this repo (Security tab) or DM a Dev in Discord.
Best-effort response — one dev. Credit given with permission.
