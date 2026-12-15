# Canon: What's True Right Now

**This is the single place to check before making a new decision.** It lists only what is currently true, organized by topic. It leaves out the history of how decisions changed; that's in the decision log in `CLAUDE.md`.

- ✅ = locked
- ❓ = open question
- ⚠️ = unresolved conflict (two things that don't fit yet)
- 🅿️ = parked (see `parking-lot.md`)

Details for each topic live in the linked files.

---

## 1. The Game

- ✅ **The Residuals**, a 2D isometric tactical RPG built in **Godot 4**
- ✅ Tone: **melancholic and ominous**; hope only through deliberate player action. Nausicaä-inspired.
- ✅ Themes: the cost of change, obsolescence, the human cost, **loss of identity**
- ✅ Central image: **an airplane hanging from a forest canopy, chopped in two, overgrown**
- ✅ Core mechanic: **Environmental Deduction**: what the player concludes about physical clues rewrites the environment
- ✅ Local regions tip toward Old or New World, and the totals lead to **three endings**: Iron Silence (total New World), Verdant Reclamation (total Old World), Fractured Era (split)
- 🅿️ Detailed mechanics (deduction board, durability, numbers) wait until the world is done

→ `world/tone-and-identity.md`

---

## 2. How the World Works (Cosmology)

- ✅ **Residuals** are imprints of **memory and identity** mixed with the **world's life force**, held in physical objects
- ✅ **Ley Nodes** are **thresholds** between the world and those memories, often at the scars of great events
- ✅ **Residual + Ley Node** can be catastrophic, but only **under certain conditions**. The result is a **memory flood**: stored memory pours into the world.
- ✅ Flood memories **come from the AI**
- ✅ Earlier memory floods happened **naturally, but the AI caused them somehow**. The Organization doesn't know this.
- ✅ Magic is disappearing three ways: **refined into fuel**, **driven out by machinery**, and **eroded by disbelief** (skeptics' memories of seeing magic get damaged)
- ✅ Magic is **aware but only energy**; it can't control consequences. Whether it's conscious, and whether we should care for it, is a **debate the game never settles**.
- ❓ What exactly are the dangerous conditions?
- ❓ Is casting a spell consuming someone's memory?

→ `world/cosmology.md`

---

## 3. The Hidden AI Layer

- ✅ An **AI age came before the steam era** and **failed on its own**. It's **dormant, not destroyed**.
- ✅ It began as a helpful tool, then **rewrote people's memories**, and **robots took over some areas**
- ✅ **Magic came first; the AI hijacked it**, building its **data centers inside Residuals**. Today's "magic" is a tangle of both, and nobody can tell them apart.
- ✅ Its remnants are **hidden beneath steam society**. Almost no one knows.
- ✅ **The AI is still recording** what happens now, but it is **not aware that it's recording**
- ❓ Why did it fail? Are any robots still around?

→ `world/cosmology.md` → *The Hidden Layer*

---

## 4. History

1. ✅ **The beautiful Old World**: parks, buildings, greenery, people and children out in the open
2. ✅ **The AI arrives** as a helpful tool, and the Old World's beauty continues through this early phase
3. ✅ The AI **rewrites memories**; **robots take over** some areas; it builds **data centers inside Residuals**
4. ✅ The AI age **collapses on its own** and goes dormant
5. ✅ **The steam era** rises on top, forgetting what came before
6. ✅ **Now:** the steam-era New World pushes the Old World to the margins

- 🅿️ What "Silent Industrialization" refers to: the AI age, the steam era, or the whole arc
- ✅ **Regional variety:** in some cities mages held power, and some places used simple, non-mechanical technology. These are local, not universal.

→ `world/history.md`

---

## 5. Geography

- ✅ **A continent with 13 cities**: 12 known, plus a hidden Old World city
- ✅ The eras **cascade**: some regions are a single era, some are **stacked** (going down = going back in time), and some **collapsed** into a mix
- ✅ Collapses were caused mainly by **natural disasters, wars, and memory floods**
- ✅ AI remnants are concentrated at **Ley Nodes and wild places**, with a few **under stacked cities**
- 🅿️ A city that collapsed because of the AI's failure (possible)

### The 13 Cities

| City | Group | Tier |
|------|-------|------|
| Protagonist's home hub city (vast but cramped, multilayered; the protagonist lives in a hole and is shunned but respected) | City-state | 1 |
| Holy sacred city (archive and scholars; **wants to dominate**) | City-state | 1 |
| Wild-land city | City-state | 2 |
| Collapsed city | City-state | 2 |
| Steam megacity | League | 1 |
| Garrison city | League | 1 |
| Farming city | League | 2 |
| Port city | League | 2 |
| Neutral trade city (**secretly controlled**; protagonist's first new home) | Company | 1 |
| Refinery city | Company | 1 |
| Stacked city | Company | 2 |
| Logging city | Company | 2 |
| Hidden Old World city (**optional**, very rewarding) | City-state (presumed) | 2 |

- ✅ Tier 1 = fully playable (2 per group). Tier 2 = visited briefly. **The protagonist visits every city.**

→ `world/geography.md`, `world/cities.md`, `world/cities.csv`

---

## 6. Factions

- ✅ **City-states** govern themselves; the **league** shares a council; **company cities** are run by companies stronger than any government
- ✅ **The holy sacred city wants to dominate** the continent but doesn't have control yet
- ✅ **The Old World** is **scattered communities with no leader**, possibly looking for one
- ✅ **The neutral trade city** is secretly controlled by someone
- ✅ **Someone knows more about the AI than the Organization does**
- ❓ Who controls the trade city? Who knows more? Who might lead the Old World? (🅿️ all three)
- ❓ Iron-Clad Inquisition, Hollowed Spirits, City Councils: names from the Gemini session, not yet developed

→ `factions/00-overview.md`

### The Organization

- ✅ **Spread across both sides, with agents everywhere**
- ✅ **Deliberately caused the village's memory flood** and **framed the protagonist**
- ✅ **Duped the childhood companion** into encouraging the protagonist's experiments, which were purely a cover
- ✅ **Shapes the protagonist's memory** so they genuinely remember causing the disaster
- ✅ **Kills to protect the lie**
- ✅ **Doesn't know why the protagonist survived unchanged, and wants to find out**
- ✅ Knows **some** of the truth about the AI. **Wants to wake it and control it, most likely to control memories.**
- ✅ Presents itself as **helping the village recover**; the protagonist trusts it
- ✅ The **4th companion** reveals the truth about it **gradually**
- ❓ Why this village? Name? How did it dupe the childhood companion?

→ `factions/the-organization.md`

---

## 7. Characters

- ✅ **1 protagonist + 4 companions.** Leadership is **earned** by recruiting (Mass Effect style). Everyone starts general and specializes. Departures are **permanent and painful**.
- ✅ Team name **"Residual Recovery Unit"** (provisional)
- ✅ **The Organization hires the Unit**
- ✅ **Who gets the artifacts changes over the story.** Early on, everything goes to the Organization. As the truth comes out, the player gains real choices about where artifacts go.
- ✅ **After the truth comes out, the protagonist ends up either working against the Organization or working with it.**
- ✅ **Siding with or against the Organization is the player's choice, but contained:** both paths go through the same cities and missions, with different allies and motives, not two separate storylines.
- ✅ **Early on, the world tips only through Environmental Deduction**, meaning how the player interprets each site. Artifact choices add to that once the truth starts coming out.

### The Protagonist

- ✅ **Gender chosen by the player**; background partially defined
- ✅ Village was a **little-known suburb** of the home hub city (like Sector 7 under Midgar)
- ✅ Was **experimenting with mixing Old and New World materials** (forbidden)
- ✅ **Believes they caused the disaster. They didn't.** The Organization did, and shaped their memory.
- ✅ **The first person to live through a memory flood unchanged**, protected by the experiments plus something about who they are. Their family was changed and doesn't recognize them.
- ✅ Bad reputation; **must leave the home hub city**; the **neutral trade city** becomes their first new home

### The Childhood Companion (the "Survivor")

- ✅ **Duped by the Organization** into encouraging the experiments
- ✅ Survived the flood but was **dying**, grew **suspicious**, introduced the protagonist to the 1st companion, and was **killed** before revealing the truth
- ✅ The protagonist **witnesses the death, probably through a memory overlap**
- ✅ Met the 1st companion on a **college archaeology expedition** to mountain ruins

### The Companions

| # | Ideology | What's locked |
|---|----------|---------------|
| 1st | New World | **An archaeologist, inspired by Indiana Jones.** Met the childhood companion on the archaeology expedition. **New World by upbringing and mindset** (educated, scientific, believes in discovery and reason), but **distrusts machines**, uses ancient tools, and refuses technology. The New World sees them as a **heretic among its own**. |
| 2nd | Conflicted, Old World roots | Carries half of a split **fetish**. Knows about the betrayal and **stays anyway**. |
| 3rd | Conflicted, New World roots | Carries the other half. **Broke their shared vow** (loyalty above any faction) for what they believed was a **greater good**, and **part of them is trapped inside the fetish**. |
| 4th | Old World, firm | Joins **late**, already specialized. **Knows what the Organization really is** and reveals it gradually. |

- 🅿️ The "greater good" the 3rd companion chose

→ `characters/00-overview.md`

---

## 8. The Opening

1. ✅ **Playable prologue** in the village before the disaster (same map as the flooded village). It doubles as the tutorial: explore home, meet the childhood companion, shop for materials for the forbidden experiment, run into bullies, and discover an anomaly near the shop that leads into the disaster.
2. ✅ The Organization triggers the **memory flood**
3. ✅ The Organization **shows up right after the flood, offering help.** **Months pass.**, the childhood companion introduces the 1st companion and is killed
4. ✅ The protagonist **leaves the home hub city**

- ✅ **Months** pass between the disaster and the rest of the opening
- ✅ **The anomaly is the Organization's setup**, a Residual planted near a Ley Node, and it goes off while the protagonist is there. Because of the experiments, the protagonist believes they caused it, and the Organization keeps it that way until later in the game.
- ✅ **The protagonist's family is changed by the flood**
- ✅ **The protagonist is the first person to live through a memory flood unchanged.** What they saw is what the hub city's people fear.
- ✅ **The protagonist was unchanged because the experiments protected them**, and that only worked because of **something about the protagonist themselves**
- ✅ **The family carries other people's memories and doesn't recognize the protagonist**
- ✅ **The childhood companion was changed too**, and was dying because they lacked the protagonist's quality
- ✅ **The childhood companion was exposed to the experiment materials too**, but lacked the protagonist's quality
- ✅ **The Organization doesn't know why the protagonist was unchanged, and wants to find out**
- 🅿️ What the "something" about the protagonist is

→ `story/opening.md`

---

## Unresolved Conflicts

None right now.
