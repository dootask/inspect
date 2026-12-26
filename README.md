# Inspect — DooTask QR Code Equipment Inspection & Maintenance

Enterprise QR-code equipment and facility inspection plugin for DooTask v2 (Caoliao QR alternative), powered by a 100% MoonBit 1.0 Native single-binary backend + SQLite WAL + React 19 Vite Tailwind v4 SPA.

## Key Features

- **One-Item-One-Code Registry & A4 Sticker Printing**: Manage equipment & facility inspection points by area, category, owner, checklist template, and frequency (`daily` / `weekly` / `monthly`), with cryptographic scan tokens, optional anti-spoof verification codes, anti-duplicate check-in cooldowns, high-DPI QR PNG download, and batch A4 QR sticker printing (6 or 9 stickers/page).
- **Custom Checklist Templates & Auto-Anomaly Detection**: Build reusable checklists with 4 field types — Normal/Abnormal toggle, Numeric Range (auto-flags out-of-range readings and compares delta vs last check-in), Checkbox confirmation, and Text note — plus mandatory on-site photo on abnormal and `capture="environment"` live camera enforcement.
- **3-Second Mobile QR Check-in & Real Canvas Photo Watermarking**: Scan `/apps/inspect/scan/:code` inside DooTask or from external mobile browsers (strict privacy isolation), tap **Mark All Normal**, and automatically burn point name, asset code, timestamp, and inspector watermark onto uploaded photos before server-side strict JPG/PNG/WebP validation.
- **Abnormal Rectification Closure & Overdue Alerts**: Auto-generate abnormal tickets (`pending -> in_progress -> pending_review -> closed`), compare issue vs rectification photos side by side, dispatch DooTask maintenance tasks with one click, notify owners & DooTask alert groups, run periodic missed-inspection scans (`@plugin_kit.run_periodic`), sync real-time menu badges, and export dual-sheet `.xlsx` ledgers.

## Verification Commands

- Backend unit tests: `cd src/backend && moon test --target native`
- Frontend check & build: `cd src/frontend && npx tsc --noEmit && pnpm build`
- Docker image build: `docker build -t dootask/inspect:0.1.0 -f src/Dockerfile src`
