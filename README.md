# AWS AI League — Competition Data

Historical competition data from the AWS AI League Agentic Challenge events, across three game formats: **Agentic Maze** (scored dungeon-map runs), **Agentic Football** (head-to-head team knockouts), and **Fine-Tuning** (dataset-and-reward model customisation scored against a baseline).

This repository contains maps, challenge definitions, scoring parameters, and results from past competitions. Use this data to practice strategies, build tools, or study map layouts with the [Community Edition Map Builder](https://github.com/aws-ai-community/ai-league-community-edition).

## Agentic Maze

Scored dungeon-map competitions: navigate a grid, solve challenges, reach the treasure, and optimise your token bonus.

| Event                                                                           | Date           | Maps                       | Details                                                       | Winner    |
| ------------------------------------------------------------------------------- | -------------- | -------------------------- | ------------------------------------------------------------- | --------- |
| [Hero Community Builder](competitions/2026/agentic-maze/Hero-Community-Builder/) | May 2026       | 1 map (10×10, 230s)        | Online leaderboard competition                                | rosscomp1   |
| [London Summit](competitions/2026/agentic-maze/London-Summit/)                   | May 2026       | 1 practice + 3 finale maps | In-person summit with door/key mechanics                      | Josh Bayne   |
| [Bengaluru Summit](competitions/2026/agentic-maze/Bengaluru-Summit/)             | May 2026       | Same as London             | In-person summit (same day as London)                         | TBC   |
| [New York City Summit](competitions/2026/agentic-maze/New-York-City-Summit/)     | June 2026      | 1 practice + finale maps   | In-person summit with dual door/key pairs                     | rosscomp1    |
| [Hong Kong Summit](competitions/2026/agentic-maze/Hong-Kong-Summit/)             | 17 June 2026   | 1 practice + 3 finale maps | First HK summit; same maps as London, +2000 practice treasure | Max Chui   |
| [Washington DC Summit](competitions/2026/agentic-maze/Washington-DC-Summit/)     | June/July 2026 | 1 practice + finale maps   | In-person summit                                              | Rogue   |
| [Virtual APJ](competitions/2026/agentic-maze/Virtual-APJ/)                       | September 2026 | 1 practice + 3 finale maps | Online APJ competition; per-round point overrides             | LozicCode |
| [EMEA Virtual](competitions/2026/agentic-maze/EMEA-Virtual/)                     | September 2026 | 1 practice + 3 finale maps | Online EMEA competition; APJ-style maps, reduced lives        | MarkRoss  |
| [GCR Virtual](competitions/2026/agentic-maze/GCR-Virtual/)                       | September 2026 | 1 practice + 3 finale maps | Online GCR competition; same maps as APJ, no disqualifications | Wood      |
| [LATAM Virtual](competitions/2026/agentic-maze/LATAM-Virtual/)                   | September 2026 | 1 practice + 3 finale maps | Online LATAM competition; same maps as APJ                     | wen       |
| [NAMER Virtual](competitions/2026/agentic-maze/NAMER-Virtual/)                   | September 2026 | 1 practice + 3 finale maps | Online NAMER competition; same maps as APJ                     | amitg     |

## Agentic Football

Head-to-head competitions: build a team of AI agents that compete in live matches, played as a single-elimination knockout bracket.

| Event                                                              | Date           | Format                     | Details                              | Champion         |
| ------------------------------------------------------------------ | -------------- | -------------------------- | ------------------------------------ | ---------------- |
| [Virtual APJ](competitions/2026/agentic-football/Virtual-APJ/)     | September 2026 | 16-team knockout           | Round of 16 → QF → SF → Final        | Snow Halation FC |
| [Virtual EMEA](competitions/2026/agentic-football/Virtual-EMEA/)   | September 2026 | 16-team knockout           | Round of 16 → QF → SF → Final        | Blitz Cougars    |
| [GCR Virtual](competitions/2026/agentic-football/GCR-Virtual/)     | September 2026 | 16-team knockout           | Round of 16 → QF → SF → Final        | Catalyst Bellows |
| [NAMER Virtual](competitions/2026/agentic-football/NAMER-Virtual/) | September 2026 | 16-team knockout           | Round of 16 → QF → SF → Final        | Rosscomp1        |

## Fine-Tuning

Model-customisation competitions: fine-tune a small base model (Bedrock RFT / RLVR, with a training dataset, evaluation dataset, and reward function) to beat a larger baseline model in head-to-head, LLM-as-a-judge evaluation.

| Event                                                          | Date           | Format                        | Details                                              | Winner   |
| -------------------------------------------------------------- | -------------- | ----------------------------- | ---------------------------------------------------- | -------- |
| [Virtual APJ](competitions/2026/fine-tuning/Virtual-APJ/)      | September 2026 | 1 online qualifier + 5 finale rounds | Online win-rate leaderboard; finale 5 double points | chanche3 |
| [Virtual EMEA](competitions/2026/fine-tuning/Virtual-EMEA/)    | October 2026   | 1 online qualifier + 5 finale rounds | Much harder than APJ (0% win rate in R1); finale 5 double points | alexli   |
| [Virtual GCR](competitions/2026/fine-tuning/GCR-Virtual/)      | October 2026   | 1 online qualifier + 5 finale rounds | Prompt-engineering finale on base Nova Pro; finale 5 double points | Scotttt |

## AI League Season Champion

AI League 2026 had a concept of a season champion, defined in the rules as: -

One (1) Season Champion is selected based on the best combined score across
all three tracks. The Season Champion earns qualification to the Grand Finale. In
the event of a tie in combined score, the tiebreaker will be determined as follows,
in order: (i) the entrant with the higher score in Track 3; (ii) if still tied, the entrant
with the higher score in Track 1; (iii) if still tied, the entrant with the higher score in
Track 2.

The 2026 AI LEague Season Champion was rosscomp1 (Ross Williams)

## Alpha Season

The [Agentic Football Alpha Season](https://agenticfootballcup.ai/): a separate, public league season of Agentic Football, played across six leagues (A to F) rather than as an AI League knockout event.

| Event                                           | Date          | Format                     | Details                                                  | Winners                        |
| ----------------------------------------------- | ------------- | -------------------------- | -------------------------------------------------------- | ------------------------------ |
| [Alpha Season](competitions/2026/alpha-season/) | Sept–Oct 2026 | Six-league season, 7 weeks | Leagues A-F, ~70 matches per team, plus 4 special prizes | League winners, see event page |

## re:Invent 2026 Finals
The AWS Agentic Football Cup Grand Finale at re:Invent: groups followed by a 16-team knockout. Like the Alpha Season, it is not an AI League knockout event.
| Event                                                | Date          | Format                                  | Details                                                           | Champion     |
| ---------------------------------------------------- | ------------- | --------------------------------------- | ----------------------------------------------------------------- | ------------ |
| [Grand Finale](competitions/2026/reinvent-finals/)   | 2 Dec 2026    | 8 groups, then 16-team knockout         | 47 teams; R16 → QF → SF → 3rd-place match → Final                 | JPMC-Rogue0  |
## Directory Structure

```
competitions/
└── 2026/
    ├── agentic-maze/                 # Scored dungeon-map competitions
    │   ├── Hero-Community-Builder/
    │   ├── London-Summit/            # Example structure (all maze events follow this pattern)
    │   │   ├── README.md             # Event overview with all maps embedded
    │   │   ├── map.json              # Known practice map
    │   │   ├── map.png               # Practice map rendering
    │   │   ├── finale-1-map.json     # Finale round 1
    │   │   ├── finale-1-map.png
    │   │   ├── finale-2-map.json     # Finale round 2
    │   │   ├── finale-2-map.png
    │   │   ├── finale-3-map.json     # Finale round 3
    │   │   └── finale-3-map.png
    │   ├── Bengaluru-Summit/
    │   ├── New-York-City-Summit/
    │   ├── Hong-Kong-Summit/         # Same maps as London; +2000 practice treasure
    │   ├── Virtual-APJ/              # Online APJ competition (per-round point overrides)
    │   ├── EMEA-Virtual/             # Online EMEA competition (APJ-style maps, reduced lives)
    │   ├── GCR-Virtual/              # Online GCR competition (same maps as APJ, no DQs)
    │   ├── LATAM-Virtual/            # Online LATAM competition (same maps as APJ)
    │   ├── NAMER-Virtual/            # Online NAMER competition (same maps as APJ)
    │   └── ...                       # Additional maze events follow the same structure
    ├── agentic-football/             # Head-to-head team knockout competitions
    │   ├── Virtual-APJ/              # 16-team knockout bracket
    │   │   ├── README.md             # Bracket diagram + per-round results
    │   │   └── bracket.svg
    │   ├── Virtual-EMEA/            # 16-team knockout bracket
    │   │   ├── README.md             # Bracket diagram + per-round results
    │   │   └── bracket.svg
    │   ├── GCR-Virtual/             # 16-team knockout bracket
    │   │   ├── README.md             # Bracket diagram + per-round results
    │   │   └── bracket.svg
    │   └── NAMER-Virtual/           # 16-team knockout bracket
    │       ├── README.md             # Bracket diagram + per-round results
    │       └── bracket.svg
    ├── fine-tuning/                  # Model-customisation competitions (RFT/RLVR vs baseline)
    │   ├── Virtual-APJ/             # Online win-rate qualifier + 5 finale rounds
    │   │   └── README.md             # Scoring explanation + per-round results
    │   ├── Virtual-EMEA/            # Harder EMEA event (0% win rate in R1) + 5 finale rounds
    │   │   └── README.md             # Scoring explanation + per-round results
    │   └── GCR-Virtual/             # Postponed qualifier + prompt-engineering finale on base Nova Pro
    │       └── README.md             # Finale format + per-question results
    ├── alpha-season/                 # Public Agentic Football Alpha Season (not an AI League event)
    │   └── README.md                 # League winners, prizes, top 10 tables, notes
    └── reinvent-finals/              # re:Invent 2026 Grand Finale (groups + 16-team knockout)
        ├── README.md                 # Group tables, knockout results, final order, lessons
        └── bracket.svg
source/
└── agentic-sprites/              # 100×100 PNG sprite assets for all maze tile types
scripts/
└── render_map.py                 # Generate maze map PNGs from map.json using sprites
```

## How to Use

### View maps

Each competition README embeds the rendered map images inline. Click through to the competition links above.

### Render a map image

```bash
pip install Pillow
python scripts/render_map.py competitions/2026/agentic-maze/London-Summit/finale-3-map.json
```

Outputs a PNG in the same directory as the input file. Non-wall tiles are rendered with the normal floor background underneath.

### Load in the Community Edition Map Builder

The `map.json` files are compatible with the Map Builder's import format. Copy the JSON content and use it to visualize and test pathfinding strategies.

## Sprite Assets

The `source/agentic-sprites/` directory contains the 100×100 PNG sprites used in the game:

- `normal.png`, `wall.png`, `treasure.png` — terrain tiles
- `c1.png` through `c43.png` — challenge, coin, hazard, door, and key tiles
- `avatar.png` — player character
- `lives.png`, `time.png` — UI elements

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding competition data.

## License

See [LICENSE](LICENSE) for details.
