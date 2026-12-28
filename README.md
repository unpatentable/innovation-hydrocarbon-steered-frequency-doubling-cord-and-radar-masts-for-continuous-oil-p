# Hydrocarbon-Steered Frequency-Doubling Cord and Radar Masts for Continuous Oil Pipeline Leak Watch

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Pollution Control](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=pollution-control)

---

### Why We Invented This Technology
Docket: open problem #12278 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
A shallow twin-core cord runs above the pipeline in 20 m segments, each ending at a small solar-powered stake. One core absorbs hydrocarbons; its jacketed twin cannot. Their imbalance steers an opposed-diode frequency doubler, so oil reverses the phase of the stake's 4.9 GHz echo when a 2.45 GHz mast radar illuminates it. A cut cord nulls that echo, and ground movement shifts its phase. Echo range gives pipeline chainage directly, without radio addresses. Healthy ground continuously declares itself healthy, so silence is also an alarm. The mast's ordinary radar channel watches for people and machinery. The design targets minutes-scale, georeferenced alerts along the whole route without trenching fibre beside a live pipeline.

## Background & Prior Work
Patrols are the incumbent. Fibre-optic acoustic sensing is continuous but costly to retrofit.

**Margin:** we expect about 8× lower installed cost than retrofitted fibre, and status updates every 2 minutes instead of every 14 days or less.
**Basis:** fibre is about $17,000/km (recalled planning estimate: $15,000 burial, $2,000 interrogation). This design is about $2,030/km (own estimate). 17,000 ÷ 2,030 ≈ 8.4. Patrol waiting averages 7 days; confirmed alerts take under 10 minutes once the cord responds.

