<p align="center">
  <img src="assets/banner.png" alt="Stockpit. Built on Lighter. AI on OffRouter. Your money and every order stay on Lighter; the AI runs sealed in an enclave." width="100%">
</p>

<h3 align="center">
  <img src="assets/mark.png" alt="" width="22" height="22">&nbsp;An AI agent that trades stock perps on Lighter Robinhood from rules you write in plain words
</h3>

<p align="center">
  <a href="https://stockpit.pro"><b>Website</b></a> ·
  <a href="https://stockpit.pro/app">App</a> ·
  <a href="https://stockpit.pro/docs">Docs</a> ·
  <a href="https://stockpit.pro/security">Security</a> ·
  <a href="https://stockpit.pro/token">$STOCKPIT</a> ·
  <a href="https://x.com/stockpithq">X</a>
</p>

<p align="center">
  <b>$STOCKPIT</b> on Robinhood Chain: <code>0x8D059B48950DC9F9B7A21648cd390eCd023b7DE7</code><br>
  <sub>The only contract. Check it on <a href="https://robinhoodchain.blockscout.com/token/0x8D059B48950DC9F9B7A21648cd390eCd023b7DE7">Blockscout</a> or <a href="https://ponsfamily.com/launchpad/0x8D059B48950DC9F9B7A21648cd390eCd023b7DE7">Pons</a>.</sub>
</p>

<p align="center">
  <a href="https://lighter.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/built-on-lighter-dark.svg"><img src="assets/built-on-lighter-light.svg" alt="Built on Lighter" height="36"></picture></a>
  &nbsp;&nbsp;
  <a href="https://offrouter.org/agents/0x3ca045a0b56e544a6a62610f210af323"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ai-on-offrouter-dark.svg"><img src="assets/ai-on-offrouter-light.svg" alt="AI on OffRouter" height="36"></picture></a>
  <br>
  <sub>Trades on Lighter. AI on OffRouter.</sub>
</p>

---

Stockpit trades stock perps on Lighter Robinhood for you, following a rule you write in plain words. In **Ask first** it proposes each order with its reason and your browser signs it. In **Run on its own** it signs and sends orders inside your limits: largest position, daily loss cap and a stop button. Free to use, and your money stays in your own Lighter account.

**Trades on Lighter, AI on OffRouter.** The agent trades with a separate Lighter key that your wallet locks to your markets and an expiry date. Only you can withdraw: Lighter itself refuses any withdrawal or transfer from that key (error `71003`). The market agent runs on [OffRouter](https://offrouter.org) inside a hardware enclave, is scored by a private judge and receipts every model call. It only reads: orders never go through OffRouter.

<p>
  <a href="https://offrouter.org/agents/0x3ca045a0b56e544a6a62610f210af323"><img alt="AI on OffRouter, live status" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Foffrouter.org%2Fv1%2Fstudio%2Fagents%2F0x3ca045a0b56e544a6a62610f210af323%2Fpublic&query=%24.status&label=AI%20on%20OffRouter&color=1f2b27"></a>
  <a href="https://offrouter.org/agents/0x3ca045a0b56e544a6a62610f210af323"><img alt="Private judge score, live" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Foffrouter.org%2Fv1%2Fstudio%2Fagents%2F0x3ca045a0b56e544a6a62610f210af323%2Fpublic&query=%24.evaluation.score&label=private%20judge&suffix=%2F100&color=1f2b27"></a>
  <a href="https://offrouter.org/agents/0x3ca045a0b56e544a6a62610f210af323"><img alt="Good runs, live" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Foffrouter.org%2Fv1%2Fstudio%2Fagents%2F0x3ca045a0b56e544a6a62610f210af323%2Fpublic&query=%24.stats.good_runs&label=good%20runs&color=1f2b27"></a>
</p>

#### Code

| Repo | What |
| --- | --- |
| [**stockpit-app**](https://github.com/Stockpit/stockpit-app) | The website, the rule both modes run, and the "Run on its own" server with its sealed keys |

#### Get involved

- **Traders:** pick your markets, lock a key and write your rule at [stockpit.pro/app](https://stockpit.pro/app).
- **Builders:** read-only JSON API, MCP server and skill, no key needed: [stockpit.pro/docs](https://stockpit.pro/docs). [@stockpitai_bot](https://t.me/stockpitai_bot) on Telegram reports status and receipts.
- **Security people:** found a way past the key lock or into a sealed key? Report it privately as [SECURITY.md](https://github.com/Stockpit/stockpit-app/blob/main/SECURITY.md) describes.

<sub>Perps can be liquidated and you can lose your margin. Nothing here is investment advice. The market agent reads and writes about the market; it never trades.</sub>
