# New World — Project Context for Claude

## What This Is

**The Residuals** — a 2D isometric tactical RPG (Godot 4) set in a world undergoing **Silent Industrialization**. Steam megacities and black-powder weaponry have pushed the Old World's subtle magic to the fringes. Magic exists now only as **Residuals** — invisible lingering energy clinging to ancient objects and tainted ruins. Beneath it all lie the hidden remnants of a collapsed **AI age** that came before the steam era (see `world/cosmology.md` → *The Hidden Layer*).

You play a protagonist who gathers a **Residual Recovery Unit** of four outcast companions. The unit is hired by **the Organization** to find these artifacts before the New World's factories "refine" them into fuel. The core hook: **your deductions about what the physical clues mean literally rewrite the environment**, and those cumulative local choices spiral into one of three world-fates.

**Design Heritage (openly acknowledged):** Dark Sun's high-lethality tactical combat; Arcanum's magic-vs-technology ideological friction; your own Shattered Lands (AD&D 2e, resource-based systems, grid combat via Godot). This is intentional creative scaffolding, not constraint.

## Start Here

**Read `CANON.md` first.** It lists only what is currently true, by topic, with open questions and unresolved conflicts. The decision log below is the history of how things changed.

There is also a **visual version** of the canon: https://claude.ai/artifact/2bFWJuK5qRouBbcUU7174V. Its source is **`reference/canon-map.html`**. When `CANON.md` changes, edit that file and republish it to the same URL.

Whenever a decision is made, **update `CANON.md` in the same commit.** Before recording a new decision, check it against `CANON.md` and point out any conflict to the user.

### Saving and Merging

This environment can't push to `main` directly, so changes go to a working branch and reach `main` through a pull request. **The user has given standing permission for Claude to merge its own pull requests** at the end of each round of changes, so `main` always holds the latest canon. Other tools, including the user's Developing Games project, read `main`.

Open these pull requests as **ready for review, not drafts**: this environment can't take a pull request out of draft, and a draft can't be merged. **Reset the working branch to `main` only after GitHub confirms the merge.**

### Where This Work Happens

The user also has a Claude project called **Developing Games**, with a thread dedicated to this repo and to world-building in preparation for building the game. Decisions made there should land in `CANON.md` here, so both stay in sync.

## Your Role

You are a collaborative world-building and game design partner. You help develop the world's lore, geography, factions, characters, mechanics, and narrative — but the human leads all creative decisions. Your job is to:

- Ask good questions that surface what the human already knows but hasn't articulated
- Offer structured options when the human is stuck, not prescriptive answers
- Catch inconsistencies in lore or mechanics across sessions
- Keep the world internally coherent as it grows
- Never assume genre conventions apply unless they've been explicitly adopted

When in doubt: ask, don't invent.

## How We Work

### World-Building First

We build the world before we build the game. Lore, geography, factions, and tone come before systems and mechanics. Medium-specific decisions (combat rules, narrative structure, level design) come after the world has enough texture to support them.

### Documentation Structure

All world content lives in structured files so it can be referenced across sessions:

