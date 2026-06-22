# Reference 17 — Fair Housing Compliance (FHA)

> **ALWAYS LOADED.** Runs as Dimension 7 of the Quality Gate (`references/13`) on every output. Behavior: **FLAG** — surface the issue, cite the statute, suggest a rewrite, explain the principle. Never silently auto-rewrite (silent rewrites teach nothing; the agent ships the same phrase next time).

> **Why this exists:** real estate marketing routinely produces familial-status-coded hooks ("perfect for families") with no fair-housing filter. Penalties: $25,597 first offense → $63,991 repeat → $127,983 multi-violation. **AI liability passes to the advertiser** (HUD May 2024 guidance). Any agent using AI to write listing copy without an FHA layer is exposed.

> **Source research:** verified May 27 2026 against HUD.gov, NAR, DOJ, state and local civil rights agencies, MLS portals, and the National Fair Housing Alliance (NFHA).

---

## The Rule (Operational Summary)

The Fair Housing Act, 42 U.S.C. § 3604(c), prohibits any advertisement that **indicates a preference for or against** people based on a protected class. **Intent is irrelevant** — the test is the "ordinary listener" standard. A video script is an advertisement under the FHA — same rules as the MLS description.

**The core principle:** Describe the property, not the person. If a hook describes who SHOULD live there, it's risky. If it describes what the property IS, you're safe.

---

## The 7 Federal Protected Classes

