Welcome to the eurusd-backend wiki!
EUR/USD Distribution Forecaster

Project Vision, Architecture, Intelligence and Development

Welcome to the EUR/USD Distribution Forecaster project Wiki.

This Wiki serves as the central knowledge base for the design, development, research, architecture, validation, and long-term evolution of the EUR/USD Distribution Forecaster.

This project is not intended to be merely another forex indicator, signal generator, or BUY/SELL prediction application.

The ambition is to develop a comprehensive, statistically grounded, multi-source market intelligence and probabilistic forecasting platform capable of analysing market behaviour, understanding economic conditions, evaluating evidence, forecasting possible price distributions, and communicating uncertainty in a transparent and understandable way.

EUR/USD is the initial instrument and experimental foundation. The long-term architecture should be capable of expanding into additional currency pairs, indices, commodities, cryptocurrencies, and other financial markets where reliable data and appropriate validation are available.

---

1. The Central Vision

The platform should progressively bring together:

- Real-time and historical market data.
- Multiple independent market-data providers.
- Data-quality assessment and source reliability evaluation.
- Multi-timeframe technical analysis.
- Statistical and quantitative forecasting.
- Volatility and market-regime analysis.
- Macroeconomic intelligence.
- Central-bank policy and communications.
- Economic calendars and scheduled events.
- Financial news and geopolitical developments.
- Probabilistic forecasts and scenario distributions.
- Risk analysis and trade invalidation conditions.
- Model performance evaluation and historical validation.
- Broker and trading-platform integrations.
- A comprehensive mobile-first user interface.

These components should operate as parts of one coherent intelligence system rather than disconnected features.

2. Fundamental Philosophy

Evidence over confidence

The system must not manufacture confidence through excessive indicators, complicated mathematics, or impressive-looking dashboards.

Every important conclusion should be supported by identifiable evidence.

Probability over prediction certainty

Financial markets are uncertain. The platform should communicate distributions, probabilities, possible outcomes, and uncertainty rather than presenting a single future price as inevitable.

Independent evidence matters

Several indicators derived from the same price series do not necessarily constitute independent confirmation.

The platform should distinguish genuinely independent evidence from multiple transformations of the same underlying information.

Transparency over black-box conclusions

Users should be able to understand:

- What information was used.
- Where that information originated.
- When it was collected.
- How it was processed.
- Which models contributed to the conclusion.
- What assumptions were made.
- Where uncertainty remains.
- What could invalidate the analysis.

No-action is a legitimate decision

When evidence is insufficient, unreliable, stale, contradictory, or poorly calibrated, the platform should be capable of recommending HOLD or NO ACTION.

The system must not force a trading opportunity into existence.

3. The Development Philosophy

Development should proceed through evidence-based stages.

A feature should not be described as complete merely because an endpoint exists or a chart renders.

The project should distinguish between:

- User requirements.
- Accepted architectural decisions.
- Proposed features.
- Implemented and verified features.
- Partially implemented features.
- Unverified assumptions.
- Research requirements.
- Deprecated approaches.

Model performance must be measured independently. Historical validation failures must remain documented and must not be hidden by subsequent development.

4. Current Development Foundation

The v6 development environment uses a FastAPI-based backend and a dedicated development branch.

The documented architecture includes market-data retrieval, data-quality handling, provider fallback, and versioned API endpoints.

Current development must preserve the separation between the newer v6 system and the legacy v4.4 deployment.

A successful automated test does not, by itself, establish that the latest code has been deployed successfully.

5. Long-Term Objective

The ultimate objective is to create a market intelligence platform that does more than tell a user what the market might do.

It should help explain:

- What is happening in the market.
- Why it may be happening.
- Which forces are influencing price.
- What the available evidence suggests.
- How reliable that evidence is.
- What different future scenarios could look like.
- What risks could invalidate the analysis.
- When uncertainty is too high to justify action.

The project should grow through rigorous research, careful engineering, transparent validation, and disciplined development.

The objective is not to build a machine that always predicts correctly. It is to build a system that reasons responsibly under uncertainty.