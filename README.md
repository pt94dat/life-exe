[Chơi LIFE.EXE](https://pt94dat.github.io/life-exe/) · [Máy chủ công khai](https://life-exe-world-pt94dat.mpham22.chatgpt.site/) · [Offline V0.04](https://pt94dat.github.io/life-exe/offline.html)

# LIFE.EXE V0.05 — Thành phố số 48
Prototype public shared city; 8 slots (humans take NPC roles), server authoritative.
- 9 walkable districts and 9 interactable objects: house, office, café, station, park, market, beach, clinic, civic office; object-specific actions, destination shortcuts and WASD.
- 12 allocated skills (24 points, cap 5) and optional free maximum talent. One profile configuration per inherited resident; custom specialty is a descriptive label, not arbitrary executable ability.
- PvP opt-in for both humans, safe districts, new-join protection, pair and target cooldown, energy/defense, injuries and clinic recovery. NPC targets can be attacked except safe areas; law prototype tracks witnesses, report and fictional fine. No permanent death, real legal simulation or detailed criminal mechanics.
- 17 authored storylets, NPC schedules, chat, work, job transitions, inventory, health, reputation, stress. No generative AI, persistent personal accounts, full family tree, supernatural gameplay, vehicles driving, or unlimited population yet. Life state/generation/family/history fields are foundations only.
- V4 main record lazily upgraded in place; existing row copied to backup-v004 before migration, no deletion or reset. Offline v4 preserved separately. No added storage binding or paid subscription.
- Tests: node worker/test.mjs (40 checks, in-memory SQLite adapter), node --check worker/index.js, bash scripts/build.sh, node scripts/validate-artifact.mjs. Browser QA separate.

Live browser QA: two independent sessions joined the same public world, nearby chat delivered, Khánh moved from home to beach and swimming reduced energy 100 → 85; profile preview confirmed 5/5 gifted logic and 2 remaining points without committing a resident profile.
