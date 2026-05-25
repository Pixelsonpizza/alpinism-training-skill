---
name: alpinism-training
description: Build comprehensive physical and mental training plans for high-altitude mountaineering and alpinism. Use when a user is preparing for any mountaineering objective (peaks above 3,000m, multi-day climbs, expedition mountaineering, ski mountaineering, mountain running) and needs periodization, training prescriptions, altitude preparation, strength protocols, nutrition guidance, mental preparation, or assessment of readiness. Trigger phrases include "alpinism", "mountaineering training", "altitude preparation", "expedition training", "training for [peak name]", "uphill athlete", "ski mountaineering training", "vertical kilometer training".
---

# Alpinism Training

This skill builds training plans for mountaineering objectives using the methodology of Steve House, Scott Johnston, and Kilian Jornet — synthesized from *Training for the New Alpinism* (House & Johnston, 2014) and *Training for the Uphill Athlete* (House, Johnston & Jornet, 2019). These are the reference works for high-altitude athletic preparation.

## Core Philosophy

Alpinism is an **endurance sport with technical and mental demands at altitude**. Success on big mountains is determined more by aerobic capacity, fatigue resistance, and mental resilience than by raw strength or speed. The single most important predictor of altitude performance is **aerobic threshold (AeT)** — the highest pace sustainable on fat metabolism.

**The three immovable principles:**

1. **Continuity** — Training must be uninterrupted. A week off costs two weeks of fitness. Plan around life and injuries to never stop entirely.
2. **Gradualness** — Volume and intensity rise slowly. Big jumps cause injury and overtraining. The body adapts in months, not weeks.
3. **Modulation** — Load and recovery cycle. The classic structure is 3 weeks progressive load → 1 week recovery (mesocycle).

**The volume rule:** 75–80% of all training time must be in Zone 1 (aerobic base). This feels too easy. That is the point. Intensity cannot substitute for volume — they build different physiological adaptations.

## When to Use This Skill

Invoke when the user:
- Names a mountaineering objective and asks how to prepare
- Asks about altitude training, acclimatization, or AMS prevention
- Wants periodized training for a multi-month buildup
- Asks about specific protocols: AeT/AnT testing, max strength for mountains, muscular endurance, taper, recovery
- Mentions specific peaks (Everest, Aconcagua, Denali, Mont Blanc, Cho Oyu, Manaslu, Elbrus, etc.) or routes (Normal Route, Cassin Ridge, etc.)
- Asks about mental preparation for fear, suffering, summit decisions
- Wants to evaluate readiness for an objective
- Asks about expedition nutrition, gear, weight loss/gain strategies

Do NOT use for:
- General fitness or weight loss (use fitness-coach instead)
- Pure rock climbing without alpine context (use a climbing-specific skill)
- Trail running unrelated to mountain objectives (use a running skill)

## Workflow

### Step 1: Assess the Objective

Before any training prescription, understand the objective. Ask if not provided:

- **Peak / route / objective**
- **Date** (how many weeks until departure)
- **Altitude reached** (3,000–4,500m alpine / 4,500–6,000m high altitude / 6,000–8,000m very high / above 8,000m extreme)
- **Duration of effort** (single-day climb / multi-day push / 2–4 week expedition)
- **Technical demands** (walking, glacier travel with rope, AI/WI grade, rock pitches)
- **Self-supported or guided / porters**
- **Pack weight expected**

### Step 2: Assess the Athlete

Required data:
- **Age, weight, sex**
- **Resting heart rate** (a key fitness indicator)
- **Max heart rate** (tested, not formula — formulas are unreliable)
- **Current training volume** (hours/week, modalities)
- **Mountaineering experience** (highest altitude reached, longest day, technical level)
- **Strength markers** (pull-ups, squat load, weighted box step-ups)
- **Recent injury history**
- **Available equipment** (gym, hills, treadmill, stairs)
- **Available time per week**
- **Sleep, nutrition, life stress**

If any of these are missing and the athlete has not provided them, **ask before prescribing**. A plan built without this data will be generic and likely wrong.

### Step 3: Build the Plan

Apply the framework in **references/periodization.md**. The standard structure for a major mountaineering objective (16–36 weeks out):

```
TRANSITION (2–4 weeks) → BASE (8–16 weeks) → SPECIFIC (4–8 weeks) → TAPER (2–3 weeks) → EXPEDITION
```

Each phase has distinct goals, session types, intensity distribution, and strength emphasis. Load `references/periodization.md` for the detailed phase-by-phase prescription.

### Step 4: Calculate HR Zones

Use the House/Johnston 5-zone system from `references/hr-zones.md`. Calculate from tested Max HR (not 220-age). Always include the AeT/AnT test protocol so the athlete refines their zones over time.

### Step 5: Specify Strength Training

Strength periodizes alongside endurance. Phases progress: **General Strength → Max Strength → Muscular Endurance**. Load `references/strength-protocols.md` for full session designs by phase.

### Step 6: Address Altitude

For any objective above 4,000m, include altitude-specific guidance from `references/altitude.md`: physiology, acclimatization rules ("climb high, sleep low" and the Soviet system), AMS recognition, pre-acclimatization options (hypoxic tent, altitude chambers, build-up climbs).

### Step 7: Mental Preparation

