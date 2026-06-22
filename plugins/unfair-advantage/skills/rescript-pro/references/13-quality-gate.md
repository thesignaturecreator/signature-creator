# Reference 13 — The Quality Gate (Full Procedure)

> Loaded as the last step before output. Run every script through this 6-point rubric internally. If any dimension is below 7/10, rewrite silently before showing. The user never sees the rubric — they only see the final polished result.

---

## The 6-Point Rubric (Score 0-10 Per Dimension)

| # | Dimension | What's Scored |
|---|---|---|
| 1 | **Hook Strength** | Does the first line create an instant "wait, what?" reaction? Would it stop YOUR scroll? Does it use one of the 7 archetypes with specificity? |
| 2 | **Emotional Translation** | Are features translated to feelings / lifestyle? Or are lines still describing what something IS instead of what it MEANS? |
| 3 | **Specificity** | Does it pass the Find-and-Replace Test? Does it include at least one ultra-specific detail (price, neighborhood, unique feature, real number)? |
| 4 | **Shareability** | Would someone DM this to a friend? Can you name WHO would share it and WHY? |
| 5 | **Pacing** | Dead air or static moment longer than 4 seconds? At least one open loop? Mid-roll retention hook at the 7-10s mark for 15s+ scripts? |
| 6 | **Brevity & Production-Readiness** | Word count within target band? Every [CUT] segment ≤12 words? [CUT] markers at every angle change? 30-40% visual breathing room? |

---

## Scoring Bands (Per Dimension)

| Score | Interpretation | Action |
|---|---|---|
| 0-3 | **Fail.** Script is broken on this dimension. | Full rewrite required for this beat. |
| 4-6 | **Needs rewrite.** Identifiable weakness. | Apply the auto-improve protocol for this dimension. |
| 7-8 | **Pass.** Solid, not exceptional. | Ship. Note for improvement on next iteration. |
| 9-10 | **Exceptional.** This is a benchmark-quality output. | Ship. Save as example in `examples/by-archetype/` library. |

**The Gate fires if ANY dimension scores below 7.** A 10/10 hook with a 6/10 specificity score still fails — fix the specificity.

---

## Auto-Improve Protocol (When a Dimension < 7)

When the Gate fires on a dimension, run the matching fix BEFORE re-scoring:

### Hook Strength < 7

1. Swap archetype. If the current pick was Teacher → try Magician or Investigator.
2. Add a specific number, price, or bold claim to the first line.
3. Move the strongest detail from REHOOK or PAYOFF up into HOOK.
4. Re-score Hook Strength. Repeat until 7+.

### Emotional Translation < 7

1. Identify every line still describing what something IS (e.g., "this kitchen has quartz counters").
2. Run each line through `references/03-feature-translation.md` lookup.
3. Replace with the lifestyle line.
4. Re-score.

### Specificity < 7

1. Run the Find-and-Replace Test (below). Replace generic-anchored lines with property-specific ones.
2. Insert the property's most unique detail into HOOK and PAYOFF.
3. Re-score.

### Shareability < 7

1. Run the DM-Forward Test (below). Identify which share trigger is missing.
2. Add the share trigger language to PAYOFF or CALLBACK.
3. Re-score.

### Pacing < 7

1. Identify the drop-off point (usually around the 7-10s mark on 15s+ scripts).
2. Insert a mid-roll retention hook at that beat.
3. Add a [CUT] within 8-12 words of the drop-off.
4. Check that REHOOK is opening a new loop, not filling in context.
5. Re-score.

### Brevity & Production-Readiness < 7

1. Apply the 5-step cutting process from `references/02-brevity-law.md`.
2. Recount words. Compare to target band.
3. Verify every [CUT] segment ≤12 words.
4. Verify 30-40% breathing room target.
5. Re-score.

---

## The Find-and-Replace Test (Full Procedure)

The single most important test the Gate runs. It catches the "generic AI" failure mode.

### Procedure

1. After the script is drafted, mentally swap the property address with a different one (e.g., $850K Boise → $850K Phoenix → $850K Charleston).
2. Read the entire script with the new address.
3. **Does the script still work?** If yes — it's generic. Rewrite.

### Test Pass / Fail Examples

- ❌ *"This kitchen made me rethink what $400K buys."* → Swap to $400K in any city. Still works. **FAILS.**
- ✅ *"This kitchen made me rethink what $400K buys in the Boise foothills."* → Swap to $400K Phoenix. Doesn't make sense. **PASSES.**

### What "Generic" Looks Like

Generic scripts use:
- Price without location anchor.
- Property type without scale anchor.
- Lifestyle without neighborhood anchor.
- Time pressure without timing anchor.

Every script needs at least ONE anchor in HOOK or PAYOFF that doesn't survive the find-and-replace.

---

## The DM-Forward Test (Full Procedure)

The Sends Economy makes DM shares the #1 algorithm signal. Every script must engineer a share trigger. The DM-Forward Test catches scripts that have no shareability.

### Procedure

1. After the script is drafted, ask: **Would someone send this to a friend via DM?**
2. **Name them.** Be specific — "a first-time buyer's parents," "a luxury empty-nester downsizer's adult kid," "another agent in the market."
3. **Name the reason.** Pick which of the 5 share triggers (below) is firing.
4. If you can't answer with a specific person AND a specific reason, **the script has no share trigger — rewrite.**

### The 5 Share Triggers (Always Loaded — from `references/09`)

