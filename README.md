# Charge-Locked Pulse Feed Washing Ferric Crossover from Ten-Hour All-Iron Flow Batteries

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Energy Storage](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=energy-storage)

---

### Why We Invented This Technology
Docket: open problem #12292 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
An all-iron flow battery runs on ferrous chloride, one of the cheapest electrolytes available, but ferric ions leak through cheap separators and corrode the plated iron. This design inverts the usual rule that flow through a separator is harmful. Fresh electrolyte enters only the iron side, percolates through a low-cost porous diaphragm, and becomes the positive electrolyte. That stoichiometric feed continuously washes ferric ions back. One pump doses 60 cells in a fixed-phase pulse train locked to stack charge, and each dose also measures its diaphragm's permeability. The estimated storage-added levelized cost is $0.049/kWh at ten hours, excluding purchased charging energy but including losses. No prototype has been built.

## Background & Prior Work
All-iron cells have used [anion-exchange membranes](https://iopscience.iop.org/article/10.1149/2.0161601jes) or microporous separators. Patents describe [acid additives](https://patents.google.com/patent/US20170179516A1/en) that keep crossed-over ferric ions dissolved. In a [common-electrolyte zinc-iron cell](https://iopscience.iop.org/article/10.1149/2.0591706jes), throttling the negative outlet improved coulombic efficiency, tentatively through less crossover. Electrowinning has long used diaphragms with a raised catholyte head (recalled). None of these, as reviewed, makes the stoichiometric charging feed itself a metered wash.

The incumbent is the 100 MW, ten-hour flow battery, and this design is expected to cost about one-third as much per delivered kWh.

Basis: DOE's 2030 baseline is $0.160/kWh (problem statement); this design is estimated at $0.049/kWh; 0.160 ÷ 0.049 = 3.3. Accounting boundaries may differ.

## Competitive Landscape & Strategic Edge
Vanadium systems pay for a scarce metal and ion-exchange membranes. ESS Inc. has commercialized all-iron systems, proving the chemistry's appeal, but the field still treats separator flow as a fault to be balanced away. The missed opportunity is stoichiometric: charging consumes three ferrous ions, plating one and oxidizing two. The same liquid can therefore serve the negative side first and the positive side second, washing the separator on the way. That removes the separate negative electrolyte inventory and permits a commodity diaphragm. Low-cost lithium-ion systems are a tougher competitor than vanadium. No threefold margin is claimed against them; the advantages there are nonflammable electrolyte, common materials and regional manufacture.

## Core Concept
**Flow circuit.** Two tanks hold one electrolyte: tank S (spent, ferrous) and tank P (charged, ferric). The fresh composition is 3.2 M FeCl₂ and about 1 M NH₄Cl, at pH 2 and 40 °C. Each negative chamber is a 2.5 mm gap with a feed inlet, a top gas vent and no liquid outlet, so its liquid can leave only through the diaphragm.
- *Charge:* S → negative gap (0.85 M iron plates) → diaphragm → positive loop (1.7 M Fe²⁺ oxidized) → P.
- *Discharge:* P → positive loops → S, while an equal flow runs S → negative gap (collecting dissolved iron) → diaphragm → positive loop → S.

During discharge the two equal streams mix back to 3.2 M total iron, so the cycle closes. Positive loops are arranged as three hydraulic stages holding about 0.6, 0.2 and 0.03 M Fe³⁺. Returning 0.03 M ferric to S costs about 3.5% of capacity.

**Why the wash works.** Superficial wash velocity is v = i/(2Fx), where i is current density, F is Faraday's constant and x is iron plated per volume of feed. At 300 A/m² and x = 850 mol/m³, v = 1.83 × 10⁻⁶ m/s. The ratio of wash velocity to inward migration velocity is:

W = κRT/(2F²xDz)

Current density and diaphragm geometry cancel out. With assumed bulk conductivity κ = 20 S/m, ferric-chloride complex diffusivity D = 6 × 10⁻¹⁰ m²/s and effective charge z = 1, W ≈ 5.5, so ferric ions are swept outward. For a 0.5 mm diaphragm with a MacMullin number of 4.5, the net Péclet number is about 5.8. Estimated ferric leakage falls from about 75 A/m² without wash (25% of the current) to about 0.8 A/m² (0.25%). If z = 2, leakage is still about 0.7%. During discharge, migration reverses and assists the wash.

Protons are different: W ≈ 0.35, so they still cross and make some hydrogen. The design therefore includes a conventional hydrogen–ferric recombination bed and budgets a 5% hydrogen loss.

**Fixed-phase pulse train.** Simple parallel feeding would fail because leaky diaphragms would steal flow from tight ones. Instead, one constant-speed-per-current metering pump feeds a 60-port rotary selector. Every cell receives the same dose at the same frequency, each offset by 1/60 of a period. The pump sees steady flow while each cell sees a short pulse at 60 times its mean flow. This borrows the fixed-phase relationship of mode-locked pulses, not their optics. It does not make chemicals cheaper; it makes the cheap diaphragm controllable.

The period is locked to charge:

T = 2FxV/I

For a 0.5 m² cell at I = 150 A, dose V = 55 mL and T = 60 s, or one second per port. The no-flow diffusion time L²/2D_eff is about 960 s, so the wash is renewed long before ferric ions could cross. Strings are switched in or out to keep each active stack above 70% current, where estimated leakage remains below 2%.

**Head chamber and calibration.** Each negative gap opens into a 15 cm² vertical chamber, 180 mm high, molded into the frame. A dose raises its level by Δh = 37 mm, and the head then drains through the diaphragm with time constant:

τ = A_sμL/(kAρg)

Here A_s is chamber area, A is cell area, L is diaphragm thickness, k is permeability, μ ≈ 2 mPa·s is viscosity and ρ ≈ 1,350 kg/m³ is density. At k = 2 × 10⁻¹⁵ m², τ ≈ 113 s and mean head is about 70 mm (0.9 kPa). The pulse is therefore smoothed into continuous percolation.

This is a falling-head permeability test, borrowed from calibration practice. The control steps are:
1. Each revolution, hold six ports for an extra 3 s with the pump valve closed. One pressure transducer on the selector reads the residual head h₀.
2. Read a 61st port connected to a fixed-height reference column, and correct transducer drift.
3. Solve h₀ = Δh/(exp(T/τ) − 1) for τ, then calculate k.
4. Accept k between 1 and 3.5 × 10⁻¹⁵ m². Below this range, shorten the dose and flag fouling. Above it, give the cell a second dose slot and flag a leak.
5. If two slots cannot restore h₀, isolate the stack for service.

Every cell is checked about every 13 minutes without individual sensors.

**Stack construction.** Cells are 0.5 m high and 1.0 m wide.

| Part | Specification |
|---|---|
| Diaphragm | Silica-filled polyethylene or PVC, 0.5 mm, accepted by measured k rather than brand |
| Positive electrode | 2.5 mm carbon felt |
| Positive flow field | Interdigitated channels, 3 × 3 mm |
| Bipolar plate | Graphite-filled polypropylene |
| Frame | Welded polypropylene |

Interdigitated flow is essential. Pumping lengthwise through felt could create tens of kilopascals and overwhelm the wash. Here, friction plus density mismatch is estimated at 0.36 kPa. The stated permeability range keeps mean head above about 0.5 kPa, and positive pressure must never exceed negative pressure locally. Ten hours of charging plates about 0.44 mm of iron, leaving most of the gap open.

**Shutdown.** Close tank P, continue dosing, and discharge the small positive loops to below 0.05 M Fe³⁺. Then stop the pumps. This prevents idle ferric diffusion from consuming the iron.

**Optional embodiment.** Reducing x to about 0.28 M raises the proton W above 1 and could suppress hydrogen, but roughly triples electrolyte and tank volume. It suits only sites with very cheap tanks.

## Physics & Logical Feasibility
Charge follows 3Fe²⁺ → Fe⁰ + 2Fe³⁺, and discharge reverses it. The estimated midpoint open-circuit voltage is 1.18 V. With 2.2 Ω·cm² resistance, kinetic losses and staged ferric concentrations, estimated charge and discharge voltages are 1.32 V and 0.99 V. That gives 75% voltage efficiency. Hydrogen, residual ferric and crossover allowances give 91% coulombic efficiency, or about 68% DC and 63% AC round trip.

At 300 A/m², natural-convection estimates put the negative limiting current near 1,250 A/m², so plating is not feed-starved. Outward flow reduces ferric entry, and inward protons keep the diaphragm acidic, which should limit hydroxide fouling. Conductivity, complex charge and plating quality are critical assumptions. The one-dimensional transport model must be replaced with concentrated-solution modelling and measured data.

## Implementation Readiness & Key Constraints
Components are mature, but the combined circuit is estimated at technology readiness level 2–3. A team could follow this 27-month, $245,000 plan:

| Stage | Months | Budget |
|---|---|---|
| Diaphragm screening and 25 cm² cells | 0–7 | $50,000 |
| Five-cell, 0.05 m² pulse-fed stack | 7–14 | $65,000 |
| Twenty-cell stack with grid-type inverter | 14–22 | $90,000 |
| Endurance, safety and open drawings | 22–27 | $40,000 |

The first gate requires ferric loss below 1% with the wash on and at least ten times higher with it off. Later gates require ten-hour plating, 60% projected AC efficiency and 200 cycles without permeability leaving its range. The budget reaches a validated pilot stack, not a certified 100 MW product. Selector wear, frame sealing and iron adhesion are the main engineering dependencies.

## Utility & Purpose
The system stores daytime solar or windy-period power and delivers it for ten hours. Beneficiaries include utilities, island grids, mines, water plants and communities now using diesel overnight. The design also addresses the non-physics bottlenecks. Its iron salt is already produced from steel-pickling liquor and used in water treatment, so supply need not depend on vanadium. Diaphragms can come from battery-separator or filtration suppliers and are accepted through a simple permeability test. Permeability readings show technicians which cell needs attention, replacing scheduled teardown. Small stack factories can use molded frames, plastic welding and pumps already available in many industrial regions.

## Potential Applications & Impact
The first uses would be solar-plus-storage plants, industrial backup and microgrids. Replaceable stack modules could later form 10–100 MW plants connected through ordinary inverters and transformers. Existing chemical-storage practices, secondary containment and grid interconnection rules remain applicable.

The enabling principle extends beyond this battery. Any hybrid chemistry whose charging feed must visit both electrodes could use its own feed as a crossover barrier. The number W quickly shows which ions can be washed back and which cannot. Pulse-derived permeability could also benefit diaphragm electrolysis, metal recovery and electrodialysis. Longer term, the approach could shift research from ever more selective membranes toward controlled transport in inexpensive porous materials. Public disclosure lets manufacturers in different regions build and improve compatible stacks.

## Market/Adoption Feasibility (If Applicable)
All costs are volume-production estimates.

| Item | $/kWh |
|---|---|
| Electrolyte | 5 |
| Tanks | 10 |
| Stack ($85/m², about $300/kW) | 30 |
| Fluid handling | 10 |
| Recombiner | 3 |
| Power conversion | 9 |
| Controls | 3 |
| Installation | 20 |
| Contingency | 10 |
| **Total** | **100** |

At 7% interest over 25 years, capital costs $8.58/kWh-year; maintenance adds $1.70. Dividing by 333 annual cycles gives $0.031/kWh. Losses at 63% efficiency and $0.03/kWh power add $0.018, totaling **$0.049/kWh**. Buying the delivered energy itself would add $0.03. At $120/kWh capital, the result is about $0.054 and misses the target. Stack price and utilization are therefore decisive.

## Risk & Counterarguments
The cost margin is narrow, and stack replacement within 25 years could erase it. Rough iron may pierce the diaphragm; hydrogen may exceed 5%; and pressure mismatch could reverse the wash locally. Pilot cells should therefore include reference electrodes, dye tests and post-cycle sectioning. The rotary selector is a shared failure point, so it should be externally replaceable, with automatic shutdown on lost dosing. Hydrogen requires ventilation, detection and ignition control. Acidic ferric chloride is corrosive and requires lined containment. Raw pickle liquor may be regulated as hazardous waste, so purified commercial ferrous chloride is the default. Skeptics may prefer steady orifice feeding; it is simpler, but small orifices can clog and do not measure each diaphragm.

## Open Questions & Future Research Directions
Key questions are the effective charge and mobility of ferric complexes inside the diaphragm, the actual proton flux, and conductivity of the mixed electrolyte at 40 °C. Researchers should map crossover against W and Péclet number, comparing steady and pulsed feed at identical mean flow. Long tests must establish whether permeability drift predicts fouling early enough for correction. Other priorities include iron morphology beyond 300 mAh/cm², low-hydrogen additives compatible with ferric chloride, and noble-metal-free recombination. Larger cells need two-phase and pressure-distribution models. Commercial development should focus on higher current density, since doubling it without efficiency loss would nearly halve stack cost.

## Novelty Threshold Justification
**Medium Novelty.** Convective washing, porous separators, all-iron chemistry, metering selectors and falling-head tests are individually known. The closest art found is the [common-electrolyte zinc-iron cell](https://iopscience.iop.org/article/10.1149/2.0591706jes), where negative-outlet throttling improved efficiency. [US 9,236,620](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9236620) also describes pressure-biased flow through a separator for volume rebalancing. The new combination is: (1) an outlet-free iron chamber whose stoichiometric feed becomes the positive electrolyte through the diaphragm; (2) a closed discharge circuit that maintains the wash; (3) charge-locked, fixed-phase dosing across cells; and (4) each dose measuring permeability and correcting its own feed. The searches found no disclosure of this combination, but excerpts only were reviewed; this is not a legal clearance.

## References & Prior Art Checks
- [Iron-chloride redox flow battery](https://iopscience.iop.org/article/10.1149/2.0161601jes)
- [All-iron membrane considerations](https://iopscience.iop.org/article/10.1149/1945-7111/acced2)
- [Zinc-iron common electrolyte](https://iopscience.iop.org/article/10.1149/2.0591706jes)
- [US20170179516A1, iron electrolytes](https://patents.google.com/patent/US20170179516A1/en)
- [US 9,236,620, porous separators](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9236620)
- [Porous-separator transport model](https://www.sciencedirect.com/science/article/abs/pii/S0378775316309132)
- [US 11,817,606, all-iron rebalancing](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11817606)
- Recalled, not searched: electrowinning diaphragm practice; ESS Inc. products; falling-head permeability testing.
- DOE cost figures: supplied problem statement.

**Prior art searched:**
1. Query: "all-iron flow battery porous separator convective flow from negative to positive electrolyte through diaphragm suppress ferric Fe3+ crossover iron plating patent". Used: iron-chloride battery, membrane considerations, US20170179516A1.
2. Query: "redox flow battery electrolyte percolates through microporous diaphragm counter-convection crossover suppression pulsed dosing each cell sequential rotary valve once-through feed". Used: US 9,236,620, porous-separator transport model.
3. Query: "battery electrolyte flows through separator from negative to positive electrode, convection opposing diffusion and migration crossover, "flow-through" separator hybrid flow battery zinc OR iron, single electrolyte, membraneless or electrowinning diaphragm hydrostatic head ferric". Used: zinc-iron common electrolyte, US 11,817,606.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/charge-locked-pulse-feed-washing-ferric-crossover-from-ten-hour-all-iron-flow-batteries)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-charge-locked-pulse-feed-washing-ferric-crossover-from-ten-hour-all-iron-flow-batteries)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-charge-locked-pulse-feed-washing-ferric-crossover-from-ten-hour-all-iron-flow-batteries)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Charge-Locked-Pulse-Feed-Washing-Ferric-Crossover-from-Ten-Hour-All-Iron-Flow-Batteries.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Charge-Locked-Pulse-Feed-Washing-Ferric-Crossover-from-Ten-Hour-All-Ir.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Charge-Locked-Pulse-Feed-Washing-Ferric-Crossover-from-Ten-Hour-All-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/zJuedBUcvxNrYp_RXRsGFdIhNvvGvPUOEee3Zs6n4go)
- [View Implementation Guide on Arweave](https://arweave.net/wr5zVoK-yxygHUa1qZy6zLl22eX7wZGbpLTRGO6g7Is)

**Suggested Citation:**
> Unpatentable.org (2026). *Charge-Locked Pulse Feed Washing Ferric Crossover from Ten-Hour All-Iron Flow Batteries.* Defensive Publication Series.
> https://unpatentable.org/innovation/charge-locked-pulse-feed-washing-ferric-crossover-from-ten-hour-all-iron-flow-batteries

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Energy Storage",
  "published": "2026-12-31",
  "arweave_main_tx": "zJuedBUcvxNrYp_RXRsGFdIhNvvGvPUOEee3Zs6n4go",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "wr5zVoK-yxygHUa1qZy6zLl22eX7wZGbpLTRGO6g7Is",
  "value_unlocked": "$1.25B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
