# Spellcrafting

## Confirmed

### Event-based composition

Event-based composition is the selected spell design direction. Spell behavior is built through reusable effects and modifiers responding to events, supporting emergent combinations rather than individually authored spells for every combination.

This is a gameplay composition model, not a choice of engine, framework, or implementation architecture. Exact event ordering, component categories, compatibility rules, and limits remain open.

Spellcrafting is a primary source of the game's depth and appeal. The system must support meaningful combinations while remaining understandable, maintainable, and bounded in execution.

### Player workflow

[Player interaction](Player-Interaction-and-Discovery) establishes one starting wand, automatic upward basic casting, and direct structural spell modifications selected from three level-up options. Event-based composition must support that workflow without requiring a manual component editor.

### World interactions

Effects operate through the shared [properties and interaction rules](Properties-and-Interactions). Applicable bodies and equipment can participate. A status effect can be a payload; attachment does not inherently exclude corrosion or other statuses.

## Open

- Component responsibilities, scope, ownership, and how level-up choices modify an existing spell.
- Event vocabulary, resolution order, conditions, and compatibility.
- Attachment and delayed activation mechanics, including their treatment when the attached object is destroyed.
- Status payloads, interval activation, branching, multistage effects, and their costs and limits.
- Lifetime and inheritance across splitting, equipment destruction, target death, and offscreen travel.
- Player-facing descriptions and feedback explaining the resulting behavior.
- Safeguards against infinite activation loops and unbounded simulation work.

The earlier single-activation restriction was a proposal, not an approved ceiling on the system. Detailed attachment/delay and interaction packages remain unapproved.

## Dependencies

[Formation behavior](Formation-Behavior) establishes shield absorption, effect application to the object hit, retained enemy/equipment damage, and paused timed effects during offscreen return travel. Composition rules must preserve those decisions. Shield bypass, destruction triggers, overflow damage, and the fate of a pending attachment when its host breaks remain open.