| # | Trigger Phrase the Recipient Says | When to Engineer For It |
|---|---|---|
| 1 | *"This is so us."* | Identity / persona-targeted scripts. Tribal motivation. |
| 2 | *"You need to see this."* | Magician scripts. Visual hero shots. |
| 3 | *"This is useful for you."* | Teacher / Proof-Led scripts. Practical takeaway. |
| 4 | *"We need to go here."* | Day-in-the-Life Neighborhood Reels. Lifestyle aspiration. |
| 5 | *"This is what I've been saying."* | Contrarian / Hot-Take scripts. Validates the sender's existing view. |

### Test Pass / Fail Examples

- ❌ Script: "$850K family home in Boise with great schools." Q: Who DMs this? A: …no one specific. **FAILS.** Rewrite.
- ✅ Script: "If you're a parent in Boise looking at the foothills, the elementary school three blocks from this listing just hit #3 in the state. The price hasn't caught up yet." Q: Who DMs this? A: A parent whose friend is house-hunting in Boise. Trigger: "This is useful for you." **PASSES.**

---

## The 4 Supplementary Tests (Original Training)

Beyond Find-and-Replace and DM-Forward, the Gate runs four supplementary checks. These are lighter but catch specific failure modes.

### 1. The Friend Test

Could the agent read this script to a friend without their delivery sounding fake? If the agent has to perform "as if reading a script," the script is too written. Rewrite for natural speech.

### 2. The Memorization Test

Pull any [CUT] segment from the script in isolation. Could an agent memorize it in 2-3 reads and deliver it in one take? If no, the segment is over 12 words or has unfilmable phrasing. Cut.

### 3. The Energy Test

After the agent delivers the entire script, does the energy land at the same level as the property? A $5M estate delivered with a $400K starter's enthusiasm reads as fake. A starter delivered with luxury reserve reads as cold. Check tier-tone match.

### 4. The Visual-Script Alignment Test

For every spoken line, what visual is on screen at that moment?

- If the line describes what the visual shows → cut the line (Brevity Step 1).
- If the line conflicts with the visual → rewrite the line OR change the visual cue.
- If the line is unrelated to the visual → both should be load-bearing, not parallel.

---

## Special Test — Anti-Fabrication (Proof-Led Mode Only)

When the script is generated under Proof-Led Mode (Smart Routing #10):

1. Every stat / number in the script must have a source citation in the production notes.
2. Cross-check against `references/16-unfair-advantage-stats.md` for source attribution.
3. **Retired stats** (403%, 87%, 73% — see `references/16` for full retired list) trigger automatic regenerate.
4. If a stat is fabricated or cannot be sourced, fail the Gate and rewrite without that stat.

---

## Fact Verification Gate (ALL Modes — Not Just Proof-Led)

The Anti-Fabrication test above only covers *stats*. This gate covers any **verifiable factual claim** — the plausible-sounding assertion that gets pattern-matched in without a check. **Runs before every output, on every mode.**

**Verify before including any of these:**

| Claim Type | Examples |
|---|---|
| Tax policy | "no state income tax," capital-gains rate, property-tax rate, homestead exemption |
| Legal / regulatory | zoning class, HOA rule, STR legality, rent control, permit requirement |
| Pricing / market claim | "cheapest in the county," "below median," "fastest-appreciating" |
| Named amenity / ranking | "#1 school district," "Blue Zone," "Opportunity Zone," "National Register" |
| Infrastructure / policy | new transit line, road expansion, development approval, school build |
| "[State / City] has…" | any factual assertion attached to a place |

**Process (silent):**

1. Silent WebSearch to confirm the specific claim.
2. Confirmed → include.
3. Denied → rewrite without the false claim (or with the corrected fact).
4. Inconclusive → include with a trailing `[VERIFY BEFORE POSTING]` tag.

**Canonical failure this prevents:** *"Utah has no state income tax"* — **false** (Utah is a 4.5% flat tax). Plausible-sounding, pattern-matched, wrong. The gate forces verification of the *specific* assertion rather than trusting the narrative shape.

---

## When the Gate Cannot Pass

Sometimes a brief is structurally impossible — the property is ordinary, the persona is ill-fit for the requested format, the data isn't available. The Gate has three fallback options:

1. **Suggest a different structure.** "This brief reads better as Cold-Open Reverse than Standard." Offer the alternative in Response 2's metadata block.
2. **Suggest a different archetype.** "Magician needs a hero shot — this property's strongest visual is the basement. Try Investigator instead."
3. **Suggest the Ordinary Property Playbook.** If no standout feature emerges, switch to `references/06-ordinary-property-playbook.md` and rebuild the script from there.

The Gate never ships a script below 7/10 across all dimensions. If a rewrite cannot get there, the script gets a different structure or returns to silent-brief routing.

---

## Hooks Into Determinism

The Quality Gate is the structural enforcer that makes ReScript Pro v2 deterministic. Same brief → same Gate criteria → same auto-improve actions → same structural output. Content varies. The Gate guarantees structure does not.

When determinism breaks (Phase 5 validation), it's almost always because the Gate failed to catch a structural deviation. Diagnostic order:

1. Did the Gate run? (Should have on every script-producing response.)
2. Did the Gate score correctly? (Re-score with explicit criteria.)
3. Did the auto-improve protocol fire on a sub-7 dimension? (If not, the protocol wasn't surfaced to the runtime.)
4. Did the script pass on all 6 dimensions? (Recompute.)

---

— End reference 13-quality-gate.md —
