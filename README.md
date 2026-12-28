# Telegram Amazon Orders & Returns

A personal Telegram bot that polls your own Amazon account for order and
transaction activity, using the unofficial [`amazon-orders`](https://github.com/alexdlaird/amazon-orders)
library (Amazon has no official buyer-facing API). Returns tracking and QR
code delivery are implemented, reverse-engineered from a real walkthrough
— some parts are confirmed, some are still best-effort guesses, see
[Returns QR status](#returns-qr-status).

## Setup

1. Copy `.env.example` to `.env` and fill in your Amazon credentials, your
   Telegram bot token (from [@BotFather](https://t.me/BotFather)), and your
   Telegram chat id (from [@userinfobot](https://t.me/userinfobot)).
   Optionally set `TELEGRAM_RETURNS_CHAT_ID` to get returns in their own
   chat - see [Separate returns chat](#separate-returns-chat).
2. Build the image:
   ```
   docker compose build
   ```
3. Log in once, interactively, to solve 2FA/CAPTCHA and persist a session:
   ```
   docker compose run --rm bot python -m amazon_telegram_bot.login_cli
   ```
4. Start the bot:
   ```
   docker compose up -d
   ```

The session cookies and the sqlite tracking DB live under `./data`, which is
gitignored and persisted across restarts. If the session ever expires, the
bot will send you a Telegram message telling you to re-run step 3.

## Commands

- `/orders` — orders from the last 30 days currently in "Arriving" status.
  Reads from the local cache the poller keeps updated, so it's as fresh as
  the last poll cycle (up to `POLL_INTERVAL_MINUTES`) rather than a live
  Amazon lookup - it doesn't call Amazon at all, except automatically once
  before the very first poll has ever run.
- `/orders <year>` — all orders for that year, unfiltered. Always live,
  since a specific year is outside the poller's 30-day cache window.
- `/delivered` — orders delivered in the last 3 days. Only counts
  deliveries the bot itself observed while polling (a status transition
  to "Delivered"), not ones that already happened before it started.
- `/transactions` — recent account transactions.
- `/status` — actively checks the Amazon login (not just a cached flag),
  reports last successful poll time, and sends `bot.log` as a file.
- `/returns` — lists in-progress returns with a photo of each item, and
  sends any available QR code.
  See [Returns QR status](#returns-qr-status) for what's confirmed vs.
  still a best-effort guess.
- `/clear <days>` — deletes every message the bot has sent that's older
  than `<days>` days, e.g. `/clear 10` clears anything older than 10 days.
  Only messages sent after this feature was added are trackable, so older
  history won't be cleared. Telegram only lets a bot delete its own
  messages, so this never touches anything anyone else posted.

The bot also polls in the background (every `POLL_INTERVAL_MINUTES`,
default 30) and pushes a message the moment it sees:

- 🆕 a new order placed
- ✅ an order becoming delivered
- 📦 any other shipment status change
- 💳 a new transaction
- 🔄 a return starting, and the QR code the moment one's available

On the very first poll after install, existing orders/transactions are
recorded silently instead of all being reported as "new" - only changes
from that point on get pushed.

## Separate returns chat

By default everything goes to `TELEGRAM_CHAT_ID`. Set
`TELEGRAM_RETURNS_CHAT_ID` to split it in two:

| Chat | Gets |
| --- | --- |
| `TELEGRAM_RETURNS_CHAT_ID` | 🔄 return started, return QR codes |
| `TELEGRAM_CHAT_ID` | everything else: new orders, status updates, deliveries, transactions, session-expired alerts |

To set it up, create a second chat (e.g. a group with the bot added), get
its id, and put it in `.env` (or the Unraid template). Group ids are
negative, e.g. `-1001234567890`. Leave it blank to keep everything in one
chat.

Commands work in either chat and reply in the chat they were sent from.
`/clear` only clears the chat it's run in.

## Returns QR status

Implemented, based on two real walkthroughs (2026-09-21) since
`amazon-orders` doesn't cover returns at all. Confirmed and working:

- Listing in-progress returns from `https://www.amazon.com/your-returns`,
  parsed per return card (`<div class="item-return-history-card">`), a
  real, confirmed boundary - not page-wide guessing
- Distinguishing a return's own ID (`rmaId`) from its order number - one
  order can have more than one return
- Item description, pulled from each card's own product link
  (`<a class="a-size-base a-link-normal" href="*/dp/*">`), confirmed
  against multiple real cards
- Fetching the QR image, which turned out to be a plain presigned S3 URL,
  no browser/Playwright needed for this part
- Detecting a completed return via its status text - two confirmed
  declarative phrasings ("we have issued your refund", "your refund was
  issued"), checked first and always wins even if the page also still
  shows "Return in transit" or a QR image, both of which can outlive
  completion. A shorter "refund issued" phrase was tried and reverted -
  it's also the label a step timeline uses for an *upcoming*, not-yet-
  reached step, which was wrongly excluding genuinely active returns.
- "Return in transit" and "Return by [date]" confirmed as active
  (non-terminal) status labels

Still a guess, not yet observed directly:
- Where the item photo sits in a return card. If it isn't found, the
  message is sent without it
- "Drop off by [date]" as the pre-shipment status text

See `amazon_telegram_bot/returns_qr.py`'s docstring for the full breakdown.
If `/returns` or a return notification looks off, it's likely one of
these remaining guesses - report back what you actually see.

## Home Assistant (MQTT)

Optional - set `MQTT_HOST` in `.env` (or the Unraid template's advanced
settings) to publish three counts to an existing MQTT broker, using Home
Assistant's MQTT Discovery so they appear automatically as sensors under
one device, no `configuration.yaml` editing needed:

- **Active Orders** - orders currently "Arriving"
- **Returns In Progress** - returns not yet completed
- **Deliveries (Last 3 Days)** - same window `/delivered` uses
- **Delivered Today** - deliveries observed since UTC midnight
- **Will Be Delivered Today** - active orders whose status is exactly
  "Arriving today"

Published every poll cycle, reusing the orders/returns data already
fetched that cycle rather than issuing extra Amazon requests. Retained
by default (`MQTT_RETAIN=true`) so HA has a value immediately on
restart instead of waiting for the next poll - set it to `false` to
publish non-retained instead. Discovery configs and the availability
topic (`<MQTT_TOPIC_PREFIX>/status`, via MQTT's Last Will, so HA marks
the sensors unavailable if the bot goes down) are always retained
regardless of that setting. Leave `MQTT_HOST` blank and none of this
runs - no connection attempt, no behavior change.

## Unraid (Community Applications)

The published image is `ghcr.io/bigwebstas/telegram-amazon-orders-returns:latest`,
built automatically by [`.github/workflows/docker-publish.yml`](.github/workflows/docker-publish.yml)
on every push to `main` — push this repo to GitHub with that workflow enabled
before installing on Unraid, since nothing is published until it runs once.

1. In Unraid, go to **Apps → gear icon → Template Repositories** and add:
   `https://github.com/bigwebstas/Telegram-Amazon-Orders-Returns`
   The app then shows up under **Apps** using
   [`templates/telegram-amazon-orders-returns.xml`](templates/telegram-amazon-orders-returns.xml).
   (Alternatively: **Docker → Add Container**, and paste the template's
   `Repository` value and each `Config` variable in by hand.)
2. Fill in Amazon email/password, Telegram bot token, and Telegram chat id
   (plus **Telegram Returns Chat ID** if you want returns in their own chat).
   Leave **Data** pointed at its default appdata path — that's where the
   session cookies and sqlite DB persist.
3. Start the container.
4. Open the container's **Console** (click its icon → Console) and run:
   ```
   python -m amazon_telegram_bot.login_cli
   ```
   to solve 2FA/CAPTCHA interactively, the same as the `docker compose run`
   step above.
5. **Restart the container** from the Docker tab. This step matters: the
   main process loads session cookies from disk once at startup, so it won't
   pick up the session `login_cli` just wrote until it restarts.

Note: both the template and [`ca_profile.xml`](ca_profile.xml) (the
repository-level maintainer profile Community Apps requires for official
listing) ship with an empty `Icon` field — add one (host it in this repo
and update both `<Icon>` URLs) before publishing this anywhere wider than
your own Unraid box or submitting to the official CA listing at
[ca.unraid.net/submit](https://ca.unraid.net/submit), or it'll show as a
broken image in Apps.

## Notes

- Only the `TELEGRAM_CHAT_ID` (and `TELEGRAM_RETURNS_CHAT_ID`, if set) you
  configure is served; the bot ignores messages from any other chat.
- `amazon-orders` scrapes Amazon's website — there's no official API for
  this, so expect it to occasionally need re-login if Amazon changes its
  challenge flow or the session cookie expires.
