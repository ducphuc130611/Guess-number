The game is made by me with Python.(Copy in Maingame and use it in Python)

## 📖 Introduce
Number RPG is a single-file Python desktop strategy and role-playing game built with Tkinter. What begins as a classic number-guessing challenge evolves into a full-featured progression RPG and local multiplayer party arena—starting every player, forge elemental weapons, evolve companions, conquer multi-phase bosses, and battle friends on the same computer.

## ✨ Core Features

### 👥 Local Multiplayer Hub (2–6 Players on One PC)
* **Multi-Profile Save System:** Create independent player accounts on the same machine (`number_rpg_v10_master.json`), each preserving its own Coins, Gems, weapons, armor, pets, and win records, complete with an internal Leaderboard.
* **4 Multiplayer Game Modes:**
  * ⚔️ **Deathmatch Guessing (FFA Coin Wager):** 2–6 players ante into a shared prize pot. Guessing too far off deals HP damage; the player who finds the secret number—or the last survivor standing—takes the entire pot.
  * 💣 **Time Bomb (Hot Potato):** Each guess narrows the safe range (`[Min - Max]`), forcing the next player into a tighter corner. Guessing the exact bomb number eliminates that player until one champion remains.
  * 🤝 **Co-op Boss Raid:** 2–6 players team up against a scaled Raid Boss, bringing their personal elemental weapons, gear upgrades, and active abilities into a shared battle.
  * 🕵️ **Secret Cipher Duel (1v1):** Player 1 sets a hidden target number (1–500) while Player 2 attempts to crack the code within 10 turns.
* **🃏 PvP Sabotage Cards:** Spend Coins mid-match to deploy tactical interference—Blind (hides the next player's directional hint), Reverse (inverts Higher/Lower clues), or Scanner (narrows the target range).

### ⚔️ Solo RPG Progression & Combat
* **5-Element Counter System:** Switch weapon affinities between Fire, Water, Wood, Lightning, and Shadow to exploit elemental weaknesses (+50% DMG) or avoid unfavorable matchups (-25% DMG).
* **10 Tiered Bosses & Enraged Phase 2:** Battle from the starter Apprentice Caterpillar (1–20) up to the Void Demon Emperor (1–25,000). Below 50% HP, bosses enter Phase 2, raising parity shields (requiring Even or Odd guesses to break) and unleashing unique skills like number shifting, sensor blindness, rage freeze, and hint inversion.
* **Endless Tower, Smart AI Arena, Forge & Gacha:** Climb infinitely scaling tower floors, wager Coins against a binary-search AI bot, mine ores and gems from scratch, upgrade weapons/armor/crit rings, open Gacha chests, and Rebirth for permanent multipliers.
* **3-Stage Evolving Companions:** Adopt, feed, and evolve four distinct pet species—Fortune Cat, Nine-Tailed Fox, Oracle Owl, and Azure Dragon—each providing passive turn effects and cooldown-based active skills.

## 📜 Update History
* **v1.0 – v4.0 (Core Foundation):** Established the classic number-guessing loop, proximity damage mechanics ("Hot/Warm/Cold"), starter coin economy, basic shop consumables, and initial boss battles.
* **v5.0 – v7.0 (RPG Expansion):** Introduced the 10-boss roster, Blacksmith weapon/armor/crit forging, Endless Tower mode, binary-search AI wagering, and persistent JSON save files.
* **v8.0 (Progression & Economy Overhaul):** Added zero-coin start mining mechanics, Gem socketing, daily quests, Gacha treasure chests, Rage gauge ultimates (Heavenly Thunder), and the Rebirth prestige system.
* **v9.0 (Elemental & Beast Evolution Update):** Implemented the 5-Element type advantage matrix, Boss Phase 2 parity locks, 3-stage evolving Pets with active battle skills, and fixed Tkinter button cursor initialization errors.
* **v10.0 (Ultimate Multiplayer & Single-File Architecture):** Unified the entire codebase and save database into a single-file engine supporting 2–6 local player profiles, an internal Leaderboard, PvP Sabotage Cards, and four multiplayer modes (FFA Deathmatch, Time Bomb, Co-op Boss Raid, and 1v1 Secret Cipher Duel).
* **v10.1 (Compact Responsive UI Redesign):** Redesigned the interface into a laptop-friendly 980x600 layout and pinned the input/action bar directly beneath the battle HP canvas so controls remain visible on all screen resolutions.
