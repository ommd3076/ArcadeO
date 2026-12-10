# ArcadeO

ArcadeO is an installable arcade for two players. It supports remote play on two devices and together play on one device, with server-authoritative rules and input paused while offline.

**Status:** the app is built and verified locally on `master`. Cloudflare deployment and physical-phone certification are separate stages and are still pending.

## Production readiness

The production readiness report is in [ARCADEO-PRODUCTION-READINESS.md](planning/review/ARCADEO-PRODUCTION-READINESS.md). It lists the current validation, cleanup measurements and deployment prerequisites. The release steps are in [ARCADE-RELEASE-PREPARATION.md](planning/review/ARCADE-RELEASE-PREPARATION.md).

Use `npm ci` for reproducible dependency installation. Generated browser and runtime evidence goes to the git-ignored `.local/evidence` folder. Credentials, local databases and traces are not committed. Run `node scripts/verify-production.mjs` after `npm run build` to check the public identity, notices, privacy boundaries and the initial JavaScript budget.

## Games Included
- **Connect Four**
- **Rock Paper Scissors**
- **Ludo**
- **Snakes & Ladders**
- **Dots & Boxes**
- **SOS**
- **Hand Cricket**
- **Sudoku** (Solo Practice, Live Duel, Asynchronous Challenge)

## Architecture
- **Frontend**: React 19, TypeScript, Vite, React Router, Lucide icons, semantic CSS token system (Standard & Romantic families with Dark & Light variants).
- **Backend**: Cloudflare Worker with same-origin JSON API and static SPA assets.
- **State & Authority**: Cloudflare Durable Objects with SQLite storage for live match authority, atomic commits, and idempotent action receipts.
- **Projection & Storage**: Cloudflare D1 for accounts, sessions, puzzle catalog, match registry, and result projections.

## Local Development Commands

```bash
# Install dependencies
npm ci

# Start development servers
npm run dev

# Run unit tests
npm test

# Run worker integration tests
npm run test:integration

# Typecheck codebase
npm run typecheck

# Lint and format check
npm run lint
npm run format:check

# Verify Sudoku puzzle catalog
npm run content:verify
```

## Ports and Proxy
- **Vite Dev Server**: `http://localhost:5173`
- **Wrangler Worker**: `http://localhost:8787` (proxied automatically via `/api` in Vite)

For phone/PC testing, both devices must use the same exact LAN origin. In PowerShell, replace the example IP with this PC's Wi-Fi address:

```powershell
$env:ARCADE_DEV_ORIGIN = 'http://192.168.1.12:5173'
npm run dev
```

Open that URL on both devices; sign in separately as A and B, choose Remote, accept the invitation and confirm Ready on each device. Together uses one shared controller. HTTP LAN uses development cookies and the safe UUID helper; production requires HTTPS and exact Origin validation.

To test without touching existing accounts or matches, use isolated state and free ports:

```powershell
$env:ARCADE_DEV_PORT = '5183'
$env:ARCADE_WORKER_PORT = '8793'
$env:ARCADE_DEV_ORIGIN = 'http://192.168.1.12:5183'
$env:ARCADE_DEV_STATE = '.local/isolated-phone-test'
npm run dev
```

Synthetic credentials are written privately under the isolated state path. Do not share or commit those files. Omit `ARCADE_DEV_STATE` only when you intentionally want the existing local saved state. An exact LAN Origin applies to the PC too, so use the LAN URL rather than localhost during the same test. Stop the test server and clear the task-specific environment variables afterward.

Cloudflare account/database/secret preparation and the separate deployment and hardware gates are documented in [Arcade release preparation](planning/review/ARCADE-RELEASE-PREPARATION.md).
