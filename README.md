# Fantasy Notifier
A Python CLI tool that checks live NFL injury data for your fantasy football lineup and flags injured players before kickoff.

## The Problem
Checking every player on your fantasy roster for last-minute injury updates takes time before games start. This tool checks your entire lineup (or a single player) in one terminal command using live NFL data.

## How It Works
The script reads your roster from `data/lineup.json` (or a player name from the command line), fetches live NFL player data from the Sleeper API, and prints timestamped alerts for any injured players.

![System Diagram](docs/system_diagram.png)

## Tech Stack
- Python 3
- `requests` library
- [Sleeper NFL Players API](https://api.sleeper.app/v1/players/nfl)

## Setup & Usage
```bash
git clone [https://github.com/Imaad110/fantasy-notifier.git](https://github.com/Imaad110/fantasy-notifier.git)
cd fantasy-notifier
pip install -r requirements.txt
```

**Check your full lineup** (edit `data/lineup.json` to change players):
```bash
python3 src/main.py
```

**Check a single player:**
```bash
python3 src/main.py "Jalen Hurts"
```

**Example Output:**
```text
Fetching live NFL injury data...
Injury check (2026-11-28 21:50:31)
Warning: 1 of your players are flagged for injury
- Jalen Hurts (QB, PHI): IR - Calf
```

## Roadmap
- [x] Load lineup from `data/lineup.json`
- [x] Fetch live NFL injury data from Sleeper API
- [x] Print timestamped injury alerts
- [x] Single-player CLI lookup
- [ ] Email or SMS notifications

## Demo

[Project Walkthrough Video](https://drive.google.com/file/d/1ypNquNPTXT4wsVqFNYksBK1acXEKc00p/view?usp=sharing)