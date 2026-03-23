# Polymarket Build Sprint

## Overview
- **Prize Pool**: $700
- **Deadline**: March 24, 2026 (submissions close at 12:00 AM EDT)
- **Platform**: DoraHacks (Bounty) / also listed on Devpost
- **URL**: https://dorahacks.io/hackathon/bounty/1082
- **Status**: Active (March 22-24, 2026)
- **Format**: Online, 48-hour build sprint
- **Duration**: March 22 - March 24, 2026
- **Participants**: 77 registered

## Tracks & Prizes

### Prize Pool: $700

This is a bounty-style competition with prizes awarded based on project quality and performance metrics. The relatively small prize pool makes this ideal for solo developers or small teams looking to build portfolio projects and gain experience with prediction market infrastructure.

### Focus Areas / Categories

1. **Trading Bots** -- Build automated trading systems for Polymarket prediction markets. Performance-ranked based on accuracy and profitability
2. **Assistant Interfaces** -- Build an assistant interface that guides Polymarket users through informed trading decisions, incorporating real-time predictive insights and intuitive UI/UX enhancements
3. **Liquidity Automation** -- Automate liquidity provision, market-making, and spread optimization strategies in Polymarket markets
4. **LLM-Driven Market Resolution** -- Build LLM-driven modules for resolving decentralized prediction markets with AI-powered analysis

## Requirements

### What to Build
- Trading bots and automation tools for Polymarket's prediction market platform
- On-chain trading systems and infrastructure
- Systems are **performance-ranked** -- your bot's actual trading results matter
- Must interact with Polymarket's actual infrastructure

### Tech Stack Required
- **Polymarket API** -- For market data, order placement, and position management (CLOB API)
- **Polygon (Matic)** -- Polymarket runs on Polygon for on-chain settlement
- **Python / TypeScript / JavaScript** -- Common languages for bot development
- **Web3 libraries** (ethers.js, web3.py) for on-chain interactions
- **Optional**: LLM APIs (OpenAI, Anthropic, etc.) for AI-powered features

### Key Polymarket Technical Context (2026)
- Polymarket removed the 500ms taker delay in early 2026
- Dynamic fees have been introduced
- New rule structures affect bot strategies -- build for current rules, not outdated tutorials

### Team Size
- Solo developers and small teams welcome
- Code must be open source

### Submission Format
1. **Public GitHub repository** with complete source code
2. **Working demo** (video or live link)
3. **README** with setup instructions and architecture overview
4. For trading bots: **performance metrics and backtesting results**
5. Clear documentation of Polymarket API integration
6. Submit as a BUIDL on DoraHacks

## Judging Criteria

| Criterion | Description |
|-----------|-------------|
| **Functionality** | Does the bot/tool work as intended with Polymarket? |
| **Performance** | Trading bots ranked on accuracy, profitability, risk management |
| **Code Quality** | Clean, well-documented, reproducible code |
| **Innovation** | Creative approach to prediction market interaction |
| **Demo Quality** | Clear demonstration of working functionality |

## How to Register

1. Visit the DoraHacks bounty page: https://dorahacks.io/hackathon/bounty/1082
2. Create a DoraHacks account or log in
3. Accept the bounty challenge
4. Build during the 48-hour window (March 22-24)
5. Submit your project as a BUIDL before the deadline

## Winning Strategy

This is a **performance-based** competition, which makes it unique:

- **Ship something that works** -- In a 48-hour sprint, a functional bot with clear metrics beats an ambitious but incomplete project
- **Focus on one category** -- Pick one (bot, assistant, liquidity tool, or LLM resolver) and execute it perfectly
- **Backtesting is essential** -- Before the sprint, backtest your strategy against historical Polymarket data. The 48-hour window is for implementation, not strategy discovery
- **Risk management wins** -- A bot that makes consistent small profits will likely beat one that swings wildly. Risk-adjusted returns matter
- **Polymarket's new rules matter** -- The removal of the 500ms taker delay and introduction of dynamic fees changed the game in early 2026. Account for these changes
- **Market making vs. directional** -- Two main strategies: provide liquidity (market making) or take directional bets. Market making is more technically complex but potentially more consistent
- **AI differentiation** -- Adding LLM-powered analysis or prediction capabilities makes your project stand out from basic bots
- **Edge cases and error handling** -- A bot that crashes during volatile markets will tank your performance. Handle network issues, API rate limits, and extreme market conditions
- **UX matters for assistants** -- If building an assistant interface, invest in intuitive design

## Project Ideas

### 1. AI-Powered Event Analysis Bot
A trading bot that uses LLMs to analyze news articles, social media sentiment, and expert opinions to predict event outcomes on Polymarket. Automatically places trades when it detects high-confidence opportunities. Include risk limits and position sizing logic.

### 2. Market Making Bot with Dynamic Spread
A liquidity-providing bot that maintains orders on both sides of Polymarket prediction markets. Dynamically adjusts spreads based on market volatility, volume, and the new dynamic fee structure. Optimized for consistent, low-risk returns.

### 3. Arbitrage Bot Across Prediction Markets
A bot that monitors prices across Polymarket and other prediction markets (Kalshi, Manifold) for the same events, and executes arbitrage trades when price discrepancies exist. Includes cross-platform API integration and real-time monitoring.

### 4. LLM Market Resolution Analyzer
An AI module that ingests news feeds, official sources, and social media to determine the likely resolution of open Polymarket markets. Provides confidence scores and evidence trails. Could be integrated into trading bots or used as a standalone analysis tool.

## Resources
- **DoraHacks Bounty**: https://dorahacks.io/hackathon/bounty/1082
- **Polymarket**: https://polymarket.com
- **Polymarket CLOB API Docs**: https://docs.polymarket.com/
- **Polymarket GitHub**: https://github.com/Polymarket
- **Polymarket Builder Program**: https://builders.polymarket.com/
- **Polygon Docs**: https://docs.polygon.technology/
- **Trading Bot Guides**:
  - https://dev.to/soulcrancerdev/how-to-build-a-polymarket-trading-bot-after-new-rules-edition-5h09
  - https://www.weex.com/news/detail/polymarket-new-rule-release-how-to-build-a-new-trading-bot-348468

## Notes

- **$700 is a small prize pool** -- This sprint is more about learning, portfolio building, and getting noticed by the Polymarket team than winning big money
- **48 hours is tight** -- Come prepared with a strategy and boilerplate code. Don't start from scratch
- **Performance-ranked** means actual results matter -- paper trading may not cut it. You may need to risk real capital (even small amounts) to demonstrate performance
- **77 participants** registered -- moderate competition for a niche event
- **Polymarket's 2026 rule changes** (removed taker delay, dynamic fees) significantly affect bot strategies -- make sure you're building for the current rules
- The Polymarket builder ecosystem is growing -- doing well in this sprint could lead to grants, partnerships, or features within the Polymarket ecosystem
- **Polygon network** -- Make sure you're comfortable with Polygon transactions, gas optimization, and the specific nuances of Polymarket's on-chain contracts
- This is a great entry point for prediction market development -- even if you don't win, you'll have a working trading bot in your portfolio
- **Date Checked**: March 22, 2026 -- verify current status on the DoraHacks bounty page