Hydrocarbon-sensitive resistive sensors ([US4631952A](https://patents.google.com/patent/US4631952), [US5341128A](https://patents.google.com/patent/US5341128A/en)), harmonic tags on buried assets ([Sensors 2018](https://www.mdpi.com/1424-8220/18/11/3635)) and bias-reversed doubler phase ([US5525993](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5525993)) are all known. The difference here is that a distributed hydrocarbon/reference bridge itself sets the doubled echo's polarity, measured against a reference state in the same echo.

## Competitive Landscape & Strategic Edge
Fibre-sensing vendors, sensing-cable makers such as TTK, satellite analytics firms and computational leak-monitoring suppliers each cover part of this problem. Fibre needs burial. Sensing cables normally need wired electronics. Satellites revisit intermittently, and flow-balance methods struggle with seepage. The blind spot is geometric: a pipeline is one-dimensional, so a radar looking along it can use distance as the sensor address. A second blind spot is the assumption that sensors should speak only when something is wrong. Here every segment repeatedly proves its health, borrowing "fixity checking" from digital preservation, where stored files are routinely re-read and compared with a trusted manifest. Damage, theft and sensor death therefore become visible.

## Core Concept
**Cord.** Each 20 m segment lies 100–150 mm deep above the pipe, placed by a light blade plough. It contains two 2 mm conductive-silicone cores filled with carbon black (about 0.03 Ω·m, or roughly 190 kΩ per core). The *exposed* core has a 0.2 mm unfilled-silicone skin that blocks water contact but admits hydrocarbons. The *reference* core has a fluoropolymer or nylon/EVOH barrier jacket. The cores join at the far end, and a thin insulated copper wire returns their midpoint to the stake. Temperature and stretching affect both cores similarly, whereas absorbed hydrocarbon swells only the exposed core and raises its resistance. With fractional imbalance ε = Rₓ/Rᵣ − 1, a nanopower amplifier produces:

I_H = 2 µA × (1 − ε/0.04), limited to ±5 µA.

Healthy cord gives positive current. At ε = 4% the current crosses zero and reverses. For example, 0.3 m of cord rising to 3.7 times its original resistance adds 0.3 × 2.7/20 ≈ 4%. The threshold must be calibrated for each crude.

**Frequency-doubling stake.** A one-metre insulating stake carries printed 2.45 and 4.9 GHz antennas (about 8 dBi each) and two matched, low-saturation-current Schottky diodes in opposed parallel. The pair follows i = 2Iₛ sinh(v/V_T), where V_T = nkT/q. When unbiased, symmetry cancels the second harmonic. With bias current I_b and small microwave amplitude V:

**i₂ω = I_b V² / (4V_T²)**

The doubled signal therefore follows the *sign* of the bias, and saturation current drops out of the equation. Its magnitude still depends on matching, because bias changes diode resistance, so each design needs a calibration curve.

A 32.768 kHz watch crystal divides down to a 128 Hz square wave that repeatedly reverses the selected bias. Analog switches step through five 0.25 s slots with continuous chopping phase:

- **R, reference:** fixed +5 µA, proving the stake is alive.
- **H, hydrocarbon:** bridge current I_H.
- **S, strain:** current from the sum of both core resistances. Sudden changes indicate stretching; slow changes are mostly temperature.
- **C, colour:** the voltage difference between a red-filtered and an unfiltered photodiode facing the soil. Open-circuit photovoltage is logarithmic, so the difference tracks a brightness ratio, largely independent of sunlight strength. It is daytime only and covers a patch of about 0.4 m.
- **Z, zero:** marks the start of the frame.

A stake draws roughly 60 µW (estimate), supplied by a 5 cm² solar cell and a 1.5 F supercapacitor.

**Mast radar.** Eight-metre masts stand every 1.5 km at the right-of-way edge, on alternating sides, and look 750 m in both directions. Each sweeps 2.402–2.482 GHz in 1 ms at up to 36 dBm radiated power, subject to approval. A 4.9 GHz receiver (about 17 dBi antenna) is referenced to the doubled transmit sweep. Doubling the 80 MHz sweep gives a range resolution of c/(4B) = 0.94 m, so stakes 20 m apart separate cleanly. Antennas at 5.5 m and 8 m reduce ground-reflection nulls. The radar's own harmonic leakage and harmonics from rusty fences are not chopped at 128 Hz, so they are rejected.

**Processing.** Every 120 s, for each stake:

1. Range-transform the 4.9 GHz sweeps and select the surveyed range bin.
2. Search ±60 ppm around 128 Hz, then fold the five-slot frame using Z.
3. Compute complex ratios H/R, S/R and C/R. These cancel range, fading and shared path phase.
4. Track R phase between neighbouring stakes. Axial displacement *d* produces 8πd/λ₁, or 0.205 rad/mm at 2.45 GHz.
5. Process the ordinary 2.45 GHz echo for moving targets. Overlapping masts constrain lateral position.

A 15 mm movement also reverses echo phase, but it reverses R and H together. Oil reverses H *relative to R*. This prevents soil movement from being mistaken for a leak.

| Observation | Alert |
|---|---|
| H/R negative in three cycles | Hydrocarbon |
| H and S zero, R present | Cord cut or excavation |
| Neighbour-relative R shift >3 mm for one hour | Ground movement |
| Persistent C/R change | Discoloration |
| Moving target near line >3 min | Encroachment |
| R absent | Damage, obstruction or fault |

**Traceable record.** Commissioning creates a signed manifest containing each stake's GPS position, chainage and baseline ratios. Each alert stores raw range-bin data, a mast photograph for evidence, software version and time. Records are linked by SHA-256 hashes and copied to three locations. Masts relay data radio-to-radio to cellular or satellite gateways. An alert identifies one 20 m segment.

**Cropland variant.** Cord goes below tillage depth, subject to pipeline clearance, and stakes move to field boundaries with segments up to 100 m. Sensitivity falls about fivefold, and location widens to 100 m.

## Physics & Logical Feasibility
At 500 m, free-space loss leaves about −50 dBm at the stake. An estimated 40 dB conversion loss re-radiates −90 dBm, returning about −165 dBm. At 750 m this becomes −175.6 dBm. Favourable ground reflection could add about 5.6 dB, giving 1 dB signal-to-noise in 1 Hz against a −171 dBm/Hz receiver. Twelve seconds of integration per slot gives about 11 dB, enough to decide polarity. Without reflection gain, about 8 minutes of averaging restores this margin.

Oil transport is slower than electronics. Pressurised liquid may reach the cord in hours. Vapour diffusing through 0.9 m of soil may take 3–14 days (estimate). The cord is nevertheless met before oil appears at the surface. Radar measures mainly along-line motion; at maximum range, 50–100 mm of sideways movement may yield only 1 mm of axial change.

## Implementation Readiness & Key Constraints
Components are mature, but the integrated system is currently about TRL 3–4, not YPF's preferred TRL 7. The proposed development budget is $230,000: cord and stake $70,000; radar $90,000; approvals $20,000; pilot $20,000; endurance testing $30,000. About nine months of bench and range work should precede the pilot.

The 8–12-week pilot covers 1.5 km with two masts and 75 segments. Its $20,000 comprises hardware $8,400, installation $5,000, sealed-container tests $2,000, travel and data $3,000, and contingency $1,600. Tests include crude and water doses in sealed soil containers, blind stake displacements, cord cuts, soil-colour changes and staged digging away from the pipe. Success would support TRL 6. Argentine electronics assemblers and pipeline contractors could provide local support.

## Utility & Purpose
The system addresses the interval and access gaps left by YPF's patrols across about 3,100 km. It converts hydrocarbon contact, excavation, movement, soil-colour change and nearby activity into measured signals rather than visual judgments. Operators receive a map segment, supporting evidence and a clear reason for each alert. Patrol crews can then inspect specific locations, while still performing every regulated patrol. Beneficiaries include landowners, rural communities relying on groundwater, response crews and pipeline operators. First deployments should prioritise river approaches, ageing sections, inaccessible terrain and areas with frequent third-party work, followed by full-route installation.

## Potential Applications & Impact
The same cord could monitor flowlines, tank-farm perimeters, fuel depots and remediation sites. Changing the absorbing core could target other chemicals while retaining the doubler, radar and evidence system. Movement-only stakes could watch embankments, railways or mine haul roads.

More broadly, the design offers an enabling pattern for linear infrastructure: put simple, address-free physical modulators on the ground and concentrate computation in shared masts. Open publication would let local manufacturers produce interchangeable cords and stakes. Long-term archives of healthy as well as abnormal readings could improve environmental baselines and incident investigations. The main ripple effect may be a shift from detecting occasional alarms to continuously verifying that every monitored segment remains intact and observable.

## Market/Adoption Feasibility (If Applicable)
Estimated installed cost is $2,030/km: masts $1,130, stakes and cord $550, cord placement $200, and stake placement $150. Full coverage therefore costs about $6.3 million, separate from the development ceiling. It needs approximately 2,070 masts and 155,000 segments, so installation logistics matter more than component supply. Adoption can proceed by section because each mast works independently. Existing right-of-way access, chainage records and control-room mapping systems remain in use. Barriers include landowner consent, radio approval, maintenance and unfamiliarity. Volume cord extrusion and inexpensive microwave chips are the main cost enablers; supplier quotations must confirm these estimates.

## Risk & Counterarguments
Heavy crude may swell silicone weakly; [US5256574](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5256574) reports insensitivity to heavy oils. Test every transported grade, and do not claim coverage for grades that fail. Downward-migrating leaks may reach the cord late. Old contamination can trigger alarms, rodents may cut cords, and vegetation can block echoes. Hills and bends require extra masts. Even shallow ploughing needs pipe location, depth verification and operator permits. ENACOM must approve transmission; the assumed power and 4.9 GHz reception environment require confirmation. Cameras should capture event images only, with restricted retention. The system supplements mandated patrols and existing leak detection until regulators accept otherwise.

## Open Questions & Future Research Directions
Priority questions are how strongly different YPF crudes shift the bridge, how closely the two cores age together, and whether wet saline soil creates false imbalance. Range trials should measure doubler efficiency, ground-reflection variation and vegetation loss across seasons. Blind tests must establish detection probability and false alarms per kilometre-year. An optional geophone could add its small voltage to the diode bias, writing digging vibration onto the doubled echo, but this needs faster chopping. Other work includes biodegradable stake bodies, repairable cord joints, heavy-oil-sensitive polymers and lateral radar positions that improve landslide sensitivity.

## Novelty Threshold Justification
**Medium Novelty.** US5525993 already discloses phase reversal through opposed-diode bias, and [harmonic FMCW ranging](https://pmc.ncbi.nlm.nih.gov/articles/PMC11054317/) is published; neither is claimed as new. The closest pressure-sensing work, a [battery-free harmonic system](https://pmc.ncbi.nlm.nih.gov/articles/PMC7761370/), encodes pressure in phase. New relative to the prior art identified is a distributed exposed/reference hydrocarbon cord whose bridge crossing reverses second-harmonic polarity relative to an in-echo reference, with range supplying chainage. This separates oil, displacement, severance and stake loss within one echo. The combination is non-obvious because displacement normally corrupts phase-coded sensing; here it becomes a separate measurement. Only limited searching supports this assessment.

## References & Prior Art Checks
Findings come from search excerpts, not full-document review. Cited items are linked above. Fibre costs are recalled.

**Prior art searched:**
1. "harmonic radar passive sensor tag second harmonic diode hydrocarbon oil leak detection buried pipeline monitoring patent": Sensors 2018; PMC7761370; [US3564526A](https://patents.google.com/patent/US3564526A/en).
2. "harmonic transponder anti-parallel diode pair bias polarity controls second harmonic phase BPSK modulated harmonic tag sensor FMCW ranging": US5525993; PMC11054317.
3. "hydrocarbon sensing cable conductive silicone carbon black swelling resistance differential reference conductor barrier jacket temperature compensation pipeline leak wireless backscatter": US4631952A; US5341128A; US5256574; [TTK](https://www.ttk.fr/wp-content/uploads/2022/04/TTK_Global_SOLUTIONS-POWER-GENERATION-INDUSTRY_web.pdf).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/hydrocarbon-steered-frequency-doubling-cord-and-radar-masts-for-continuous-oil-pipeline-leak-watch)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-hydrocarbon-steered-frequency-doubling-cord-and-radar-masts-for-continuous-oil-pipeline-leak-watch)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-hydrocarbon-steered-frequency-doubling-cord-and-radar-masts-for-continuous-oil-pipeline-leak-watch)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Hydrocarbon-Steered-Frequency-Doubling-Cord-and-Radar-Masts-for-Continuous-Oil-Pipeline-Leak-Watch.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Hydrocarbon-Steered-Frequency-Doubling-Cord-and-Radar-Masts-for-Contin.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Hydrocarbon-Steered-Frequency-Doubling-Cord-and-Radar-Masts-for-Cont.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/1CP4VvlJpw8V8Bh9r5bAPGFysB1hDEJcYvZFnlg8_kQ)
- [View Implementation Guide on Arweave](https://arweave.net/qQ_jIstT0W_uYWit3sT6_ydCyu-iR9NTABHsKas5jR0)

**Suggested Citation:**
> Unpatentable.org (2026). *Hydrocarbon-Steered Frequency-Doubling Cord and Radar Masts for Continuous Oil Pipeline Leak Watch.* Defensive Publication Series.
> https://unpatentable.org/innovation/hydrocarbon-steered-frequency-doubling-cord-and-radar-masts-for-continuous-oil-pipeline-leak-watch

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Pollution Control",
  "published": "2026-12-28",
  "arweave_main_tx": "1CP4VvlJpw8V8Bh9r5bAPGFysB1hDEJcYvZFnlg8_kQ",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "qQ_jIstT0W_uYWit3sT6_ydCyu-iR9NTABHsKas5jR0",
  "value_unlocked": "$0.35B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
