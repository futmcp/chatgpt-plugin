# FUTMCP for ChatGPT

An AI agent for your EA FC Ultimate Team club in the EA Web App: a plan of the day, what is new from EA, SBCs at the lowest coin cost, buy and sell cards, open packs, club value and card prices. Uses the futmcp.com market data.

A plugin for the ChatGPT desktop app on macOS and Windows. It solves Squad Building Challenges from your own club at the lowest coin
cost, fills the squad, and buys only the cards you still need. It works in its own browser window, "FUTMCP".
You see every step on the Web App screen.

Free. Unofficial. Not affiliated with Electronic Arts.

## What it can do

- Gives a short plan of what to do in your club today.
- Tells you which SBCs are worth doing in your club, and solves one from your own cards at the lowest coin cost.
- Fills the squad in the Web App and buys only the cards you still need.
- Helps with packs, rewards and the cards you can sell.
- Tells you what is new from EA and what ends soon, and looks up card prices.

## Install

You need the ChatGPT desktop app and an EA account that can use the EA SPORTS FC Ultimate Team Web App, the version of
Ultimate Team that runs in a web browser. You sign in to the Web App with your own EA account. The plugin opens the Web
App in a separate window of your Chrome or Edge, with its own profile. If a Mac has no Chrome or Edge, the plugin asks
you first, then downloads the FUTMCP browser (Chromium, about 180 MB) once. Chromium is an open-source web browser.
Windows has Edge, so on Windows the plugin downloads no browser. The install of the plugin downloads no browser.

### Mac

You need the ChatGPT desktop app in your Applications folder (open it once first). You add the plugin with one command in Terminal, an app that is on every Mac and runs a line of text that you paste.
To open Terminal, press the Command and Space keys together, type Terminal and press Return. Copy the command below. Then click in the
Terminal window, press Command and V to paste it, and press Return:

```
curl -fsSL https://futmcp.com/install-chatgpt.sh | sh
```

Then quit ChatGPT (click its window and press Command and Q) and open it again. In the sidebar, click **Plugins**. Find
**FUTMCP** in the list. If ChatGPT lets you choose a marketplace (a list of plugins), choose **FUTMCP**. If FUTMCP shows
an install button, click it. You see FUTMCP in your installed plugins.

### Windows

1. Install the app **ChatGPT** by OpenAI from the Microsoft Store (the app with ChatGPT Work and Codex), open it and
   sign in. The older app "ChatGPT Classic" cannot run the plugin.
2. Download the plugin file:
   https://github.com/futmcp/chatgpt-plugin/releases/latest/download/futmcp-chatgpt-plugin.zip
3. In ChatGPT, click **Plugins** in the sidebar (in a narrow window: the icon of the page **Customize**, item
   **Plugins**). Click **Add**, then **Upload plugin archive**. Choose the file
   `futmcp-chatgpt-plugin.zip` and click **Add plugin**.
4. Click the **Personal** tab. Click **+** next to **FUTMCP**. You see FUTMCP in your installed plugins.

Full guide: https://futmcp.com/chatgpt

## Your first question

Start a new chat in ChatGPT and ask:

```
What is worth doing in my club today?
```

ChatGPT asks you to approve the FUTMCP tools **open** and **run_js**. A tool is an action of the plugin: **open** opens
the EA FC Web App in a separate window, and **run_js** lets the plugin read and use the Web App page in that window.
Approve them. A separate window of your Chrome or Edge opens with the EA FC Web App in it. If the Mac has no Chrome or
Edge, the plugin asks you first, then downloads the FUTMCP browser once. Sign in to EA in that window yourself.

## You stay in control

- Nothing is hidden. Each buy, listing, pack and submit shows on the Web App screen, in a feed of actions on that screen,
  and in a session report.
- Coins are spent, an SBC is submitted, a card is sold or quick sold, and a pack is opened only after your yes to the
  exact plan: the cards, the max price of each, the total.
