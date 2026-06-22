# Demographic — Lock-and-Leave Buyers *(renamed from "Empty Nesters" — FHA)*

> ⚠️ **FHA NOTE — THIS FILE WAS A MAJOR VIOLATION.** "Empty nester" is **age + familial status coded** — a federally protected class. The original scripts ("chapter where you don't tie yourself," "Portugal four months a year" as age proxy) all flagged. Rewritten as **lock-and-leave property-fit buyers** — buyers prioritizing properties that don't require constant presence (smart-home wiring, HOA-handled exterior, mature landscaping, walkable amenities).

> Internal label: "Lock-and-Leave Buyers" — buyers whose primary property-fit criterion is unattended-time tolerance (travel-ready ownership, low-maintenance, walkable). May overlap with empty-nester / retiree / luxury second-home segments — but the script never references those classes.
>
> Pain: "I want a house that doesn't tie me to it." Lead with: property-fit (smart-home wiring, HOA scope, walkability, low-maintenance). Avoid: age, family stage, retirement language.

## 3 Hooks (FHA-Compliant)
1. "If you want a house that lets you be in Portugal four months a year and not stress about it, this is the lock-it-and-leave configuration." *(buyer goal + property-fit, NOT age)*
2. "Smart-home wiring, HOA-handled exterior, mature landscaping. The property that doesn't need you while you're gone." *(property-fit entirely)*
3. "Travel-ready home. Walkable downtown. Lock it. Leave it." *(property-fit phrases — all safe)*

## Full Worked Script — Identity / Lock-and-Leave (FHA-Compliant)
```
HOOK     "If you want a house that lets you be in Portugal four months a year
         and not stress about it, this is the configuration."
REHOOK   "Smart-home wiring. Mature landscaping that doesn't need attention.
         Three-month vacancy allowed by the HOA."
PAYOFF   "$1.8M. 2,400 sq ft you actually use. Walking distance to Pearl Street.
         The house that doesn't tie you to it."
CALLBACK "Lock it. Leave it. The property runs itself for the months you don't."
```
*Word count: 76 | Length: 28-32s | Archetype: Identity / Lifestyle | FHA: PASS (buyer goal + property-fit, no age reference)*

## Archetypes That Work
- Identity (when persona is property-fit explicit: "lock-and-leave buyer").
- Future Vision (property reliability over multi-year hold).
- Lifestyle-First (Ordinary Playbook).

## Archetypes to Avoid
- Anything implying retirement / age / "slowing down."
- Status (this audience already has it — flexing is gauche).
- "55+" community framing unless explicitly HOPA-qualified property.

## FHA Violations to Catch (Auto-FLAG)
- "Empty nester" *(as buyer descriptor)* → REWRITE: "Lock-and-leave buyer" or describe property-fit directly.
- "Retiree" *(as buyer descriptor)* → REWRITE: "Buyers prioritizing single-level living and HOA-handled exterior."
- "In the next chapter of life" → REWRITE: "Buyers prioritizing properties that run unattended."
- "Slowing down" → REWRITE: "Trading square footage for location."
- "Active senior" → REWRITE: "Buyers prioritizing walkable single-level homes."
- "Mature buyer" → REWRITE: drop the buyer descriptor; describe the property instead.
- "Kids out of the house" → never; describe the layout configuration without referencing family.

## Special — HOPA Communities

If the property is in a HOPA-certified 55+ or 62+ community, age-based marketing IS legally permitted. The FHA layer should ask the agent to confirm HOPA status before generating age-based hooks. Default to FLAG if HOPA status is unconfirmed.
