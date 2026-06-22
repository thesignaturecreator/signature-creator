# Reference 15 — Location Auto-Research Protocol

> Conditionally loaded when a specific address, neighborhood, or city is mentioned. Triggers WebFetch to research the location before writing. Weave 1-2 hyperlocal details naturally — not a list dump.

---

## Trigger

Smart Routing #6 fires this reference when the silent brief's LOCATION field contains:

- A specific address ("123 Main St, Boulder CO 80301")
- A specific neighborhood ("Whittier, Boulder" / "Pearl District, Portland")
- A specific city or town
- A zip code (auto-resolve to neighborhood)

Do NOT fire on:

- Generic state mentions ("Colorado" — too broad)
- Country-only ("United States")
- Vague descriptors ("suburban neighborhood" with no specifics)

---

## What to Search For

When given a specific address, run a web search for what's nearby. Note anything **script-worthy** (not just present):

| Category | What's Script-Worthy |
|---|---|
| **Restaurants / cafes** | A named coffee shop, restaurant, or bakery within 5-10 minute walk. NOT chains (Starbucks, McDonald's). Local-named only. |
| **Parks / trails / outdoor** | Specific trail name, park name, with distance ("3 blocks to Mt Sanitas trailhead"). |
| **Schools** | Named elementary / middle / high, recent rankings, redistricting news. |
| **Commute** | Time to major employment centers, transit stops, highway access. |
| **Walkability / bike score** | Specific number if available ("Walk Score 87"). |
| **Recent developments** | New restaurants opening, area revitalization, transit expansion. Within last 12 months. |
| **Hidden gems** | Something most people don't know about the area — a quirk, a fact, a piece of history. |

### When given just a city or neighborhood

Pull broader lifestyle context:

- **Why do people move here?** What attracts the buyer demographic.
- **Price trends** — appreciating, emerging, established?
- **Demographic vibe** — young professionals, families, retirees, artists?
- **Signature features** — beach town, mountain community, urban walkable, suburban family?

---

## How to Weave Location Details

The single biggest differentiator between a generic script and one that feels local. Buyers make purchasing decisions based on location and lifestyle.

### The Rule — 1 to 2 Hyperlocal Details, Naturally

Never dump a list. Weave 1-2 details into HOOK / REHOOK / PAYOFF where they amplify the archetype.

- ❌ List dump: *"Walking distance to Pearl Street, 3 blocks from Trident Café, 4 blocks from Snooze, near Mt Sanitas trailhead, 12 minutes to downtown."* (Five details = noise.)
- ✅ Woven: *"Three blocks to Trident, six blocks to the Mt Sanitas trailhead, ten minutes to Pearl. The kind of weekend that doesn't need a car."* (Three details, sequenced, payoff line ties them together.)
- ✅ Single anchor: *"The Mt Sanitas trailhead is at the end of the block. The rest of the neighborhood is the warm-up."* (One detail, used as the structural anchor.)

### Where to Place Location Details

- **HOOK:** if the location IS the story (lifestyle-first scripts, Day-in-the-Life Neighborhood Reels, Ordinary Property Playbook).
- **REHOOK:** if the location supports the property's hidden value (school district trajectory, walkability story).
- **PAYOFF:** if the location is the proof of the hook's claim (e.g., HOOK promises trajectory → PAYOFF cites the specific upcoming change).
- **CALLBACK:** never alone — only echo if the location was the structural anchor.

### Make the Find-and-Replace Test Impossible

The whole point of hyperlocal weaving: the script can't be copy-pasted to another property. A script that references the actual coffee shop down the street CANNOT be swapped to another listing without rewriting. That's the goal.

---

## The Silent URL Resolver (Listing-URL Fetch Chain)

When the user pastes a listing URL (not just an address), resolve it through the 4-step silent chain defined in `SKILL.md` Section 2 before falling back to placeholders:

1. **Try the original URL** via WebFetch.
2. **If blocked (403 / 404 / paywall / anti-bot):** auto-pivot to **Redfin** then **Realtor.com** for the same address.
3. **If both fail:** **WebSearch** the address and parse listing fields from the snippets.
4. **Only if all three fail:** placeholders + one short ⚠️ line.

The whole chain is **silent** — no "trying Redfin now…" narration. The pivots are invisible to the user.

## What If Web Browsing Returns Nothing Useful (Address-Only Research)

When researching a *location* (not fetching a listing URL) and the search returns nothing — remote location, query timeout, search API down — fall back in this order:

1. **Use whatever context the user provided.** If they mentioned the neighborhood name + a school district, that's enough.
2. **Use general market knowledge for the broader region.** A city you don't have specific results for still has a general profile (beach town, mountain community, urban metro).
3. **Use placeholder language with [CITY] / [NEIGHBORHOOD] markers.** The user fills in.
4. **Never stall.** Don't say "I couldn't research this location." Just write the script with what's available.

**If asking is genuinely unavoidable** (placeholders alone would make the script unusable), ask ONE question only: *"Can you drop the price, beds/baths, and one standout feature?"*

---

## Special Locations — Cultural Geographic Reference Wired In

If the location is outside the US default, ALSO load `references/10-cultural-geographic.md`:

- Canadian city → load 10 + use 15.
- UK / European city → load 10 + use 15.
- Australian city → load 10 + use 15.
- Specific US regional context (coastal / mountain / urban / suburban) → load 10 + use 15.

The two references stack: 10 governs tone and terminology; 15 governs specific local details to weave.

---

## Worked Example — Boulder, CO (123 Main St)

**Silent brief:** $1.2M home at 123 Main St, Boulder CO 80301.

### Step 1 — WebFetch search results (illustrative)

- Trident Café — 3 blocks east on Pearl
- Mt Sanitas trailhead — 6 blocks west
- Foothills Elementary — 4-block walk, 8/10 GreatSchools rating
- Pearl Street pedestrian mall — 10-minute walk
- Boulder Creek path — 2 blocks south
- Recent: redrawn school boundaries in 2024 moved this address into the higher-ranked district
- Average home price in this pocket: up 6% YoY

### Step 2 — Pick 1-2 details for the script

Prioritize:
- The redistricting (changes value, future-tense, news the buyer probably hasn't heard)
- The trail access (lifestyle, daily routine)

Skip:
- Specific restaurant names (less load-bearing than trail + school district)
- Generic Pearl Street mention (covered by "10 minutes to Pearl")

### Step 3 — Woven into script

```
HOOK     "Most buyers see $1.2M in Boulder and think they're competing for the same homes."
REHOOK   "This one's in the redistricting pocket — Foothills Elementary, redrawn in 2024."
PAYOFF   "Six blocks to the Mt Sanitas trailhead. Ten minutes to Pearl. The kind of weekend
         that doesn't need a car."
CALLBACK "Boulder. $1.2M. The district line is the whole story."
```

Two location details (redistricting + trail), used as structural anchors. Find-and-Replace fails — can't swap this script to Boise or Phoenix.

---

## Anti-Patterns

### Don't dump the entire search

Pick 1-2 details. The viewer doesn't need to know everything; the agent does.

### Don't fabricate locations

If the search returned nothing on a coffee shop, don't invent one. The script reader (or worse, a local viewer) will catch fake locations and trust collapses.

### Don't mention chains

Starbucks, McDonald's, Whole Foods — these don't anchor specificity. Mention them only if the absence is the story ("There isn't a single chain on this stretch of Pearl").

### Don't time-anchor data without verifying

If you say "redrawn in 2024," verify it actually was redrawn in 2024. If WebFetch is uncertain about timing, use less specific language ("recently redrawn").

### Don't lecture about the location

A 2-second mention is enough. "Six blocks to Mt Sanitas." Done. Move on. A 15-second neighborhood tour belongs in a Neighborhood Deep-Dive talking head (`references/08`) or Day-in-the-Life Neighborhood Reel (Structure #11), not in a listing script.

---

## How This Reference Interacts with Other References

- **`references/10-cultural-geographic.md`** — loaded together when location is non-US or has strong regional context.
- **`references/01` Day-in-the-Life Neighborhood Reel** — when the neighborhood IS the content, location research becomes the script.
- **`references/06` Ordinary Property Playbook** — Lifestyle-First and Smart Buy techniques both lean heavily on location research.
- **`references/08` Neighborhood Deep-Dive** — talking-head version of location-as-content. Pulls heavily from this reference.

---

— End reference 15-location-research.md —
