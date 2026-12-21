# Wiser Resources

Free, public finance tools and guides for Indian retail investors, built for the audience of [Wiser With Vidhaan](https://wiser-resources.vercel.app).
No login, no paywall. Live at **https://wiser-resources.vercel.app**.

## What's inside

| Page | What it does |
|---|---|
| Smart SIP Allocator | Reads live market signals (India VIX, Nifty vs its 200-day average, Nifty P/E) and splits your monthly amount between equity and liquid funds |
| FIRE Calculator | Your FIRE number, freedom date and monthly passive income |
| Compounding Machine | SIP calculator with sliders and a milestone timeline showing what compounding does after year 10 |
| Delay Cost Engine | What starting late has cost you, in rupees |
| SIP Flat Returns | 25 years of data on what happens after markets go flat for 18 months |
| Investor DNA Quiz | Five questions that give you an investor persona and a personalised allocation blueprint |
| Child Wealth Playbook | How to build about ₹95 lakh for a child by 18 with SSY, PPF, NPS Vatsalya and index SIPs, and where to open each |
| AI Stock Research Toolkit | Three AI workflows for stock research |
| Anthropic Finance Agents | What Anthropic's finance agent templates do, which matter for retail investors and how to access them |
| System 1 vs System 2 Decision Framework | When to trust your gut and when to slow down, based on Kahneman's dual-process theory |
| One-Tap Email Automation | A short guide to automating email |
| Free Skills for BComm Students | 20+ free resources for AI tools, TallyPrime, Excel, Indian tax and career platforms |

`PortfolioFitQuiz.jsx` (in `wisermoney and finance tools/`) is a React version of the portfolio-fit quiz.

## How it works

- Each tool is a self-contained HTML page in `public/`, so it can be read, forked and changed without a build step.
- `vercel.json` maps clean URLs (for example `/fire-calculator`) to those pages.
- Two serverless functions in `api/` supply live market data:
  - `api/pe.js` returns the Nifty 50 P/E, trying several sources in order and falling back to a last-known value, and always returns a number. It is edge-cached for 3 hours.
  - `api/market.js` returns the Nifty 50 price, 200-day moving average and India VIX from Yahoo Finance. It is edge-cached for 15 minutes.
- The fallback values in both files are hardcoded and should be refreshed when the market moves a lot or results season ends.

## Run it locally

```bash
npm i -g vercel
git clone https://github.com/vidhaanjainn/wiser-resources.git
cd wiser-resources
vercel dev
```

## Data and privacy

The Investor DNA quiz can optionally send a name, email and phone number, plus the quiz result, to a Google Sheet through the Apps Script in `google-apps-script-leads.js`. To use your own, follow the setup comments at the top of that file. Nothing else collects personal data.

## Disclaimer

These tools are for education. They are not investment advice and nothing here is a recommendation to buy or sell anything.

## Contributing

Issues and pull requests are welcome, especially:

- fixes to the calculations
- better fallback data sources
- accessibility and mobile improvements
- new tools for Indian investors

Open an issue first for anything large.

## License

[MIT](LICENSE) © 2026 Vidhaan Jain
