# Sports Betting Arbitrage Detection

A Python toolkit for detecting arbitrage opportunities across multiple US sportsbooks using [The Odds API](https://the-odds-api.com/).

## Overview

This project scans real-time odds from major sportsbooks (DraftKings, FanDuel, BetMGM, BetRivers, Hard Rock Bet) to identify arbitrage opportunities where the combined implied probabilities are less than 100%, guaranteeing profit regardless of outcome.

## Features

- **Two-Way Arbitrage Scanner** (`main.py`) - Scans all market types (moneylines, spreads, totals) for NFL and MLB
- **Player Props Scanner** (`market.py`) - Specialized scanner for player prop markets (passing yards, rushing yards, strikeouts, etc.)
- **Email Alert Bot** (`alert_bot.py`) - Continuous monitoring daemon that sends email alerts when opportunities are found
- **Stake Calculator** (`checker.py`) - Utility to calculate optimal stake distribution for a given arbitrage

## Requirements

- Python 3.9+
- [The Odds API](https://the-odds-api.com/) key

## Installation

1. Clone the repository:
```bash
git clone https://github.com/rammuthurangan/arbitrage.git
cd arbitrage
```

2. Create a virtual environment and install dependencies:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install requests python-dotenv pandas numpy
```

3. Create a `.env` file with your API key:
```env
ODDS_API_KEY=your_api_key_here

# For alert_bot.py (optional)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
EMAIL_FROM=your_email@gmail.com
EMAIL_TO=recipient@example.com
```

## Usage

### Scan All Markets for Arbitrage

```bash
python main.py
```

Scans NFL and MLB for two-way arbitrage opportunities across all available markets. Outputs results to console and saves profitable opportunities to `two_way_arbs_upcoming_american.csv`.

### Scan Player Props Only

```bash
python market.py
```

Focuses specifically on player prop markets (passing yards, rushing yards, receptions, strikeouts, etc.). Outputs to `player_prop_arbs.csv`.

### Run Continuous Alert Bot

```bash
python alert_bot.py
```

Polls the API every 30 seconds and sends email alerts when arbitrage or near-arbitrage opportunities are detected.

### Calculate Stakes for Known Odds

```python
from checker import print_stakes_and_profit
print_stakes_and_profit(+235, -225, 100)  # odds_a, odds_b, bankroll
```

## Configuration

Key settings in `main.py` and `market.py`:

| Variable | Description | Default |
|----------|-------------|---------|
| `BANKROLL` | Total amount to distribute across bets | `100` |
| `SPORTS` | Sports to scan | `["americanfootball_nfl", "baseball_mlb"]` |
| `BOOKS` | Sportsbooks to include | `"betmgm,betrivers,draftkings,hardrockbet,fanduel"` |
| `DAYS_FROM` | How far ahead to look for events | `7` |
| `NEAR_ARB_MAX_S` | Threshold for "near-arb" detection | `1.02` |

## Output Format

CSV files include:
- Event details (sport, time, matchup)
- Market information (type, line/point)
- Both sides of the bet (odds, book, deep link)
- Calculated stakes for each leg
- ROI percentage and guaranteed profit

## How It Works

1. **Event Discovery** - Fetches upcoming events from The Odds API
2. **Market Enumeration** - Discovers all available markets for each event
3. **Odds Collection** - Retrieves current odds from configured sportsbooks
4. **Arbitrage Detection** - Calculates combined implied probability (S = 1/odds_a + 1/odds_b)
   - If S < 1.0: Arbitrage exists (guaranteed profit)
   - If S < 1.02: Near-arbitrage (close to profitable)
5. **Stake Calculation** - Computes optimal bet distribution for equal payout on either outcome

## Supported Markets

### Game Markets
- Moneylines (h2h)
- Point spreads
- Game totals (over/under)

### Player Props (NFL)
- Passing yards, attempts
- Rushing yards, attempts
- Receiving yards, receptions
- Touchdowns, field goals, kicking points

### Player Props (MLB)
- Batter hits, total bases, RBIs, runs, walks
- Pitcher strikeouts, outs, earned runs, hits allowed

## License

MIT
