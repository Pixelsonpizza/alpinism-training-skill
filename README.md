# Alpinism Training — A Claude Skill

A comprehensive Claude skill for **high-altitude mountaineering and alpinism preparation**, covering physical training, periodization, altitude physiology, and mental preparation.

Built from the methodology of **Steve House, Scott Johnston, and Kilian Jornet** — the reference works for mountain athletes:
- *Training for the New Alpinism* (House & Johnston, 2014)
- *Training for the Uphill Athlete* (House, Johnston & Jornet, 2019)

## What This Skill Does

Helps you build periodized training plans for any mountaineering objective — from Mont Blanc to Aconcagua to Everest. It guides Claude through:

1. **Assessment** of athlete and objective
2. **Periodization** — Transition → Base → Specific → Taper → Expedition
3. **HR zone calibration** with AeT/AnT testing
4. **Strength protocols** progressing General → Max → Muscular Endurance
5. **Altitude strategy** with acclimatization rules and AMS/HACE/HAPE protocols
6. **Mental preparation** — suffer tolerance, fear management, summit decisions
7. **Nutrition** for training, expeditions, and fat adaptation
8. **Recovery** and overtraining prevention

## How to Use

### Trigger phrases

The skill activates automatically when you mention:
- A mountaineering objective ("I want to climb Denali", "training for Aconcagua")
- General training terms ("alpinism", "uphill athlete", "ski mountaineering training")
- Specific concepts ("altitude preparation", "AeT testing", "expedition nutrition")

### Example prompts

```
I want to climb Aconcagua in February 2027. Build me a training plan.

What's my Aerobic Threshold and how do I test it?

How should I structure strength training in the base phase
of a 24-week buildup for a 6,000m peak?

I'm going to Everest in 2 years. Where should I start?

How do I prepare mentally for the summit-night fear on a big peak?
```

## Installation

### Option 1: Clone directly into Claude's skills directory

```bash
# macOS / Linux
git clone https://github.com/Pixelsonpizza/alpinism-training-skill \
  ~/.claude/skills/alpinism-training

# Windows (PowerShell)
git clone https://github.com/Pixelsonpizza/alpinism-training-skill `
  $HOME\.claude\skills\alpinism-training
```

### Option 2: Manual install

1. Download or clone this repository
2. Copy the entire folder into `~/.claude/skills/alpinism-training/`
3. Restart Claude Code

The skill registers automatically. Type `/skills` in Claude Code to verify it appears.

## Repository Structure

```
alpinism-training/
├── SKILL.md                              # Main entry point — workflow + principles
├── README.md                             # This file
├── LICENSE                               # MIT
└── references/                           # Loaded on demand by Claude
    ├── periodization.md                  # Phases, mesocycles, buildup durations
    ├── hr-zones.md                       # Z1-Z5 system, AeT/AnT testing
    ├── strength-protocols.md             # General → Max → Muscular Endurance
    ├── altitude.md                       # Physiology, acclimatization, AMS/HACE/HAPE
    ├── mental-preparation.md             # Suffer tolerance, fear, decisions
    ├── nutrition.md                      # Training & expedition nutrition, fat adaptation
    ├── recovery.md                       # Sleep, RHR/HRV, overtraining
    ├── objective-profiles.md             # Aconcagua, Denali, Everest, Mont Blanc, etc.
    └── assessment-protocols.md           # Field tests, benchmarks, readiness criteria
```

The skill uses **progressive disclosure** — `SKILL.md` is loaded on activation, and reference files are loaded only when their specific topic comes up. This keeps token usage low while preserving deep expertise.

## What This Skill Is NOT

- **Medical advice.** Get cleared by a sports physician before any serious training, especially over 40 or with cardiovascular history.
- **A replacement for a guide.** For serious objectives (6,000m+ peaks, technical alpine routes), hire a qualified mountain guide. A written plan cannot substitute for experience.
- **A substitute for the books.** Both books are worth reading in full. The skill is a working framework, not a complete reference.

## Contributing

Issues and pull requests welcome. Particularly useful contributions:
- Additional objective profiles (specific peaks not yet covered)
- Region-specific guidance (Patagonia, Pakistan Karakoram, etc.)
- Technical climbing additions (the skill is currently weighted toward walking peaks)
- Translations

## Credits

- **Steve House, Scott Johnston, Kilian Jornet** — for writing the books that made this synthesis possible
- The original methodology belongs to them. This skill is an interpretive framework, not a substitute for their work.

## License

MIT — see [LICENSE](LICENSE)

## Acknowledgments

Built with [Claude Code](https://claude.com/claude-code) using the Claude Agent SDK.

---

*The mountain is indifferent to your preparation. Train anyway.*
