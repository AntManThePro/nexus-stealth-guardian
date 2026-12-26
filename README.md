# NEX•US STEALTH GUARDIAN v1.1

Daily_Ant EliteBook boot rescue console — the v0.2 layout Anthony loved, rebuilt into a real field tool. No demo data, no canned verdict.

## Live site

https://antmanthepro.github.io/nexus-stealth-guardian/

## Open it

Open the live site above in any modern browser (phone or desktop), or open `index.html` from this repo. Everything runs locally; entries save in that browser's localStorage on that device only. No account, no upload, and there is deliberately no field for passwords, PINs, or BitLocker keys.

## How to use it

1. Name the machine, model/notes, and location.
2. Tap the account that matches the login screen (Daily_Ant, Admin, or Administrator).
3. Work the six-check boot assessment — PASS / FAIL / N/A for each. The verdict banner is computed from your taps; it will not say "stable" until the checks earn it.
4. If sign-in is broken, follow the rescue path in order: password first, then Shift+Restart → Safe Mode → rename the NGC folder to `NGC.old` → reboot → fresh PIN → disable the built-in Administrator → cold-reboot proof.
5. Export the field report (text + JSON) or capture the full report-card PNG from the sticky bottom bar.

## What's inside

- `index.html` — the whole app, single file (Stealth Guardian v1.1)
- `originals/v0.1.html` / `originals/v0.2.html` — Anthony's original v0.1 and v0.2, preserved untouched
- `icons/` — custom shield-and-fan icon set (favicon.ico, 32/192/512 PNG, 180 apple-touch)
- `manifest.json` — installable web-app manifest

Visual system: neon green `#00ff87`, cyan `#60efff`, pink `#ff0080`, yellow `#ffcc00` — particle fan blast, pulsing header, spark bursts, timestamped terminal. Particle density and glow are live controls; reduced-motion is respected.

*Fine print: tap the pink title five times for the fan-blast salute. The fans were never broken. They were applauding.*

## v1.1 pro actions

Phone layout is single-column by default (two columns only at 980px+ desktop width). Technician pack adds ticket/technician/severity, a persisted incident timer, share-sheet + print/PDF report, and a copy-ready Windows command pack (disable built-in Administrator, BitLocker status, failed sign-ins, DISM/SFC, battery report, timestamped NGC rename) — commands copy to clipboard only; they never run from the page.
