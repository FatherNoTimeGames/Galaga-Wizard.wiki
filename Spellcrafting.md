# Spellcrafting

## Confirmed

### Event-based composition

Event-based composition is the selected spell design direction. Spell behavior is built through reusable effects and modifiers responding to events, supporting emergent combinations rather than individually authored spells for every combination.

This is a gameplay composition model, not a choice of engine, framework, or implementation architecture. The composition contract below establishes responsibilities and resolution principles; detailed tie rules, compatibility, and numerical limits remain open.

Spellcrafting is a primary source of the game's depth and appeal. The system must support meaningful combinations while remaining understandable, maintainable, and bounded in execution.

### Player workflow

[Player interaction](Player-Interaction-and-Discovery) establishes one starting wand, automatic upward basic casting, and direct structural spell modifications selected from three level-up options. Event-based composition must support that workflow without requiring a manual component editor during a run. Pre-run hub crafting is being considered separately.

### Hub setup and accumulated upgrades

[Player interaction](Player-Interaction-and-Discovery) defines hub configuration as the starting setup, run upgrades that accumulate across waves, and an end-of-run reset back to that setup. Combat upgrades do not occupy exclusive behavior slots or have an arbitrary maximum rank. Compatibility, effect scope, stacking, and finite execution still apply. Exact hub slots and the shared upgrade pool remain proposals in the log below.

### Narrative and elemental freedom

The [four primary domains](Narrative-and-Domains) provide different targets and materials, not restrictive elemental classes or predetermined recipes. Narrative progression may introduce advanced behaviors, but no specific story-gated unlock is approved. Preserve freeform event-based combinations within the agreed direct level-up workflow.

### World interactions

Effects operate through the shared [properties and interaction rules](Properties-and-Interactions). Applicable bodies and equipment can participate. A status effect can be a payload; attachment does not inherently exclude corrosion or other statuses.

### Composition responsibilities

| Part | Responsibility |
| --- | --- |
| Delivery | Reaches a location or target, such as a projectile, beam, or burst |
| Modifier | Changes a specified behavior, such as piercing a projectile or attaching a payload |
| Event | Reports an occurrence, such as impact, elapsed timer, or equipment break |
| Condition | Tests whether an event qualifies |
| Action | Responds, such as applying corrosion, exerting force, discharging electricity, or creating another delivery |

Rules connect these parts: when an event occurs, eligible conditions allow actions to execute. These are design responsibilities, not a fixed implementation schema or approved content catalog.

### Scope and event meanings

Upgrades explicitly identify what they modify. Modifications do not silently apply to every descendant. Events are local by default: an impact rule refers to the specified delivery, rather than every impact in the battlefield. Broader event listening requires an explicit capability.

Impact, attachment, damage, equipment break, and death are distinct events. Applying a status does not fabricate a projectile impact. A status can retain source attribution for later effects.

For equipment-break activation, “this spell” initially means one cast and its descendants. A broader capability listening across casts or to any equipment break must be explicit.

### Source identity and attribution

- **Cast:** one automatic firing activation.
- **Descendants:** deliveries, attachments, statuses, and secondary actions originating from that cast; each retains the cast and spell version.
- **Spell version:** the wand composition when the cast was created. Level-up changes apply to future casts, not existing projectiles, attachments, or statuses.

The action that actually destroys equipment receives break attribution. Earlier contributors retain their damage attribution but do not each receive a duplicate break event. Simultaneous damage requires stable ordering; the exact tie rule remains open.

### Resolution principles

Identify the object hit, resolve immediate effects, finalize resulting state changes and destruction, then process resulting events in stable order. Detailed phases and simultaneous-action tie rules remain open. The worked baseline below resolves direct damage and destruction before attempting attachment; an impact event can retain context without providing a living host for subsequent attachment.

Repetition requires a lifetime or activation count; branching requires explicit limits. Secondary effects cannot automatically restart their entire ancestry. Limits must be predictable rules rather than behavior silently changing under simulation load. Exact budgets and failure behavior remain open.

Attached delays and intervals follow the existing offscreen timed-effect pause policy, without accumulating missed activations. Attachment lifetime follows the host-survival rule below.

### Attachment lifetime

An attachment requires a surviving host. If the impact destroys the target, no attachment is created. If the host is destroyed during a pending delay, that payload is cancelled without activating, transferring to the body, or dropping at the former host position.

Host destruction is not implicitly another activation trigger. A spell needs explicit destruction-trigger behavior to activate a payload on that event. This replaces the earlier unapproved suggestion to activate every pending payload on host destruction.

### Player understanding

Upgrade inspection must explain changes to the player's spell before selection. Combat feedback must connect activations to outcomes. Explaining the player's own upgrade does not automatically reveal undiscovered enemy properties or world interaction results.

## Open

- Exact modifier binding, event vocabulary, ordering phases, and simultaneous-action tie rules.
- Attachment eligibility, placement, duration, and interaction with explicit destruction-trigger capabilities beyond the host-survival rule.
- Status payloads, interval activation, branching, multistage effects, their costs, and numerical limits.
- Detailed inheritance across splitting and branching; active repeating-payload behavior when its host is destroyed.
- Concrete player-facing descriptions and feedback.
- Validation rules for rejecting or bounding recursive event combinations.