For any serious objective, include mental training from `references/mental-preparation.md`. Topics: handling fear and suffering, summit decision-making, visualization, partner dynamics, training the discomfort tolerance.

### Step 8: Nutrition

Prescribe training-day nutrition, fueling protocols (30–60g carbs/hr depending on intensity), fat adaptation strategies, and expedition-specific nutrition (appetite loss at altitude, gel reliance above 6,000m, hydration). Load `references/nutrition.md`.

### Step 9: Recovery and Warning Signs

Include overtraining indicators, RHR monitoring, sleep prioritization, and the rule: when in doubt, rest more, not less. See `references/recovery.md`.

## Critical Rules to Apply

1. **Test, don't guess Max HR.** A maximal-effort uphill running test under medical clearance is the only reliable method. Formula-based estimates are typically off by 10–20 bpm.

2. **Never skip the AeT test.** The aerobic threshold defines Z1 and is the most actionable number. If nose breathing fails below 75% of Max HR, the athlete has Aerobic Deficiency Syndrome and needs MORE Z1 volume, not less.

3. **Avoid Z2 ("no man's land").** The 5–10 bpm band just above AeT is too hard to be easy and too easy to be hard. Time spent here builds fatigue without aerobic gains. Train below it or above it.

4. **Specificity wins.** Loaded uphill hiking is the most specific training for walking peaks. The closer training looks like the climb, the better. From 8 weeks out, every Saturday session should resemble the objective.

5. **Recovery is training.** Adaptation happens during rest. A plan without scheduled easy weeks is a plan that will end in injury or stagnation.

6. **The aerobic base ceiling determines altitude performance.** At 6,000m, usable VO2max drops ~50%. A 60 ml/kg/min sea-level VO2max becomes 30 ml/kg/min. Only a massive aerobic base allows function at that level.

7. **Strength is permission, not performance.** Adequate strength prevents injury and supports the carry. Beyond adequate, more strength rarely helps and can hurt by adding mass.

8. **Pre-expedition: never train hard the last 2–3 weeks.** Supercompensation requires reduced load. Athletes who train hard up to departure arrive fatigued and underperform.

## Output Format

When delivering a plan, structure it as:

```
# [Objective] Training Plan — [Athlete Name]

## Athlete Profile
[Key metrics]

## Heart Rate Zones
[Calculated zones with AeT test instructions]

## Periodization Overview
[Phases with dates and weekly hours]

## Phase-by-Phase Weekly Templates
[For each phase: weekly schedule with day/session/duration/details]

## Strength Protocols
[General → Max → Muscular Endurance with sets/reps/rest]

## Altitude Strategy
[Acclimatization plan, AMS protocols, build-up climbs]

## Nutrition
[Daily targets, fueling, expedition-specific]

## Mental Preparation
[Visualization, suffer tolerance, decision frameworks]

## Metrics to Track
[Weekly indicators]

## Warning Signs
[Overtraining, when to reduce]

## Sources
Training for the New Alpinism (House & Johnston, 2014)
Training for the Uphill Athlete (House, Johnston & Jornet, 2019)
```

## Reference Files

Load these as needed based on the user's question. Do not load all of them at the start — use progressive disclosure.

- **`references/periodization.md`** — Full periodization framework, mesocycle structure, phase prescriptions
- **`references/hr-zones.md`** — Zone definitions, AeT/AnT testing, "no man's land", lactate vs. HR
- **`references/strength-protocols.md`** — General Strength, Max Strength, Muscular Endurance with full exercise specs
- **`references/altitude.md`** — Altitude physiology, acclimatization strategies, AMS/HACE/HAPE, pre-acclimatization
- **`references/mental-preparation.md`** — Suffer tolerance, fear management, summit decisions, visualization
- **`references/nutrition.md`** — Training nutrition, fat adaptation, expedition nutrition, supplements
- **`references/recovery.md`** — Recovery science, overtraining, RHR monitoring, sleep
- **`references/objective-profiles.md`** — Specific demands of common objectives (Aconcagua, Denali, Mont Blanc, Everest, etc.)
- **`references/assessment-protocols.md`** — Field tests for AeT, AnT, strength benchmarks, readiness benchmarks

## Anti-Patterns to Avoid

- **Generic "Couch to Summit" plans.** Every plan must be calibrated to the athlete's actual fitness, age, experience, and life context.
- **Excessive intensity.** Beginners almost universally train too hard. The fix is more Z1, not more intervals.
- **Ignoring strength.** Endurance alone produces a weak athlete who breaks under pack weight.
- **Ignoring the mental dimension.** Physical fitness gets you to high camp. Mental fitness gets you to the summit.
- **Rigid adherence to written plans.** The plan must adapt to recovery state, weather, and life. Teach the athlete to listen to RHR, mood, motivation.
- **Treating altitude as separate.** Altitude prep is woven into everything — aerobic base, nutrition, mental preparation. It is not a bolt-on phase.

## When to Refer Elsewhere

Suggest the user see a sports medicine doctor or coach if:
- Age 50+ starting serious training without medical clearance
- Any cardiac symptoms (chest pain, syncope, palpitations under load)
- Pre-existing conditions affecting altitude (sickle cell, pulmonary hypertension)
- Recent serious injury or surgery
- The objective is genuinely extreme (8,000m peaks, technical alpine routes) and the athlete is inexperienced — a guide and coach are essential, not just a written plan
