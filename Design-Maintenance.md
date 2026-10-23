# Design maintenance

## Documentation workflow

Read relevant wiki pages and repository documentation before proposing changes. Discuss a complete subject or page section at a time, presenting related recommendations together; do not restrict collaboration to two incremental questions per turn. Distinguish proposals from approved decisions. Document completed agreements with focused commits. Keep unresolved proposals in discussion unless the user requests a record; such records must be explicitly marked unconfirmed and must not be presented as rules. Update directly affected pages together.

On every design pass, including proposals before publication, check the affected rules against current decisions, terminology, examples, and dependent systems. Check event scope and ordering, object lifetime, timing, discovery, and player-control constraints where relevant. Keep a single authoritative home for each rule and link to it. Record unresolved ambiguity as open rather than inventing an answer. Correct safe editorial inconsistencies; bring substantive conflicts to the user before changing a confirmed decision. State the check result and any material unresolved issues when reporting the pass.

After every design documentation commit, review its changes, affected system dependencies, and consistency with confirmed decisions. Correct contradictions or omissions. After every 10 design documentation commits, audit the complete wiki for consistency, terminology, relationships, duplication, outdated material, open questions, deferred features, and scope creep. Correct safe editorial issues; bring substantive design conflicts to the user.

## Audit tracking

- Counting scope: design documentation commits starting with the first agreed-concept documentation commit. The pre-existing initial welcome-page commit is excluded.
- Total design documentation commits: **21**.
- Commits since the last full audit: **1** (last audit completed with commit 20).
- Next full audit due at design documentation commit: **30**.
- Full audits completed: **2**.

Increment these counts in each design documentation commit. Record a completed full audit here when due. Git history supplies the corresponding commit identities; do not depend on conversation memory.

## Full audit 1 — design documentation commit 10

Reviewed all four wiki pages and the repository README against confirmed decisions and the latest roster agreement.

- **Consistency and terminology:** authored enemy types supersede procedural behavior generation; use “early attacker” in the roster to distinguish attack delay from travel speed. Removed the stale statement that roster selection was entirely open.
- **System relationships:** checked horizontal movement and upward fire against formation gaps, coordinated attacks, offscreen return state, paused timed effects, wave completion, and the encyclopedia. Equipment damage persists through return travel; shield interaction details remain open.
- **Organization and duplication:** the roster belongs on Formation behavior, with Home linking to it. Player interaction retains the loop and links to formation rules rather than duplicating them. The earlier fifteen-item repertoire remains explicitly candidate material, not a production checklist.
- **Open and deferred work:** shield rules, formation protection, return-slot handling, timer coordination, spell composition, player damage/failure rules, and run-ending/reward details remain unresolved. Generated enemy variants, vertical movement, targeting, and potential post-1.0 endless mode retain their existing status.
- **Scope:** the four-type roster is a testing baseline. No numerical balance, engine, platform, implementation architecture, or additional enemy catalog was approved. Later enemy candidates are not prototype requirements.
- **Substantive design conflicts:** none identified. No confirmed decision was changed by the audit.

## Full audit 2 — design documentation commit 20

Reviewed all seven current wiki pages, repository documentation, Git history, and the narrative/domain update against the established design.

- **Premise and terminology:** replaced the outdated provisional wizard-theme statement with the established Domain Wizard premise. Domain Wizard denotes the caretaker role; Earth, Water, Fire, and Air describe the four primary source domains, not player classes. The protagonist receives a new, resource-rich, fauna-free domain. All domains begin without fauna; their later creature populations reflect stewardship, so these facts do not conflict.
- **Combat and domain relationships:** pre-run domain choice supplies pools, formations, properties, and potential resource drops while preserving horizontal positioning, automatic upward fire, distinct waves, persistent gaps, authored types, reusable behaviors, coordinated attacks, return travel, shield rules, and offscreen timing. “Modular enemy behaviors” does not reinstate deferred procedural generation. The four-type testing roster is not silently multiplied into a production catalog.
- **Spellcrafting and progression:** elemental identity does not prescribe recipes or classes. Freeform combinations remain compatible with direct three-choice level-up modifications, one starting wand, cast/version attribution, local event rules, and pending attachment cancellation. Optional narrative unlocks do not establish actual gates. Wand unlock rewards remain provisional; domain resource uses and ecological simulation remain open.
- **Narrative status:** the barrier's dependence on prosperity and its deterioration are confirmed story facts. Dynamic consequences, mixed-domain summoning, and detailed customization remain unconfirmed. Council sequence, act structure, meeting triggers, personalities, exact ecologies, external faction, and ecological damage mechanics remain open or proposed. No authored story progression has been silently turned into a population simulator or fixed domain order.
- **Organization and duplication:** Narrative and domains is authoritative for world, characters, and story beats; affected gameplay pages link to it and state only their integration constraints. Updated the unconfirmed wand-structure log to retain the paused discussion. Historical audit 1 remains a dated-by-commit record rather than current rules.
- **Scope and presentation:** council scenes reuse a location and portrait/dialogue assets; short animation versus illustrated presentation remains open. No exploration, base-building, economy, additional management systems, engine, platform, or finished art style was added by inference.
- **Substantive conflicts:** none identified requiring approval. Integration questions are explicitly open: summoning/formation fiction, resource use, ecological progression, access conditions, and later hostile encounters. The narrative update changes the formerly provisional premise; unrelated confirmed gameplay rules were preserved.
