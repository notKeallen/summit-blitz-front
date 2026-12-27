# Summit Blitz web terminal

The trading terminal and public site of **Summit Blitz**, a demo platform for short trades. Every balance is demo money with no value.

Built by **Nemanja Maslaković** (team lead and software architect) and a small team.

**The source code is private.** I am glad to walk you through it on a call: [nemanja-maslakovic.vercel.app](https://nemanja-maslakovic.vercel.app)

<p>
  <img src="images/blitz-desktop.jpg" alt="The Summit Blitz terminal: Bitcoin candles with an open trade marked on the chart" width="74%">
  <img src="images/blitz-phone.jpg" alt="The same page on a phone" width="21%">
</p>

**Stack:** Next.js 16 · React 19 · TypeScript · Lightweight Charts · CSS Modules · Vitest

## What is in it

- **The terminal.** A live chart, a trade ticket for each of the five modes, open trades with countdowns, and a layout made for phones.
- **Charting tools.** Line and candle views, indicators, and drawing tools saved per market.
- **Live prices.** One WebSocket that reconnects and notices when prices are old. When the feed drops, the last price turns grey instead of passing for a current one.
- **The public site.** Landing page, product pages and a help center.

## The rest of the platform

- [Backend](https://github.com/notKeallen/summit-blitz-back)