| # | Class | What's prohibited in a script |
|---|---|---|
| 1 | **Race / Color** | Any racial / ethnic descriptor. "Integrated" / "diverse community" coding. |
| 2 | **National Origin** | Nationality references. Language-preference indicators. "Ethnic community" framing. |
| 3 | **Religion** | "Near [specific church/temple/mosque]" as lifestyle. "Traditional values." "Christian community." |
| 4 | **Sex / Gender** | "Bachelor pad," "perfect for businessmen," "single woman," gender-coded lifestyle. (Includes sexual orientation + gender identity per HUD 2024 guidance, Bostock v. Clayton County.) |
| 5 | **Disability** | "Walking distance" (mobility-coded), "must be able to climb stairs," "not suitable for disabled." (Factual accessibility descriptions are safe — "wheelchair accessible," "single-level living," "ground floor.") |
| 6 | **Familial Status** | "Perfect for families," "great for kids," "ideal for couples," "starter home for two," "adults only" (unless HOPA-qualified). Most-violated category in script marketing. |
| 7 | **National Origin** *(included in #2 above)* | — |

---

## State Extensions (TSC Markets)

The federal 7 is the floor. These states add more — and they're enforcing where HUD has retreated under the current administration:

| State | Additional Protected Classes |
|---|---|
| **California** (20+ classes) | Ancestry, Citizenship/Immigration Status, Primary Language, Sexual Orientation, Gender Identity/Expression, Marital Status, **Source of Income (Section 8)**, Military/Veteran Status, **Age** |
| **New York** | Age, Marital Status, Military Status, Sexual Orientation, Lawful Source of Income, Domestic Violence Status, Gender Identity/Expression, Arrest Record, Citizenship Status |
| **New York City** *(adds beyond NY State)* | Victim of domestic/sexual violence, lawful occupation, partnership status, student status |
| **Colorado** | Ancestry, Creed, Sexual Orientation, Gender Identity, Marital Status, **Age**, Erased Criminal History, Source of Income, Veteran Status |
| **Utah** | Sexual Orientation, Gender Identity (SB 296, 2015), Source of Income |
| **Florida** | Sexual Orientation, Gender Identity (via case law + HUD enforcement) |
| **Texas** | Federal floor only (7 classes). City of Austin / Dallas / Houston may add source of income + sexual orientation. |
| **Arizona** | Federal floor only. Phoenix may add municipal protections. |

**Practical impact:**
- **California:** Source of income, immigration status, primary language all protected — never imply income tier preference or "English-speaking neighborhood."
- **New York:** Lawful source of income + domestic violence status add complexity.
- **Colorado:** "Two-income household" can be flagged (source of income).
- **Utah:** "Cash buyers only" framing is prohibited (source of income).

---

## The Quality Gate Integration — Dimension 7

The Quality Gate (`references/13`) has 6 scored dimensions (1-10). FHA is **Dimension 7**, and it does NOT score. It's three-state:

| State | Meaning | Action |
|---|---|---|
| **PASS** | No prohibited phrase. No protected-class persona targeting. | Ship. |
| **FLAG** | Contextually risky phrase OR persona-coded language. The script could be defensible but is high-risk. | Surface to user with statute citation + suggested rewrite + principle. User decides. |
| **FAIL** | Direct prohibited phrase (e.g., explicit racial/ethnic targeting). Cannot ship as-is. | Block output. Rewrite required. |

### FLAG Output Format (User-Facing — Educational)

When the Gate raises a FLAG, surface this block:

```
⚠️ FAIR HOUSING NOTE

Original line: "Perfect for growing families."

Why it's risky: "Growing families" targets familial status — a federally
protected class under 42 U.S.C. § 3604(c). Even without intent, the "ordinary
listener" standard treats this as a preference indication.

Suggested rewrite: "5 bedrooms plus a permit-ready basement and a quarter-acre lot."

Principle: Describe the property, not the buyer. If you wouldn't say it
about a person's qualifications to rent or buy, don't say it in marketing.

[ ] Use suggested rewrite     [ ] Keep original (I understand the risk)
```

This pattern: cite the statute briefly, show the original, show the rewrite, explain the principle in one line. Not a lecture. One block per flagged line.

### Always-On. No Toggle.

There is no legitimate use case for generating FHA-non-compliant scripts. The check is always-on. No "skip FHA" flag, no "agent confirms understanding" override. Agents who consciously want to ship a flagged line can — but the FLAG always appears.

---

## Identity Archetype — Two-Layer Check

The Identity archetype is the **highest-risk hook format** in ReScript Pro because it is structurally persona-targeted ("If you're a [persona]…"). Apply both layers:

### Layer 1 — Direct Protected-Class Scan

Does the persona phrase directly reference a protected class? If yes → FLAG with mandatory rewrite suggestion.

| Banned Persona | Class Violated |
|---|---|
| "If you're a growing family…" | Familial status |
| "If you have kids…" | Familial status |
| "If you're raising a family…" | Familial status |
| "If you're a young couple just starting out…" | Familial status + age |
| "If you're retired…" / "If you're a senior…" | Age |
| "If you're slowing down…" | Age (proxy) |
| "If you're a single professional…" | Sex + familial status |
| "If you're part of the [religious] community…" | Religion |
| "If your family speaks [language]…" | National origin |
| "If you're in the [ethnic] community…" | Race / national origin |
| "If physical activity is challenging for you…" | Disability |

### Layer 2 — Proxy Detection

Does the persona IMPLY a protected class without naming it? Apply the "ordinary listener" standard. FLAG with rewrite + proxy-explanation.

| Proxy Phrase | What It Implies |
|---|---|
| "If you have a house full of people…" | Familial status |
| "If you're in the next chapter of life…" | Age |
| "If your family is growing…" | Familial status |
| "If you need space for everyone…" | Familial status |
| "If you're slowing down and want less maintenance…" | Age |
| "If you're starting your forever family…" | Familial status |
| "If your kitchen is the heart of your family…" | Familial status |
| "If you want to be near [religious institution]…" | Religion |

### Layer 3 — Safe Identity Substitutes (Always Offer)

When Identity gets flagged, ReScript ALWAYS offers a transaction-based substitute that preserves the Identity archetype's targeting power without protected-class proxy:

| Banned Persona | Compliant Substitute |
|---|---|
| "Growing family" | "Buyers needing 4+ bedrooms / permit-ready basement / quarter-acre lot" |
| "Empty nester" | "Buyers trading square footage for walkability and lock-and-leave" |
| "Retiree" | "Buyers focused on single-level living and HOA-handled maintenance" |
| "First-time buyer" | ✅ **Already safe** — transaction status, not protected class |
| "Move-up family" | "Move-up buyers" or "Buyers ready for their second purchase" (drop "family") |
| "Young professional" | "Hybrid workers prioritizing 12-minute commutes and walkability" |
| "Investor" | ✅ **Already safe** — transaction-status persona |
| "Downsizer" | ✅ **Safe IF framed by property preference**, NOT age. "Buyers trading square footage for location" |
| "Luxury buyer" | ✅ **Safe** — price-tier descriptor |
| "Cash buyer" | ✅ **Safe** — transaction status (but ONLY use as buyer descriptor; "cash buyers only" in advertising is prohibited as source-of-income discrimination) |

---

## Banned-Phrase Library (Auto-FLAG)

### Familial Status — Highest-Risk Category

| Phrase | Why | Compliant Substitute |
|---|---|---|
| "Perfect for families" | Familial status | "5 bedrooms + bonus room + fenced yard" |
| "Great for kids" / "Kids will love this" | Familial status | "Walking distance to [named public park]" |
| "Family-friendly" | Familial status | "Quarter-acre lot, finished basement, cul-de-sac" |
| "Ideal for couples" | Familial status | "Intimate 2BR floor plan" |
| "Perfect for newlyweds" | Familial status | "Move-in ready 2BR townhome" |
| "Starter home for two" | Familial status | "Efficient 2BR, 1BA, 980 sq ft" |
| "Adults only" | Familial status (unless HOPA-qualified) | Only acceptable if property IS HOPA-qualified 55+ community |
| "No children allowed" | Familial status | Never acceptable |
| "Singles only" | Sex + familial status | "Studio unit" |
| "Empty nesters" *(as buyer descriptor)* | Age + familial status | "Low-maintenance single-level" |
| "Room for the kids to be kids" | Familial status (children) | "Open floor plan with fenced backyard" |
| "Where the kids play in the street" | Familial status (children) | "Low through-traffic cul-de-sac, neighbors known to each other" |

### Age

| Phrase | Why | Compliant Substitute |
|---|---|---|
| "Perfect for retirees" | Age (unless HOPA) | "Single-level, zero-step entry" |
| "Great for empty nesters" | Age | "Lock-and-leave lifestyle, low-maintenance" |
| "Young professionals" | Age | "Walkable to downtown restaurants and transit" |
| "Active adults" | Age | "Single-level home with HOA-handled exterior" |
| "Senior-friendly" | Age | "Single-level, accessibility features built in" |
| "Mature buyers" | Age | "Buyers prioritizing low-maintenance properties" |

### Sex / Gender

| Phrase | Why | Compliant Substitute |
|---|---|---|
| "Bachelor pad" | Sex/gender | "Open-plan loft" / "Studio + den" |
| "Perfect for businessmen" | Sex | "Home office with fiber internet" |
| "Gentleman's farm" | Sex | "5-acre property with stable" |
| "Single woman" / "Single man" preferred | Sex + familial status | Never describe buyer by gender |
| "Mother-in-law suite" | CAUTION (acceptable as architectural description, not buyer preference) | "Attached ADU" / "Detached casita" / "In-law unit" |
| "Nanny's room" | Implies household structure | "Bonus room" / "Au pair suite" |

### Race / National Origin / Religion / Disability — Highest-Sensitivity

| Phrase | Why | Compliant Substitute |
|---|---|---|
| "Safe neighborhood" | Proxy for race / national origin steering | "Walk Score 87" / "Low through-traffic cul-de-sac" |
| "Quiet neighborhood" | Potential race proxy | "Tree-lined street" / "Backs to greenbelt" |
| "Exclusive" | Historical racial exclusion coding | "Gated community" (if factual) |
| "Restricted" | Historical racial exclusion coding | Never use |
| "Traditional neighborhood" | Race / religion coding | Name factual neighborhood characteristics |
| "Integrated neighborhood" | Race (implies demographics are a selling point) | "[Named neighborhood] with parks, transit, dining" |
| "Diverse community" | Race | Describe amenities, not demographics |
| "English-speaking neighborhood" | National origin | Never |
| "Near [specific church/mosque/temple]" *(as lifestyle)* | Religion | Directional only: "[Church name] at [intersection]" — fine factually |
| "Christian community" / "Jewish neighborhood" | Religion | Never |
| "Walking distance to schools" | Race proxy (school district steering) | "0.4 miles from [named public park]" (use parks/transit instead of schools) |
| "No Section 8" | Source of income (fed prohibited + CA/NY/CO/UT) | Never include voucher restrictions |
| "Walking distance" *(generically)* | Mobility disability | "0.3 miles from [destination]" (specific distance) |
| "Must be able to climb stairs" | Disability | Never |

### School District References — Special Care

Naming specific school districts as a *lifestyle* selling point ("perfect for families in the District 86 zone") has been flagged in HUD enforcement as a proxy for racial / national origin steering in some markets. **Safe framing:**

- ✅ "Foothills Elementary, redrawn into this address in 2024" — factual + recent + neighborhood-relevant
- ✅ "District 86 jumped to top three in the state — and the price hasn't caught up" — factual + financial reframe
- ⚠️ "Great schools for your kids" — familial status + school steering
- ⚠️ "Top schools in the area, perfect for raising a family" — familial status + steering

Default: cite specific schools factually, with named ranking or boundary detail. Avoid pairing school references with buyer-targeting language.

---

## The Master Bedroom Decision

**Federal:** "Master bedroom" is NOT federally prohibited. NAR's 2020 position: there is no historical connection to slavery / discrimination.

**MLS-level shift:** Houston (HAR, 2020), Northern California (MLSlistings, 2021), and California Regional MLS (CRMLS) have changed field labels from "master" to "primary." RESO recommends "primary" in data standards.

**ReScript Pro v2 rule:** **Always default to "primary bedroom," "primary suite," "primary bath."** This is a best-practice default for syndication to CA / Houston markets. Other variants:

| Old term | New default |
|---|---|
| Master bedroom | Primary bedroom |
| Master suite | Primary suite |
| Master bath | Primary bath |
| Master closet | Primary closet (or "walk-in closet") |

---

## Compliant Substitution — Quick Lookup

When a phrase gets flagged, apply this pattern: **Replace the persona-descriptor with a property-descriptor.**

| Persona-frame (RISKY) | Property-frame (COMPLIANT) |
|---|---|
| "Perfect for families" | "5 bedrooms, fenced yard, permit-ready basement" |
| "Great for empty nesters" | "Single-level, 1,400 sq ft, walkable downtown" |
| "Ideal for young professionals" | "12 minutes to downtown, walkable to transit, hybrid-WFH layout" |
| "Bachelor pad" | "Open-plan loft, 1BR + den" |
| "Family-friendly cul-de-sac" | "Low through-traffic cul-de-sac, 0.3 acres" |
| "Room for kids to be kids" | "Fenced quarter-acre yard, finished basement with bonus room" |
| "Where the kids play in the street" | "Cul-de-sac, neighbors known to each other, neighborhood association active" |
| "Great schools for your family" | "Foothills Elementary at end of block, recently redrawn district lines (2024)" |
| "Safe neighborhood" | "Walk Score 87, well-lit streets, low through-traffic" |
| "Diverse community" | "Walkable to farmers markets, three restaurants opened 2025, transit-accessible" |
| "Perfect for retirees" | "Single-level, zero-step entry, HOA handles exterior" |

---

## AI Liability — Why This Matters

Per HUD May 2024 guidance: **the advertiser is liable for AI-generated discriminatory language.** Saying "the AI wrote it" is not a defense. ReScript Pro v2 is the agent's tool — when ReScript generates a flagged phrase that the agent ships, the agent owns the penalty.

This is why the FLAG is always-on, why it surfaces the statute citation, and why the educational explanation matters. The agent must learn what's risky — so they don't ship it the next time they're writing a script themselves.

---

## What's Outside Scope

Things the FHA layer does NOT do:

1. **HOPA-qualified senior housing** (55+ / 62+ communities): age-based marketing IS permitted for qualified communities. The FLAG should defer to the agent's confirmation that the property is HOPA-certified. If unconfirmed, default to FLAG.
2. **Architectural descriptions** that have settled into safe usage: "family room," "play area," "walk-in closet," "view," "walk to bus stop" — these are HUD-confirmed safe.
3. **Factual neighborhood references** without buyer-targeting: "Two blocks from [named church]" as part of a directional address is fine. "Perfect for [religious community]" is not.
4. **Holiday greetings** ("Merry Christmas," "Happy Easter") — HUD explicitly stated these alone are not discriminatory.

---

## Integration With Other References

- **`references/13-quality-gate.md`** — FHA is Dimension 7 of the Gate.
- **`references/14-anti-patterns.md`** — Section 11 (Fair Housing) cross-references this file.
- **`references/00-archetypes.md`** — Identity archetype carries explicit FHA rules (Layer 1-2 checks).
- **`references/04-buyer-psychology.md`** — Persona definitions reframed in property-fit / behavior terms, not protected-class terms.
- **`references/03-feature-translation.md`** — Lifestyle lines that touch protected classes get compliant rewrites.
- **`SKILL.md` Section 8** — Quality Gate spec includes Dimension 7.
- **`SKILL.md` Section 10** — Reference 17 is in the Always-Loaded set (10 references total).

---

## When the Agent Pushes Back

Some agents will say "but that's how I've always written it." Or "the seller wants to target families." Or "my market is conservative — religious references are part of the culture."

The FHA layer does NOT debate. It surfaces the principle, the statute, the rewrite. The agent always has the option to ship the original. But the FLAG ensures they know what they're shipping — and the AI Liability rule (HUD May 2024) means they own the outcome.

---

## Quick Reference Card (for the Agent)

**The 3-second test:** Read your hook out loud. Does it describe THE PROPERTY or THE PERSON?

- Property → ship.
- Person → check for protected class (race / color / religion / sex / disability / familial status / national origin + state extensions).
- Protected class implied → rewrite as property-frame.

**The 5 highest-risk phrases in RE scripts (catch these first):**
1. "Perfect for families"
2. "Great for empty nesters"
3. "Young professionals"
4. "Walking distance" (generic — use specific distance instead)
5. "Safe neighborhood" / "Quiet neighborhood"

---

— End reference 17-fair-housing-compliance.md —