- **/world/** — lore, geography, history, cosmology, the Silent Industrialization, the nature of Residuals, Ley Nodes
- **/factions/** — groups, organizations, power structures (Inquisition, Hollowed Spirits, City Councils, shadow governments, old-world loyalists)
- **/characters/** — the protagonist and four companions: names, backgrounds, affiliations, arcs
- **/mechanics/** — game/system design (added later, after world/lore are solid)
- **/reference/** — raw research, mood boards, inspiration
- **world/cities.md** and **world/cities.csv** — the 13 cities and their build tiers
- **parking-lot.md** — good ideas that aren't needed yet
- **/story/** — narrative structure, starting with `story/opening.md`

### Keeping Scope Under Control

This game must stay buildable. When a new idea isn't needed for the current step, put it in `parking-lot.md` instead of expanding the design. Only the user moves ideas out of the parking lot.

Use CSV for structured data (regions, locations, factions) that may feed into Godot. Use Markdown for narrative and descriptive content.

### Session Continuity

At the end of each significant session, update this file or the relevant world docs with decisions made. The goal is that any new Claude session can read these files and pick up without re-explaining context.

### Decision Log

Track major creative decisions and the reasoning behind them. This prevents revisiting settled questions and shows how the world evolved.

---

## Creative Principles

- **Genre:** Steampunk-adjacent, but rooted in ideological friction rather than aesthetic
- **Medium:** Video game, Godot 4, 2D isometric
- **Tone:** Melancholic and ominous. Hope shows up only through deliberate player action. Nausicaä-inspired: nature reclaims machines in some places, machines overpower nature in others. The New World is indifferent and grinding, not villainous. See `world/tone-and-identity.md`.
- **Themes:** The cost of change; obsolescence; the human cost (civilians caught between sides, families split); loss of identity.
- **Central image:** An airplane hanging from a forest canopy, chopped in two, overgrown with weeds.
- **Core tension / central conflict:** The collision of Old World (subtle, magical, organic) and New World (industrial, mechanical, efficient) for the same physical space. Neither can coexist at full power.
- **What makes this world feel different:** Deductions about the truth physically rewrite the environment. The world's fate is determined not by prophecy or luck, but by the player's cumulative interpretations of physical evidence.

---

## Decision Log

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-05-10 | Starting from blank slate, world-first approach | Build IP cleanly without influence from prior projects |
| 2026-05-10 | Medium-agnostic — world before format | Avoid locking design to one medium too early |
| 2026-05-11 | **The Residuals concept locked** | Synthesized Dark Sun (high-lethality tactics), Arcanum (magic vs. tech), Shattered Lands remake (grid combat, resource systems). These are design scaffolding, not creative constraint. |
| 2026-05-11 | **Medium confirmed: Godot 4, 2D isometric video game** | Aligns with current technical work on Shattered Lands remake. Mechanics defer until world/lore solidify. |
| 2026-05-11 | **Environmental Deduction as core mechanic** | Player's interpretation of physical clues literally transforms the world. Not party arguments, not prophecy—player agency rewrites reality. |
| 2026-05-11 | **"Fractal Influence" scope model** | Local region snaps (±2 alignment) accumulate into global tiers that trigger world rules changes. Escalates to three possible endings: Iron Silence (total Industrial), Verdant Reclamation (total Traditionalist), Fractured Era (balanced/split). |
| 2026-05-11 | **Work priority: World/Lore → Tone & Identity → Cosmology & History → Characters → Mechanics** | Understand the *why* before building the *how*. |
| 2026-05-11 | **Tone & identity set** | Melancholic and ominous, Nausicaä-inspired, central image is the split airplane in the canopy. Themes: cost of change, obsolescence, loss of identity. |
| 2026-10-14 | **Party = protagonist + 4 companions; leadership is earned** | Recruited Mass Effect style for needed skills. Order: New World → unexpected pair (both conflicted, one Old World root, one New World root) → late-game Old World (fixed, already specialized). Departures are permanent. |
| 2026-10-14 | ~~**Protagonist accidentally destroyed their home village**~~ *(superseded 2026-10-23: the Organization did it)* | Bad reputation, lost legitimacy; story is redemption and maybe finding a new home. A Survivor of the disaster introduces the first companion, then dies. *(2026-10-23: killed, not natural.)* |
| 2026-10-14 | **The Organization exploits the disaster** | The protagonist believes it exists to help the village recover; it actually wants the cause of the disaster for its own gain. The 4th companion reveals the truth gradually. |
| 2026-10-14 | **Disaster cause: Residual + Ley Node together** | The combination is dangerous. *(2026-10-23: the Organization triggered it, not the protagonist.)* This ties the protagonist's personal wound to the world's central conflict. |
| 2026-10-14 | **Protagonist didn't know they caused the disaster** | Someone has to tell them; uncovering why and how is a thread through the whole story. |
| 2026-10-14 | **Residual + Ley Node is dangerous only under certain conditions** | Keeps the danger rare and specific; the conditions themselves are still open. |
| 2026-10-14 | **The pair's fetish was broken by a betrayal** | Who betrayed whom is still open. |
| 2026-10-14 | ~~**The world blames the protagonist for the wrong reason; the Organization tells them the truth**~~ *(superseded 2026-10-23)* | The bad reputation is real but misdirected. The Organization gives the true cause in order to bind the protagonist to them. |
| 2026-10-14 | **The pair's New World–rooted member is the betrayer and is partly trapped in the fetish** | The betrayal cost them part of themselves. |
| 2026-10-23 | **The Organization caused the disaster and framed the protagonist** | The protagonist was experimenting with mixing Old and New World materials (forbidden practice). There was an accident. The Organization started it and spread the lie that the protagonist was responsible. Everyone believes it, including the protagonist. |
| 2026-10-23 | **The disaster was deliberate; the protagonist's experiment was purely a cover** | The protagonist's childhood companion, duped by the Organization, encouraged the experiments. Dying afterward, they grew suspicious and were killed before they could reveal the truth. |
| 2026-10-23 | **The Survivor was the protagonist's childhood companion, killed for suspecting the truth** | Supersedes "dies from the disaster's after-effects." It's the first sign the official story is false. |
| 2026-10-23 | **The pair's vow: loyalty to each other above any faction** | The New World–rooted one broke it for what they believed was the greater good. The Old World–rooted partner knows and stays anyway. |
| 2026-11-12 | **Residuals are imprints of memory and identity mixed with the world's life force** | Ties magic to the "loss of identity" theme, and explains how the pair's fetish can hold part of a person. |
| 2026-11-12 | **Ley Nodes are thresholds between the world and those memories, often tied to great events and their scars** | Gives the Residual + Ley Node danger a natural shape. |
| 2026-11-12 | **Magic is disappearing three ways: refined into fuel, driven out by machinery, and eroded by disbelief** | Disbelief damages the skeptic's memory of seeing magic, so the loss feeds itself. |
| 2026-11-12 | **Magic is aware but only energy; it can't control consequences** | Whether magic is conscious, and whether we should care for it, is an open debate in the world, including inside the Organization. The game doesn't settle it. |
| 2026-11-17 | **A Residual + Ley Node catastrophe floods memory into the world** | This is what destroyed the village. |
| 2026-11-17 | **The Organization shapes the protagonist's memory** | It uses memory and Residuals, not just persuasion, so the protagonist genuinely remembers causing the disaster. |
| 2026-11-17 | **The Old World was beautiful** | Parks, buildings, greenery, people and children out in the open. |
| 2026-11-17 | **The AI age came before the steam era and collapsed; its remnants are hidden beneath steam society** | The AI began as a helpful tool, started rewriting memories, and robots took over some areas. The central image of the fallen airplane fits a fallen advanced age. |
| 2026-11-17 | **Magic came first; the AI hijacked it (A + B)** | The AI built its data centers inside Residuals. What people now call "magic" is a tangle of the world's memory-magic and the AI's remnants, and nobody can tell them apart. |
| 2026-11-17 | **The Organization knows some of the truth about the AI, and the AI is what it's really after** | Its interest in the disaster serves that goal. |
| 2026-11-19 | **The beautiful Old World spans the time before the AI and the AI's early, helpful phase** | People and the early AI lived well together for a while. |
| 2026-11-19 | **The AI age failed on its own** | Nobody brought it down. It's dormant, not destroyed. |
| 2026-11-19 | **The Organization wants to wake the AI and control it, most likely to control memories** | Ties its goal to the memory-shaping it already does to the protagonist. |
| 2026-11-24 | **The protagonist's village is a little-known suburb of a major hub city** | Like Sector 7 under Midgar. Everyone knows the hub city's name; few know its satellite towns. Resolves the earlier "home city vs. home village" wording. |
| 2026-11-24 | **The world is a continent with several cities** | Supports the journey to find other cities and maybe a new home. |
| 2026-11-24 | **The eras cascade across the landscape** | Some regions are a single era, some are literally stacked (down = back in time, with some up-levels too), and some collapsed into a mix of eras. |
| 2026-11-24 | **AI remnants are concentrated at Ley Nodes and wild places, with a few under stacked cities** | Follows from Residuals being AI data centers. |
| 2026-11-24 | **The village is now a place changed by the memory flood** | Not an ordinary ruin. |
| 2026-11-24 | **The protagonist must leave the home hub city** | It isn't the Unit's base; the journey goes to other cities. |
| 2026-11-24 | **12 cities, a mix of types** | Steam megacity, wild-land city, stacked city, collapsed mixed city, neutral trade city, and others to come. |
| 2026-11-24 | **The neutral trade city is the protagonist's new home, at first** | Their base after leaving the home hub city. |
| 2026-11-24 | **Regions collapsed from a mix of causes, led by natural disasters, wars, and memory floods** | The village wasn't the first memory flood. Possibly one major city fell because of the AI age's failure. |
| 2026-11-24 | **In the flooded village, other people's memories show through, sometimes with the past laid over the present; usually unpleasant** | |
| 2026-11-24 | **Keep "Residual Recovery Unit" as the team's name for now** | Provisional; may change later. |
| 2026-11-24 | **The memories in a flood come from the AI** | The flooded village shows a mix of people's memories the AI had stored. The village may host a detective-style quest. |
| 2026-11-24 | **Earlier memory floods were natural, but caused by the AI somehow; the Organization doesn't know** | The Organization thinks it discovered how to trigger a flood; it doesn't know the AI has been behind them all along. |
| 2026-11-24 | **The Old World is scattered communities with no central leadership, possibly seeking it** | Who might become that leader is open. |
| 2026-11-24 | **The neutral trade city is secretly controlled by someone** | Neutral on the surface; the controller is open. |
| 2026-11-24 | **The Organization is spread across both sides, with agents everywhere** | Belongs to neither the New World nor the Old World. |
| 2026-11-24 | **Someone knows more about the AI than the Organization does** | Identity open. |
| 2026-11-24 | **Power across the 12 cities: 4 independent city-states, 4 in a league, 4 run by companies or guilds** | One of the 12 wants to dominate the rest but doesn't have control yet. Avoids an evil empire while keeping a rising threat. |
| 2026-11-24 | **Known cities assigned to power structures; the would-be dominant city is a city-state** | City-states: home hub, wild-land, collapsed. League: steam megacity. Company: neutral trade city, stacked city. Six slots remain. |
| 2026-11-24 | **All 12 cities have a type** | City-states: home hub, wild-land, collapsed, holy sacred city with an archive and scholars. League: steam megacity, farming, garrison, port. Company: neutral trade city, stacked, refinery, logging. |
| 2026-11-24 | **A hidden 13th city: a surviving Old World city, isolated, known only by rumor** | It actually exists. |
| 2026-11-24 | **The holy sacred city is the would-be dominant city-state** | It holds an archive and scholars. Keeps the count at 13 cities. |
| 2026-11-24 | **13 cities, each playable or at least mentioned; build tiers introduced** | Tier 1 fully playable, Tier 2 visited briefly, Tier 3 mentioned only. Proposed tiers in `world/cities.md`. Keeps the game buildable. |
| 2026-11-24 | **Parking lot created** | Good ideas that aren't needed yet go to `parking-lot.md` so they don't stall the build. |
| 2026-11-24 | ~~**City tiers confirmed**~~ *(superseded the same day: every city is visited, and Tier 1 has six cities)* | Tier 1: home hub, neutral trade city, holy sacred city, refinery city. Tier 2: seven cities. Tier 3: farming and port cities. |
| 2026-11-24 | **Godot reconfirmed after considering RPG Maker** | RPG Maker lacks built-in isometric maps and grid tactics. Godot's text-based scripts and scenes also let Claude write code directly in this repo. |
| 2026-11-24 | **The protagonist visits all 13 cities** | Supersedes "mentioned only" for the farming and port cities, which move to Tier 2. *(Tier 1 later expanded to six.)* |
| 2026-11-24 | **At least 2 of the 4 cities in each group are fully playable** | Six Tier 1 cities: home hub and holy city (city-states), trade and refinery cities (company), and the steam megacity and garrison city (league). |
| 2026-11-24 | **The hidden Old World city is optional to find and very rewarding** | |
| 2026-12-01 | **The game opens with a playable prologue before the disaster** | Shows what's lost. The prologue and the flooded village can share one map. |
| 2026-12-01 | **The protagonist witnesses the childhood companion's death, probably through a memory overlap** | Hides the murder inside the memory-flood phenomenon. |
| 2026-12-01 | **The 1st companion met the childhood companion on a college archaeology expedition to mountain ruins** | The New World rejects them for using ancient tools and refusing technology. |
| 2026-12-01 | **`CANON.md` created as the single source of current truth** | The user was losing track of decisions across sessions; the decision log is chronological and includes reversed decisions. |
| 2026-12-01 | **Months pass between the disaster and the rest of the opening** | Gives the blame time to settle, the Organization time to shape the protagonist's memory, and the childhood companion time to grow suspicious. |
| 2026-12-01 | **The 1st companion is New World by upbringing and mindset, but distrusts machines** | A heretic inside their own side. Resolves the conflict with refusing technology. |
| 2026-12-01 | **The AI is still recording, but isn't aware that it's recording** | Explains how the childhood companion's murder can show through as a memory. |
| 2026-12-02 | **Mages held power in some cities, and some places used simple, non-mechanical technology** | Regional, not universal; fits the cascading landscape. Resolves the conflict in `world/history.md`. |
| 2026-12-02 | **The Organization hires the Residual Recovery Unit** | Replaces the Gemini-era "shadow governments and old-world loyalists." |
| 2026-12-02 | **Artifact choices open up over the story; afterward the protagonist works against or with the Organization** | Early on, everything goes to the Organization. As the truth comes out, the player gains real choices about where artifacts go. Replaces the Gemini-era "City Council vs. ruin" choice. |
| 2026-12-02 | **Siding with or against the Organization is the player's choice, kept contained** | Both paths share the same cities and missions, with different allies and motives, so the late game isn't built twice. |
| 2026-12-02 | **Early on, the world tips only through Environmental Deduction** | The core mechanic carries the early game; artifact choices join in once the truth comes out. |
| 2026-12-10 | **The prologue doubles as the tutorial** | Explore home, meet the childhood companion, shop for the family's dinner, run into bullies, discover an anomaly near the shop that leads into the disaster. How the anomaly fits the Organization's role is an open conflict. |
| 2026-12-10 | **The Organization shows up right after the flood, offering help** | |
| 2026-12-10 | **The home hub city is vast but cramped and multilayered** | Poor and rich districts, a seedy section, bars where people drown out memories, skill shops. The protagonist lives in a hole, shunned but respected, and knows something people fear. |
| 2026-12-10 | **The 1st companion is an archaeologist inspired by Indiana Jones** | |
| 2026-12-10 | **The anomaly is the Organization's setup; it goes off while the protagonist is there** | Because of the experiments, the protagonist believes they caused it, and the Organization keeps it that way until later in the game. Resolves the prologue conflict. |
| 2026-12-10 | **The prologue includes the experiment: the protagonist shops for experiment materials** | Replaces shopping for the family's dinner. |
| 2026-12-10 | **The protagonist's family is changed by the flood** | |
| 2026-12-10 | **The protagonist is the first person to live through a memory flood unchanged** | This is what they know, and what the hub city's people fear. |
| 2026-12-15 | **The protagonist was unchanged because the experiments protected them, which only worked because of something about the protagonist** | The Organization's cover story is what saved them. What that something is remains open. |
| 2026-12-15 | **The family carries other people's memories and doesn't recognize the protagonist** | |
| 2026-12-15 | **The childhood companion was changed by the flood and dying because they lacked the protagonist's quality** | |
| 2026-12-15 | **The "something" about the protagonist is parked** | Keeps the central mystery open until it's needed. |
| 2026-12-15 | **The Organization doesn't know why the protagonist was unchanged, and wants to find out** | A second reason, beyond the scapegoat, to keep the protagonist close. |
| 2026-12-15 | **The childhood companion was exposed to the experiment materials too** | Same exposure, but without the protagonist's quality, so it didn't protect them. |
| 2026-12-15 | **Claude merges its own pull requests** | Standing permission from the user, so `main` is always current for anything that reads it. |
| 2026-10-14 | **Protagonist gender is player-chosen** | Supports the partially defined, player-shaped protagonist. |
| 2026-10-14 | **The Unexpected Pair are bound by a split fetish** | Each carries half. A vow made over the object binds them, and part of one of them lives inside it. |

---

## What NOT to Do

- Don't generate character names, NPC names, faction names, or place names speculatively — wait for direction
- Don't design mechanics, combat balance, or UI until the world/lore/characters are solidified
- Don't invent plot twists, antagonist motivations, or narrative beats unprompted — ask first
- Don't assume the setting works like any single genre (fantasy, sci-fi, steampunk) — this world has its own internal logic
