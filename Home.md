# Build-a-Werewolf — Project Wiki

## Current Status (MVP)

**Phase:** Foundation complete, core gameplay implementation in progress.

### ✅ Completed
- Next.js + TypeScript scaffold created
- Meet app route scaffolding (side panel + main stage)
- Firebase client initialization wired
- Firestore rules scaffolded
- Initial game engine module + first unit test
- GitHub repository connected with progress commits

### 🔄 In Progress
- Meet add-on context wiring (meeting ID binding)
- Firestore schema helpers (typed CRUD)
- Lobby + host controls
- Role secrecy end-to-end enforcement

### ⏳ Missing / Next
- Night/day/vote/reveal full loop with host-authoritative resolution
- Wolves-only chat with strict permissions
- Theme editor + Storage uploads + live sync + lock toggle
- Complete Firestore rule hardening for phase/role constraints
- Full pure-function game engine + test coverage
- Meet add-on deployment config and private tester setup docs
- Firebase Hosting production deployment docs

## Decisions Locked
- Vote mode default: **secret**
- Day timer default: **360s**
- Tie handling: **no elimination**
- MVP roles: **Werewolf, Villager, Seer, Doctor**

## Tracking
- Repo: <https://github.com/Alxrperez/werewolf-game>
- Status doc in repo: `docs/PROJECT_STATUS.md`

_Last updated: 2026-02-26 (EST)_
