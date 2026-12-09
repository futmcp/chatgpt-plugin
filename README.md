# futmcp for ChatGPT

An assistant for your EA FC Ultimate Team club in the EA Web App: a plan of the day, what is new from EA, SBCs at the lowest coin cost, buy and sell cards, open packs, club value and card prices. Uses the futmcp.com market data.

A plugin for the ChatGPT desktop app on macOS. It solves Squad Building Challenges from your own club at the lowest coin
cost, fills the squad, and buys only the cards you still need. It works in its own browser window, "futmcp".
You see every step on the Web App screen.

Free. Unofficial. Not affiliated with Electronic Arts.

## Install

You need a Mac, the ChatGPT desktop app and the EA SPORTS FC Ultimate Team Web App. You sign in to the Web App with
your own EA account. The plugin downloads the futmcp browser (Chromium, about 180 MB) once, on first use. No Chrome is
needed.

Run this command in Terminal (from https://futmcp.com/chatgpt):

```
curl -fsSL https://futmcp.com/install-chatgpt.sh | sh
```

Then restart the ChatGPT app, open Plugins and install futmcp. Ask: "What do I do in my club today?"

Update: Run the install command again, then restart ChatGPT.

## What it does

| Skill | Use it to |
|---|---|
| `club-assistant` | get a short plan of what to do in your club today, then run each step with your yes |
| `sbc` | solve an SBC at the lowest coin cost (squad SBCs and one-click SBCs with a points target), fill the squad, submit after your yes |
| `sbc-advice` | find which SBCs are worth doing now for your club, which new SBCs are worth it, a daily round of free SBCs |
| `buy-cards` | buy the cards you name or the cards an SBC needs, at your max price |
| `open-packs` | open your packs, claim rewards and objective rewards, sort the new cards and the unassigned pile |
| `sell-cards` | find what to sell, list, relist expired lots, clear sold lots |
| `club-value` | see what your club is worth and get a cleanup plan |
| `web-app` | connect the Web App, find out why it does not work, get a session report |
| `card-prices` | look up card prices, versions, sales and price history (no Web App) |
| `ea-news` | see what is new from EA: new SBCs and promos, what is live now, and what ends within 48 hours (no Web App) |

Start with "What do I do in my club today?". The `club-assistant` skill first gives what is new from
EA and what ends soon, from futmcp.com, before the Web App is open. Then it reads your club once, shows at most five
actions in order, and hands each one to the skill that does it.

## The futmcp window

The plugin opens its own browser window, "futmcp": a renamed Chromium with its own profile named "futmcp", the title
prefix "futmcp" and the futmcp icon in the Dock. It is a separate window without tabs and never uses another browser
or its profile. You sign in to the EA Web App in this window yourself. The browser server file and how to check it:
[BROWSER.md](BROWSER.md).
The plugin never types a password or a code.

## You stay in control

- Nothing is hidden. Each buy, listing, pack and submit shows on the Web App screen, in a feed of actions on that screen,
  and in a session report.
- Coins are spent, an SBC is submitted, a card is sold or quick sold, and a pack is opened only after your yes to the
  exact plan: the cards, the max price of each, the total.
- Your best cards are held back, and cards you name to protect are never given away.

## Data and privacy

- The plugin keeps its files in `~/.futmcp`: the futmcp browser and the profile of its window. To remove
  all of it, quit the futmcp window first (Cmd-Q), then delete the folder `~/.futmcp`. The folder is shared
  with the futmcp plugin in your other AI apps: deleting it also removes their futmcp browser and your EA login in it.
- The page code reads your club in the page's memory in your own browser window. What goes to futmcp.com is in
  [docs/privacy.md](docs/privacy.md) and in the privacy policy: https://futmcp.com/privacy.
- The plugin needs no futmcp.com account.

## Risk and disclaimer

The futmcp plugin is an unofficial tool. It is not affiliated with, endorsed by, or sponsored by
Electronic Arts Inc. EA, EA SPORTS, EA SPORTS FC and Ultimate Team are trademarks of
Electronic Arts Inc. This repository contains no EA code, logos, card art or other EA assets.
EA's rules restrict third-party tools and automation. Using this plugin may break those rules
and may lead to action against your EA account. You use it at your own risk.

## License

MIT. See [LICENSE](LICENSE).
