# Design maintenance

## Documentation workflow

Read relevant wiki pages and repository documentation before proposing changes. Discuss a complete subject or page section at a time, presenting related recommendations together; do not restrict collaboration to two incremental questions per turn. Distinguish proposals from approved decisions. Document completed agreements with focused commits. Keep unresolved proposals in discussion unless the user requests a record; such records must be explicitly marked unconfirmed and must not be presented as rules. Update directly affected pages together.

On every design pass, including proposals before publication, check the affected rules against current decisions, terminology, examples, and dependent systems. Check event scope and ordering, object lifetime, timing, discovery, and player-control constraints where relevant. Keep a single authoritative home for each rule and link to it. Record unresolved ambiguity as open rather than inventing an answer. Correct safe editorial inconsistencies; bring substantive conflicts to the user before changing a confirmed decision. State the check result and any material unresolved issues when reporting the pass.

After every design documentation commit, review its changes, affected system dependencies, and consistency with confirmed decisions. Correct contradictions or omissions. After every 10 design documentation commits, audit the complete wiki for consistency, terminology, relationships, duplication, outdated material, open questions, deferred features, and scope creep. Correct safe editorial issues; bring substantive design conflicts to the user.

## Audit tracking

- Counting scope: design documentation commits starting with the first agreed-concept documentation commit. The pre-existing initial welcome-page commit is excluded.
- Total design documentation commits: **19**.
- Commits since the last full audit: **9** (last audit completed with commit 10).
- Next full audit due at design documentation commit: **20**.
- Full audits completed: **1**.

Increment these counts in each design documentation commit. Record a completed full audit here when due. Git history supplies the corresponding commit identities; do not depend on conversation memory.

## Full audit 1 — design documentation commit 10

Reviewed all four wiki pages and the repository README against confirmed decisions and the latest roster agreement.

- **Consistency and terminology:** authored enemy types supersede procedural behavior generation; use “early attacker” in the roster to distinguish attack delay from travel speed. Removed the stale statement that roster selection was entirely open.
- **System relationships:** checked horizontal movement and upward fire against formation gaps, coordinated attacks, offscreen return state, paused timed effects, wave completion, and the encyclopedia. Equipment damage persists through return travel; shield interaction details remain open.
- **Organization and duplication:** the roster belongs on Formation behavior, with Home linking to it. Player interaction retains the loop and links to formation rules rather than duplicating them. The earlier fifteen-item repertoire remains explicitly candidate material, not a production checklist.
- **Open and deferred work:** shield rules, formation protection, return-slot handling, timer coordination, spell composition, player damage/failure rules, and run-ending/reward details remain unresolved. Generated enemy variants, vertical movement, targeting, and potential post-1.0 endless mode retain their existing status.
- **Scope:** the four-type roster is a testing baseline. No numerical balance, engine, platform, implementation architecture, or additional enemy catalog was approved. Later enemy candidates are not prototype requirements.
- **Substantive design conflicts:** none identified. No confirmed decision was changed by the audit.