- Your best cards are held back, and cards you name to protect are never given away.

## The Web App window

The plugin opens the Web App in a separate window without tabs. It uses, in this order: the FUTMCP browser, if it is
already installed on a Mac (a renamed Chromium with the title prefix "FUTMCP ·" and the FUTMCP icon in the Dock); else your
Chrome, then your Edge. Chrome and Edge get a profile of their own in `~/.futmcp` (on Windows, the folder `.futmcp` in
your user folder): the plugin never uses your own browser profile. If a Mac has no Chrome or Edge, the plugin asks you first, then downloads the FUTMCP browser (about 180 MB) once. You sign in to the EA Web App in this window yourself. The browser server file and how to check it:
[BROWSER.md](BROWSER.md).
The plugin never types a password or a code.

## Platform

macOS (Apple Silicon or Intel) and Windows (x86-64). On Windows the plugin uses Edge or Chrome and never downloads a
browser.

## Skills

| Skill | Use it to |
|---|---|
| `club-assistant` | get a short plan of what to do in your club today, then run each step with your yes |
| `club-cleanup` | see what to sell now from your club and squad, which SBCs to do, and do it all with one yes |
| `best-squad` | build the best squad from your club for your coins: formation, chemistry styles, the cards to buy with one yes |
| `sbc` | solve an SBC at the lowest coin cost (squad SBCs and one-click SBCs with a points target), fill the squad, submit after your yes |
| `sbc-advice` | find which SBCs are worth doing now for your club, which new SBCs are worth it, a daily round of free SBCs |
| `buy-cards` | buy the cards you name or the cards an SBC needs, at your max price |
| `open-packs` | open your packs, claim rewards and objective rewards, sort the new cards and the unassigned pile |
| `sell-cards` | find what to sell, list, relist expired lots, clear sold lots |
| `snipe-cards` | buy cards below their market price: wait for a cheap lot and buy it within your max |
| `club-value` | see what your club is worth and get a cleanup plan |
| `price-alerts` | get told when a card's price crosses your level: the alert waits in the chat, and comes to your Discord too when you connect it |
| `web-app` | connect the Web App, find out why it does not work, get a session report |
| `card-prices` | look up card prices, versions, sales and price history (no Web App) |
| `ea-news` | see what is new from EA: new SBCs and promos, what is live now, and what ends within 48 hours (no Web App) |

Start with "What is worth doing in my club today?". The `club-assistant` skill first gives what is new from
EA and what ends soon, from futmcp.com, before the Web App is open. Then it reads your club once, shows at most five
actions in order, and hands each one to the skill that does it.

## Update

On a Mac, run the install command again, then restart ChatGPT. On Windows, download the plugin file again and upload it
as in the install steps.

## Data and privacy

- The plugin keeps its files in `~/.futmcp`: the profile of its Web App window and, if you agreed to the download, the
  FUTMCP browser. To remove all of it, quit the Web App window that FUTMCP opened first (Cmd-Q), then delete the folder `~/.futmcp`. The folder is shared
  with the FUTMCP plugin in your other AI apps: deleting it also removes their FUTMCP browser and your EA login in it.
- The page code reads your club in the page's memory in your own browser window. What goes to futmcp.com is in
  [docs/privacy.md](docs/privacy.md) and in the privacy policy: https://futmcp.com/privacy.
- The plugin needs no futmcp.com account.

## Risk and disclaimer

The FUTMCP plugin is an unofficial tool. It is not affiliated with, endorsed by, or sponsored by
Electronic Arts Inc. EA, EA SPORTS, EA SPORTS FC and Ultimate Team are trademarks of
Electronic Arts Inc. This repository contains no EA code, logos, card art or other EA assets.
EA's rules restrict third-party tools and automation. Using this plugin may break those rules
and may lead to action against your EA account. You use it at your own risk.

## License

MIT. See [LICENSE](LICENSE).
