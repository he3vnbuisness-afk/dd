<div align="center">

![HackClubbieHakari Banner](https://placehold.co/1000x300/171a21/66c0f4?text=HackClubbieHakari+%E2%80%94+The+Slack+Economy+%26+Casino+Bot)

# 🎰 HackClubbieHakari

**An economy and gambling Slack bot that is totally not rigged.**  
*P.S I do not support Gambling,Do not gamble until you are 21+.This is a realistic simulation of a capitalist system.*

[![Built for Hack Club](https://img.shields.io/badge/Built%20for-Hack%20Club-ec3750?style=for-the-badge&logo=hackclub&logoColor=white)](https://hackclub.com)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Slack Bolt](https://img.shields.io/badge/Slack-Bolt%20API-4A154B?style=for-the-badge&logo=slack&logoColor=white)](https://api.slack.com)

</div>

---

### How and Why I built it
I built Hakari using Slack bolt library or framework on python and i used sqlite as a database and everyone keeps breaking it... I built it to add in a bit of fun to the channels of Slack and teach people about the economy of the living world.

---

### What it can do....

#### Games like roulette
![Casino & Roulette Screenshot](https://placehold.co/900x350/1b2838/ffffff?text=Screenshot:+Blackjack+Buttons+%26+Live+Shared+Roulette+Table)

Play private games against the house where only you can see the outcome, or start shared tables where the whole channel can jump in before the wheel spins. In **Roulette**, the first bet opens a live table and anyone else has 15 seconds after the last bet (up to 60 seconds total) to place their own chips before everyone gets paid out simultaneously.

* **Blackjack (`/blackjack <bet>` or `/blackjack @user [bet]`):** Beat the dealer without busting over 21 using interactive **Hit**, **Stand**, and **Double Down** buttons. Standard wins pay 2x, hitting 21 pays 3x, and a natural blackjack pays 5x—or challenge another user head-to-head.
* **Slots (`/slots <bet>`):** Spin three reels for instant payouts, including 1x returns on pairs and big multipliers for triple matches.
* **Shared Roulette (`/roulette <bet> <space>`):** Bet on `red`, `black`, `odd`, `even`, `1-18`, or `19-36` for 2x payouts, or go for columns (`1st`, `2nd`, `3rd`) and exact numbers.
* **High-Stakes Classics:** Test your luck with `/higher-lower` and `/russian-roulette` for rapid-fire risk and reward.

#### Economy, Heists & PvP Duels
![Economy & Shop Screenshot](https://placehold.co/900x350/1b2838/ffffff?text=Screenshot:+Balance,+Robbery+Heists+%26+Item+Shop)

Keep your cash moving—money sitting in your wallet can be stolen at any time, while funds stored in your bank stay completely safe from robbers.

* **Banking & Transfers:** Check cash, bank, and net worth with `/balance [@user]`, secure your funds with `/deposit <amount|half|all>`, pull cash out with `/withdraw <amount|half|all>`, or send coins to friends with `/give @user <amount>`.
* **Earning & Crime:** Work a safe shift every 60 seconds with `/work` for 100–350 coins, or risk `/crime` for a 60% shot at 200–900 coins (getting caught costs a 10–20% fine, min 25, max 2,000). Feeling bold? Use `/rob @user` (requires 100+ cash) for a 50% chance to steal 40–90% of their wallet—or pay them 15–30% of yours if you fail.
* **Head-to-Head PvP:** Challenge workspace members to `/rps @user [bet]` (Rock Paper Scissors) or `/ttt @user [bet]` (Tic Tac Toe with an interactive square-picker dropdown). The winner takes 2x the bet. Need a tiebreaker? Run `/roll [max]` or `/roll pizza, more pizza, pineapple`.
* **Item Shop:** Browse perks and items with `/catalog [item]`, purchase gear with `/buy <item> [amount]`, and manage your stash via `/inventory` and `/use <item> [amount]`.



### 🛠️ How I Built It & How to Run It

#### Tech Stack & Architecture
HackClubbieHakari is built in Python using the **Slack Bolt** framework with Socket Mode for real-time slash commands, button clicks, and dropdown menus. The codebase is split into clean modules:
* `economy.py` & `database.py` — Handles wallets, bank storage, suffix parsing (`k` through `y`), anti-snowball payout scaling, and automated backups (`backup.py`).
* `games.py` & `ui.py` — Powers solo games, shared multiplayer roulette timers, PvP state management, and Slack Block Kit interactive components.
* `shop.py`, `commands.py`, `help.py`, & `admin.py` — Manages the item catalog, command routing, `/ecohelp` guides, and server admin controls.

#### Running Locally
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/HackClubbieHakari.git](https://github.com/YOUR_USERNAME/HackClubbieHakari.git)
   cd HackClubbieHakari
