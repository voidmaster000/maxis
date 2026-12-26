<p align="center">
  <img src="resources/public/favicon.png" alt="Maxis Logo" width="200"/>
</p>

# Maxis - Discord Bot

[![Python](https://img.shields.io/badge/Python-3.13-blue.svg)](https://www.python.org/downloads/)
[![discord.py](https://img.shields.io/badge/discord.py-2.7-blue.svg)](https://github.com/Rapptz/discord.py)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Maxis is a multi-purpose Discord bot built with `discord.py`, with economy, moderation, utility, and interactive features.. This bot is the successor to [UnknownBot-latest](https://github.com/UnknownCoder56/UnknownBot-latest), providing improved functionality and modern slash command support.

## Features

### Utility

- Help system with a category selector, top-level `/help`
- Bot/server/user information commands
- Custom auto-replies for message content triggers
- Math expression calculator
- Text-to-image generation (`Pillow`)
- Currency conversion via ExchangeRate API
- Color generation tools (`/image makecolor`, `/image randomcolor`)
- Rock-Paper-Scissors (choice or interactive buttons)

### Economy

- Balance tracking and money transfer
- Work/rob/daily/weekly/monthly reward commands with cooldowns
- Server and global leaderboards
- Inventory + shop + buy/use item flow
- User setting support for passive mode and bank DM notifications

### Moderation

- Kick, ban, unban
- Mute, unmute
- Warn, clearwarns, getwarns
- Clear messages and channel nuke

### AI

- Chat with a per-user, per-channel memory (`/ai chat`, `/ai ask`, `/ai reset`)
- Image generation with a chosen aspect ratio (`/ai image`)
- Model chosen per command from the live catalogue, offered by autocomplete
- Daily per-user and bot-wide caps, a cooldown, and a moderation pass before
  any image is paid for

### Web

- FastAPI web server (`/`) showing online status + invite button

## Development

```bash
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt -r requirements-dev.txt

.\venv\Scripts\python.exe -m ruff check    # lint
.\venv\Scripts\python.exe -m ruff format  # format (same config, one tool)
.\venv\Scripts\python.exe -m pyright       # type check
.\venv\Scripts\python.exe -m pytest        # tests
.\venv\Scripts\python.exe -m pytest --cov=bot --cov-report=term-missing
```

`pyproject.toml` points `pyright` and `ruff` at `./venv`, so both resolve the
same discord.py the bot actually runs against rather than any other install on
the machine. `requirements.txt` is pinned to the versions in `./venv`;
`requirements-dev.txt` pins the tools above. Ruff lints and formats, so the
formatting and the import order come out of one config and cannot disagree.

The tests run offline. Nothing touches Discord, MongoDB or the network:
commands are driven through the stand-ins in `tests/conftest.py`, the database
layer is given a fake collection, and any outbound HTTP is turned into an error.
Each test starts from the bot's start-up state and leaves nothing queued behind,
so the suite passes in any order.

## Requirements

- Python 3.13+
- MongoDB instance
- Discord bot token

Install dependencies:

```bash
pip install -r requirements.txt
```

`tzdata` is in there because `zoneinfo` depends on the host for its time zone
database. A host with a system copy (most Linux images) never uses the package;
one without (Windows, slim containers) cannot run `/utility datetime` or fill
the timezone autocomplete without it.

## Configuration

Create a `.env` file in project root:

```env
TOKEN=your_discord_bot_token
CONNSTR=your_mongodb_connection_string
PORT=8080
EXAPI=your_exchange_rate_api_key
HACKCLUB_AI_KEY=your_hack_club_ai_key
HACKCLUB_SEARCH_API_KEY=your_hack_club_search_api_key
```

### Environment Variables

- `TOKEN` (required): Discord bot token
- `CONNSTR` (required): MongoDB connection string
- `PORT` (optional, default `8080`): FastAPI web server port
- `EXAPI` (optional but required for `/currconv`): ExchangeRate API key
- `HACKCLUB_AI_KEY` (optional but required for `/ai`): Hack Club AI key
- `HACKCLUB_SEARCH_API_KEY` (optional; required when `web_search` is enabled):
  Hack Club Search API key

## Run

```bash
pip install -r requirements.txt
python -m bot.main
```

## Commands

Every command is invoked as `/<category> <command>`; see
[Command layout](#command-layout) for why. `/help` is the one exception — it is
top-level, because it documents the categories rather than being one.

- `/help [category]` — the category index, or one category's commands

### `/utility`

- `/utility ping`
- `/utility hello`
- `/utility datetime [timezone]`
- `/utility replies`
- `/utility botinfo`
- `/utility userinfo [user]`
- `/utility serverinfo`
- `/utility makefile <filename> <content>`
- `/utility calculate <expression>`
- `/utility reply <text> <reply>`
- `/utility noreply <text>`
- `/utility dm <user> <message>`
- `/utility rps [choice]`
- `/utility setting <type> <value>`
- `/utility currconv <amount> <from_currency> <to_currency>`
- `/utility ttt`

### `/moderation`

- `/moderation kick <user> [reason]`
- `/moderation ban <user> [reason]`
- `/moderation unban <user>`
- `/moderation mute <user>`
- `/moderation unmute <user>`
- `/moderation warn <user> <cause>`
- `/moderation clearwarns <user>`
- `/moderation getwarns <user>`
- `/moderation clear <amount>`
- `/moderation nuke`

### `/economy`

- `/economy balance [user]`
- `/economy daily`
- `/economy weekly`
- `/economy monthly`
- `/economy work`
- `/economy rob <user>`
- `/economy give <user> <amount>`
- `/economy leaderboard`
- `/economy globalleaderboard`
- `/economy inventory`
- `/economy shop [item]`
- `/economy buy <item>`
- `/economy use <item>`

### `/image`

- `/image tti <text>`
- `/image makecolor <red> <green> <blue>`
- `/image randomcolor`

### `/ai`

- `/ai chat <prompt> [model] [attachment] [web_search]`
- `/ai ask <prompt> [model] [attachment] [web_search]`
- `/ai image <prompt> [model] [aspect_ratio]`
- `/ai reset`
- `/ai usage`

The two text commands differ only in memory: `/ai chat` resends the last ten
exchanges of that channel's conversation with the caller, `/ai ask` sends the
one question. Memory is keyed by channel and user, kept in `global_state`, and
never written to MongoDB, so a restart forgets it and `/ai reset` clears it on
demand.

`model` is optional everywhere and is offered through autocomplete: the cog
fetches the live model list from the proxy once at load, and falls back to a
curated list in `global_state` if that fetch fails. Image models are labelled
with what they cost in credits, which is how the daily image budget is
counted. Both sides are capped per user and bot-wide, and the counters roll
over at 00:00 UTC, which is when the API's daily spend limit resets.

`/ai ask` and `/ai chat` accept an optional PDF or PNG, JPEG, WebP, or GIF
attachment up to 8 MB. PDFs are sent through Mistral OCR; images are attached
directly to the model request. In `/ai chat`, file contents are used for that
turn only and are not retained in conversation history, so attach them again
for follow-up questions that need the file.
Both text commands also have a `web_search` option, off by default, to fetch
three current results from the Hack Club Search API for that request. This
requires its separate API key and follows the search API's rate limits.

## Shop Items (Current)

- Juice
- Nitro
- Hacker Code
- Hacker Laptop
- Pet Cat
- Premium Pass
- Magna Diamond

Notes:

- `Nitro` reduces active work and daily cooldown timers.
- `Hacker Laptop` opens an interactive flow; running Hacker Code can reward or cost coins based on modal answer.

## MongoDB Notes

The project currently uses:

- database: `UnknownDatabase`
- collection: `UnknownCollection`

Documents are keyed by `name` (e.g., `balance`, `warn`, `item`, `reply`, `usersettings`, cooldown datasets).

## Project Structure

```text
maxis/
├── bot/
│   ├── main.py               # wiring, the Discord events, the FastAPI status page
│   ├── core/
│   │   ├── global_state.py           # every tuning constant + all mutable runtime state
│   │   ├── database_sync.py          # syncs global_state to MongoDB
│   │   ├── transactions.py           # credit / debit
│   │   └── helper.py                 # pure shared helpers + /help rendering
│   ├── commands/
│   │   ├── utility_commands.py       # /utility
│   │   ├── economy_commands.py       # /economy
│   │   ├── moderation_commands.py    # /moderation
│   │   ├── image_commands.py         # /image
│   │   ├── ai_commands.py            # /ai
│   │   └── help_command.py           # /help (top level, not a category)
│   ├── listeners/
│   │   ├── components_listener.py    # button and select menu clicks
│   │   └── modals_listener.py        # modal submissions
│   └── objects/
│       ├── shop.py             # the catalogue and its lookups
│       ├── hacker_laptop.py    # the laptop item and its command history
│       ├── nitro.py            # the nitro cooldown boost
│       ├── tictactoe.py        # the /utility ttt game
│       ├── rps.py              # the /utility rps game
│       ├── calculator.py       # the /utility calculate evaluator
│       ├── hackclub_ai.py      # the Hack Club AI client used by /ai
│       ├── user_settings.py
│       └── warn.py
├── resources/
│   ├── index.html
│   ├── Inter-SemiBold.ttf
│   └── public/
├── tests/
│   ├── conftest.py            # stand-ins for Discord + per-test state isolation
│   ├── test_command_tree.py   # command layout, install flags, /help
│   ├── test_startup.py        # what on_ready may block on, and when
│   ├── test_events.py         # on_message, on_interaction, the status page
│   ├── core/
│   │   ├── test_database_sync.py        # the writer, its retries, and the loader
│   │   ├── test_transactions.py         # credit / debit, including the failure paths
│   │   └── test_helper.py               # random ranges, the currency list, resource paths
│   ├── commands/
│   │   ├── test_economy.py              # money conservation and cooldowns
│   │   ├── test_moderation.py           # the moderator gate and every action
│   │   ├── test_utility.py              # argument handling, custom replies, currconv
│   │   ├── test_image.py                # colour validation and the files sent back
│   │   └── test_ai.py                   # budgets, chat memory, the files sent back
│   ├── listeners/
│   │   ├── test_components_listener.py  # buttons, the help dropdown, the dispatcher
│   │   └── test_modals_listener.py      # the hacker laptop modal
│   └── objects/
│       ├── test_objects.py              # games, calculator, laptop, nitro, image swatch
│       └── test_hackclub_ai.py          # the AI client's parsing and error mapping
├── requirements.txt
├── requirements-dev.txt
└── pyproject.toml          # pyright + ruff + pytest configuration
```

### Data flow

`global_state` is the single source of truth for both configuration and data:

- **Constants** — env config, paths, cooldowns, DB names, tuning values, the
  word lists (`WORKS`) and the currencies `/utility currconv` accepts
  (`CURRENCY_CODES`). Nothing else reads an environment variable or defines a
  module-level constant, apart from `COGS` in `main.py` and the discord
  `Choice` objects built for a command's own decorator.
- **Runtime data** — the mutable collections the cogs share. `database_sync`
  loads it at startup and is the only module that talks to MongoDB, so cogs
  read `global_state`, mutate it, and call a `database_sync.save_*()`.
  Balance changes go through `credit` / `debit` in `transactions.py`. The AI
  bookkeeping is the exception: the conversation memory is chat context rather
  than bot data, so it stays in memory and a restart forgets it, and the daily
  counters reset at 00:00 UTC or on restart, whichever comes first.

The currency list is a constant rather than a data file on purpose. Discord
allows at most 25 choices on one command option, so the set has to be curated
either way, and only the codes are used — the names that a package like
`pycountry` or `babel` would supply are never displayed.

Saves are queued to one writer thread, which retries a failing document a few
times and logs an error rather than dropping it if it keeps failing.

### Logging

Every module asks for `logging.getLogger(__name__)` and never configures a
handler. `main.setup_logging()` runs once from the `__main__` block and decides
the format, so a deploy gets timestamps, levels and module names on one stream
instead of a wall of `print`. It is a function rather than a statement at import
so that importing `main` — which the tests do — never reconfigures the host's
logging.

### Command layout

Each category is a `commands.GroupCog`, which registers as an `app_commands.Group`
on the tree. Commands are therefore invoked as `/<category> <command>`
(e.g. `/utility ping`, `/economy daily`, `/moderation ban`, `/image makecolor`).

Because the grouping is done by discord.py itself, `/help` has no hand-maintained
command list: `help_groups()` / `help_category_embed()` in `helper.py` read the
registered groups straight off the command tree. Category order is whatever
discord.py registered, and there is no second list that can drift.

`/help` itself is deliberately *not* a `GroupCog`. A group is never invocable on
its own, so a group named `help` could only ever be reached as `/help help`, and
`/help` has to be usable with no category typed. It is registered as a plain
top-level command instead, which keeps `help_groups()` returning exactly the
categories.

## License

MIT. See `LICENSE`.