The earlier single-activation restriction is not an approved ceiling. Attachment lifetime, delay timing, and the worked baseline below are agreed. Other attachment details and full corrosion/conduction/force packages remain open; additional illustrative spells are not an approved content catalog.

## Discussion log: unconfirmed proposals

Requested record of discussed possibilities, not approved mechanics or a production checklist. Confirmed rules above and the agreed worked baseline below take precedence. Resume design with overall wand structure before resolving these details.

| Topic | Discussed proposal | Still unresolved |
| --- | --- | --- |
| Wand structure | Working vocabulary: firing mode, shot pattern, projectile behavior, payload, and event rules. Firing modes would be distinct single, double-tap, burst, rapid-fire, or artillery behaviors | Category definitions, mode composition, pattern compatibility, and whether a whole burst is one cast remain unconfirmed; one-active-per-category during combat was not adopted |
| Hub crafting | Use the same mechanic-changing upgrades available during runs, with one upgrade per generic behavior slot and no slot restriction by behavior category | Hub crafting model, number of slots, duplicate choices, binding/order, compatibility, acquisition, and relation to wand identity remain proposals |
| Wand tiers | The user originally considered tiers primarily affecting base damage | No tier system, stat progression, crafting currency, or unlock economy is approved |
| Repetition | Repeat an action at intervals for a finite lifetime or count | Concrete repetition behavior, resource costs, and limits; finite bounds are already a confirmed requirement |
| Repeating host destruction | Stop future activations but allow already-created independent effects to finish | Active emitter cleanup and what counts as independent; pending delayed attachments already cancel on host destruction |
| Branching | Create child deliveries with explicit inheritance and finite depth | What children inherit, whether and how branching repeats, counts and budgets; scope must already be explicit |
| Corrosion | Timed damage to applicable objects; reapplication refreshes duration instead of unlimited stacking | Stacking, ownership when refreshed by another cast, duration, and damage rules |
| Conduction | Spread between nearby conductive objects; each object affected at most once per discharge, with a transfer limit | Contact versus proximity versus links, eligibility, range, ordering, and transfer limits |
| Force | Directional impulse; hitting attached gear can move its bearer | Direction, resistance, equipment coupling, and displacement limits |
| Formation recovery | Displaced survivors return to their assigned positions | Recovery timing and behavior; destruction gaps already persist by default |
| First shield material | Conductive and corrodible | Actual material properties and interaction outcomes |
| Area payloads | Delayed corrosion bursts, electrical discharges, force bursts | Area coverage, target selection, shield obstruction, and action ordering |
| Worked combinations beyond the agreed example | Repeating attached electrical emitter; corrosion-caused break activating force | Upgrade availability and detailed behavior; illustrative examples are not approved spells |
| Spell resources and safeguards | Explicit lifetimes, activation counts, branching limits, and bounded execution | Resource model, numerical limits, and behavior when a permitted spell reaches a limit |

Do not revive superseded suggestions as open alternatives without explicitly proposing a change: single-activation-only is not an approved system ceiling; pending attachments do not automatically activate when their host breaks.

## Testing baseline: delayed corrosion against a shield

Example spell: an upward projectile attaches a pending payload to the object hit. After a short delay, the payload applies corrosion to its host if applicable. This is a single-target example; it does not establish area burst behavior, corrosion stacking, or numerical balance.

| Situation | Resolution |
| --- | --- |
| Impact on shield; shield survives direct damage | Shield absorbs the projectile; the payload attaches to the shield |
| Delay expires with a surviving, applicable host | Apply corrosion to the shield, not automatically to the bearer |
| Corrosion is inapplicable | Activation produces no corrosion status; earlier direct impact damage still occurred |
| Impact destroys shield | Shield breaks and projectile remains absorbed; no attachment is created and no excess direct impact damage transfers to the body in this base case |
| Another action destroys shield during delay | Pending payload is cancelled under the attachment lifetime rule |
| Enemy travels offscreen | Delay, or the active corrosion duration and damage ticks, pauses and resumes onscreen without catch-up |
| Corrosion destroys shield | Protection ends permanently; break attribution belongs to the corrosion's originating cast |
| Later shot hits exposed body | Resolve against the body's properties; destroyed equipment no longer protects it |

Sequence: identify the object hit → resolve direct damage → finalize destruction → attach only to a surviving host → advance delay while onscreen → apply applicable corrosion → retain origin through later damage and destruction.

## Dependencies

[Formation behavior](Formation-Behavior) establishes shield absorption, effect application to the object hit, retained enemy/equipment damage, and paused timed effects during offscreen return travel. Composition rules must preserve those decisions. The shield-breaking impact in the worked baseline is consumed without direct damage overflow. Shield bypass, area effects, explicit destruction-trigger upgrades, and simultaneous-event tie rules remain open.
