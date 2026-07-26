# Shotwave

A 2D shooting game for PC (Windows & Linux), built in Unity. Players choose from multiple characters, fight through progressively challenging levels, unlock abilities, and compete for the top spot on the global scoreboard.

## 🎮 Game Overview

**Shotwave** is a level-based 2D shooter where players advance through unique stages, each with its own enemies, environments, and challenges. Progressing through the game unlocks new abilities and upgrades that let players adapt their playstyle as difficulty increases.

## ✨ Features

- Playable on PC via keyboard and mouse
- 4 selectable characters, each with distinct appearance and stats
- Multiple levels, each with unique layouts, enemies, and objectives
- Unlockable abilities with individual effects and requirements
- Health system with damage, healing pickups, and Game Over state
- AI-controlled enemies that detect and attack the player
- Pause, restart, and per-level menu options
- Save/load system for player progress
- Adjustable in-game sound and settings
- Player accounts with login/registration and persistent scoreboards (kills, deaths, rank, score, level)
- Admin panel for managing users, characters, and abilities

## 🛠️ Tech Stack

- **Unity** (C#) — game engine and gameplay logic
- **Relational database** — player accounts, characters, abilities, and scoreboard persistence

## 📁 Project Structure

```
Shotwave/
├── game.unitypackage           # Unity project package (assets, scripts, scenes)
├── docs/
│   ├── use_case_diagram.pdf     # Use case diagram (player/admin/new user actions)
│   ├── erd.png                   # Entity-relationship diagram
│   ├── storyboard.pdf            # Level and UI storyboard
│   └── Shotwave-design-doc.docx  # Game design document
```

## 🧩 Design & Documentation

This repository includes the full design documentation produced during development:

- **Use Case Diagram** — outlines player, new-user, and admin interactions (register, log-in/out, select character, start game, check scoreboard, manage content, etc.)
- **Entity-Relationship Diagram (ERD)** — models the `player`, `character`, `ability`, `scoreboard`, and `admin` entities and their relationships
- **Storyboard** — visual mockups of the login screen, character selection, gameplay (levels, guns, effects), and settings menu

## 🚀 Getting Started

### Prerequisites

- [Unity Hub](https://unity.com/download) with a compatible Unity Editor version
- A MySQL/MariaDB-compatible database (for account, character, and scoreboard data)

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/shotwave.git
   ```
2. Import `game.unitypackage` into a new or existing Unity project via **Assets → Import Package → Custom Package**.
3. Set up the database using the schema described in the ERD (`player`, `character`, `ability`, `scoreboard`, `admin`, and the `ability-unlock` join table).
4. Configure the game's database connection settings, then open the project in Unity and press **Play**.

## 👥 Authors

- Ahmad Haidar
- Bassel Jahamy

## 📄 License

This project is open source and available for personal or educational use. Add a license of your choice (e.g. MIT) if you plan to share it publicly.
