# Pat's Fantasy Sports Team Cruncher 🏉

Personal fantasy sports lineup cruncher for building custom AFL teams using my own rules, data, and strategy.

> Instead of relying on public optimizers, this project lets me experiment with my own ideas, projections, and constraints to build lineups that match how *I* like to play.

---

## 🔍 Overview

Pat's Fantasy Sports Team Cruncher is a **personal AFL fantasy lineup builder**.  

The goal is to:

- Pull in AFL stats from trusted data sources
- Apply custom projections, rules, and constraints
- Generate lineups that fit my style of play (not just what everyone else is doing)
- Provide a simple **web-based UI** similar to a “cruncher” tool

This is **not** intended to be a public product (at least initially) – it’s mainly for experimentation, learning, and sharpening my fantasy process.

---

## ✨ Current & Planned Features

**MVP (AFL-focused)**
- Import historical and live AFL stats from third-party APIs / sites
- Basic player pool view (salary, position, team, recent form, etc.)
- Simple rule-based filters (e.g. min/max salary, team stack rules, position constraints)
- Generate valid lineups under salary cap and structure constraints
- Save/export lineups for use in fantasy platforms

**Future Ideas**
- Custom projection engine (blend of raw stats, form, matchup, and my own weights)
- Advanced constraints (ceilings/floors, ownership fades, stacks, correlation rules)
- Scenario testing (e.g. “what if this player smashes?” lineups)
- Multi-sport support (NRL, NBA, etc.) once AFL is solid
- Simple “strategy profiles” so I can quickly switch between playing styles

---

## 🧠 Philosophy

This project is built around a few principles:

- **My reasoning, my edge** – use my own ideas rather than copying public models.
- **Transparency** – understand *why* lineups are created, not just see an output.
- **Learning by building** – use the project to improve both my coding and fantasy skills.

---

## 🧱 Tech Stack (Planned / WIP)

This may evolve as I build, but the rough direction:

- **Language:** Python
- **Backend/API:** TBD (likely FastAPI or Flask)
- **Frontend/UI:** TBD (options: simple React app, Streamlit, or similar)
- **Data:** Third-party stats APIs and sites (e.g. SportsDataIO, Stats By Jaiden, others)
- **Storage:** Local files or a simple database (e.g. SQLite/PostgreSQL) for now

I’ll update this section as the stack solidifies.

---

## 📊 Data Sources

Planned / possible data sources include:

- [SportsDataIO](https://sportsdata.io/) – AFL stats API
- [Stats By Jaiden](https://statsbyjaiden.com.au/) – advanced AFL stats
- Other AFL stats sites as needed

> **Note:** All data usage will respect each provider’s terms of service.  
> This project is not affiliated with any data provider, the AFL, or any fantasy platform.

---

## 🚀 Getting Started

> ⚠️ **Early days** – setup will be rough and will change as I build. This is mainly here as a scaffold.

1. **Clone the repo**

   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
