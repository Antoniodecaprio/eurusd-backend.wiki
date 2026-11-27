<h1>Product Architecture</h1>
<p><strong>Project:</strong> EUR/USD Distribution Forecaster<br />
<strong>Architecture version:</strong> 1.0<br />
<strong>Primary development branch:</strong> <code>v6-development</code><br />
<strong>Document status:</strong> Living architecture specification</p>
<hr />
<h2>1. Purpose of This Document</h2>
<p>This page defines the intended technical architecture of the EUR/USD Distribution Forecaster.</p>
<p>The application is designed as a modular financial intelligence and forecasting platform. It should not depend on a single data provider, one forecasting algorithm, or one technical indicator.</p>
<p>The architecture must support independent development, testing, replacement, and improvement of individual components without destabilizing the entire system.</p>
<p>A fundamental architectural principle is:</p>
<blockquote>
<p>Every important output should be traceable to its input data, source, processing method, timestamp, model version, and validation status.</p>
</blockquote>
<p>This document describes the target architecture. A component must not be considered implemented merely because it appears in this specification.</p>
<h2>2. High-Level Architecture</h2>
<p>The system is organized into interconnected layers.</p>
<ol>
<li>Market data acquisition</li>
<li>Data normalization and quality assurance</li>
<li>Market feature engineering</li>
<li>Technical analysis</li>
<li>Fundamental and macroeconomic intelligence</li>
<li>Quantitative forecasting</li>
<li>Model evaluation and validation</li>
<li>Evidence aggregation and decision support</li>
<li>Risk and scenario analysis</li>
<li>Backend API and application services</li>
<li>User interface and visualization</li>
<li>Storage, monitoring, security, and deployment</li>
</ol>
<p>Each layer should have a clearly defined responsibility.</p>
<pre><code class="language-text">                 EXTERNAL DATA SOURCES
       ┌──────────────┬──────────────┬──────────────┐
       │ Market Data  │ Macro / News │ Broker Data  │
       │ Providers    │ Sources      │ (Future)     │
       └──────┬───────┴──────┬───────┴──────┬───────┘
              │             │              │
              ▼             ▼              ▼
       ┌─────────────────────────────────────────┐
       │          DATA ACQUISITION LAYER         │
       └────────────────────┬────────────────────┘
                            ▼
       ┌─────────────────────────────────────────┐
       │     NORMALIZATION &amp; DATA QUALITY        │
       │  Freshness / Gaps / Outliers / Sources  │
       └────────────────────┬────────────────────┘
                            ▼
       ┌─────────────────────────────────────────┐
       │       FEATURE ENGINEERING LAYER         │
       └───────────┬─────────────────┬───────────┘
                   │                 │
                   ▼                 ▼
       ┌──────────────────┐  ┌──────────────────┐
       │ Technical        │  │ Macro / News     │
       │ Analysis         │  │ Intelligence     │
       └─────────┬────────┘  └─────────┬────────┘
                 │                    │
                 └──────────┬─────────┘
                            ▼
       ┌─────────────────────────────────────────┐
       │       QUANTITATIVE FORECASTING           │
       │  Models / Probabilities / Distributions │
       └────────────────────┬────────────────────┘
                            ▼
       ┌─────────────────────────────────────────┐
       │      VALIDATION &amp; MODEL MONITORING       │
       └────────────────────┬────────────────────┘
                            ▼
       ┌─────────────────────────────────────────┐
       │     EVIDENCE &amp; DECISION ENGINE           │
       │       BUY / SELL / HOLD / ABSTAIN        │
       └────────────────────┬────────────────────┘
                            ▼
       ┌─────────────────────────────────────────┐
       │       RISK &amp; SCENARIO ANALYSIS           │
       └────────────────────┬────────────────────┘
                            ▼
       ┌─────────────────────────────────────────┐
       │          BACKEND API LAYER               │
       └────────────────────┬────────────────────┘
                            ▼
       ┌─────────────────────────────────────────┐
       │      MOBILE APP / USER INTERFACE         │
       └─────────────────────────────────────────┘
</code></pre>
<h2>3. Market Data Acquisition Layer</h2>
<h3>Responsibility</h3>
<p>Acquire historical and current market information from external providers.</p>
<p>The system should eventually support multiple independent data sources rather than relying permanently on one provider.</p>
<h3>Initial provider arrangement</h3>
<p>The documented v6 development arrangement includes:</p>
<ul>
<li>Twelve Data as the configured primary provider when credentials are available.</li>
<li>Yahoo Finance as a fallback provider.</li>
</ul>
<p><strong>Important distinction:</strong> A fallback system is not the same as simultaneous multi-provider verification. If one provider fails and another supplies the data, the application has achieved continuity, not independent confirmation.</p>
<h3>Intended future capabilities</h3>
<ul>
<li>Multiple provider adapters.</li>
<li>Provider-specific error handling.</li>
<li>Rate-limit awareness.</li>
<li>Automatic failover.</li>
<li>Simultaneous source comparison.</li>
<li>Source reliability scoring.</li>
<li>Historical data retrieval.</li>
<li>Provider latency monitoring.</li>
<li>Provider-specific instrument mapping.</li>
</ul>
<h3>Data-source requirements</h3>
<p>Every market-data response should ideally retain:</p>
<ul>
<li>Instrument symbol.</li>
<li>Provider name.</li>
<li>Bid and ask, where available.</li>
<li>Open, high, low, and close.</li>
<li>Volume, where available.</li>
<li>Timeframe.</li>
<li>Source timestamp.</li>
<li>Retrieval timestamp.</li>
<li>Currency and price precision.</li>
<li>Data-quality status.</li>
</ul>
<p>The application must distinguish the time a candle represents from the time the server retrieved it.</p>
<h2>4. Data Normalization and Quality Assurance</h2>
<p>Different providers may represent the same instrument differently.</p>
<p>This layer converts their responses into a common internal format.</p>
<h3>Responsibilities</h3>
<ul>
<li>Standardize timestamps.</li>
<li>Standardize instrument identifiers.</li>
<li>Normalize candle structures.</li>
<li>Detect duplicate records.</li>
<li>Identify missing observations.</li>
<li>Detect abnormal price movements.</li>
<li>Detect stale data.</li>
<li>Check invalid OHLC relationships.</li>
<li>Track provider failures.</li>
<li>Preserve original source information.</li>
</ul>
<h3>Data-quality checks</h3>
<p>The application should assess:</p>
<p><strong>Freshness:</strong> Is the latest observation recent enough for the requested timeframe?</p>
<p><strong>Completeness:</strong> Are expected observations missing?</p>
<p><strong>Validity:</strong> Are the values structurally and numerically plausible?</p>
<p><strong>Consistency:</strong> Do different providers report materially different prices?</p>
<p><strong>Provenance:</strong> Can the application identify where the data originated?</p>
<p><strong>Alignment:</strong> Are timestamps and candle boundaries consistent with the intended market session?</p>
<p>A missing observation should not automatically be treated as a market movement or a zero-price event.</p>
<p>Weekends, holidays, market closures, and provider outages must be distinguished from genuine missing data.</p>
<h3>Broker alignment</h3>
<p>Broker candle boundaries may differ from those of public data providers.</p>
<p>The application must not claim that its historical candles match a particular broker until that alignment has been tested.</p>
<p>The existing documentation identifies broker alignment as unverified.</p>
<h2>5. Feature Engineering Layer</h2>
<p>This layer transforms raw market observations into useful analytical variables.</p>
<p>Examples include:</p>
<ul>
<li>Percentage returns.</li>
<li>Log returns.</li>
<li>Rolling volatility.</li>
<li>Average true range.</li>
<li>Moving averages.</li>
<li>Trend strength.</li>
<li>Price distance from moving averages.</li>
<li>Momentum.</li>
<li>RSI.</li>
<li>Rolling highs and lows.</li>
<li>Volatility regime features.</li>
<li>Mean-reversion measures.</li>
<li>Time-of-day and session variables.</li>
</ul>
<p>Features must be calculated using information that would genuinely have been available at the time of the forecast.</p>
<p>This is essential to prevent look-ahead bias.</p>
<p>Features must also be documented with their formulas, lookback periods, input requirements, and timeframe.</p>
<h2>6. Technical Analysis Layer</h2>
<p>The technical analysis engine evaluates market structure and price behaviour.</p>
<p>Its purpose is to describe market conditions, not to manufacture certainty.</p>
<h3>Intended analytical categories</h3>
<p><strong>Trend analysis</strong></p>
<ul>
<li>Direction.</li>
<li>Trend strength.</li>
<li>Moving-average structure.</li>
<li>Higher highs and higher lows.</li>
<li>Lower highs and lower lows.</li>
</ul>
<p><strong>Momentum analysis</strong></p>
<ul>
<li>RSI.</li>
<li>Rate of change.</li>
<li>Momentum divergence.</li>
<li>Acceleration and deceleration.</li>
</ul>
<p><strong>Volatility analysis</strong></p>
<ul>
<li>ATR.</li>
<li>Historical volatility.</li>
<li>Volatility expansion.</li>
<li>Volatility contraction.</li>
</ul>
<p><strong>Price structure</strong></p>
<ul>
<li>Support and resistance.</li>
<li>Breakouts and failed breakouts.</li>
<li>Range conditions.</li>
<li>Key swing levels.</li>
</ul>
<p><strong>Mean-reversion analysis</strong></p>
<ul>
<li>Distance from a reference mean.</li>
<li>Standardized price deviation.</li>
<li>Reversion speed estimates.</li>
<li>Evidence of trend persistence versus reversion.</li>
</ul>
<h3>Important rule</h3>
<p>Indicators are not independent evidence merely because they have different names.</p>
<p>For example, RSI, moving averages, and MACD may all respond to related price movements. The system must account for correlation when combining evidence.</p>
<h2>7. Fundamental and Macroeconomic Intelligence Layer</h2>
<p>This layer evaluates economic and geopolitical developments that may affect EUR/USD.</p>
<h3>Euro-area information</h3>
<ul>
<li>European Central Bank decisions.</li>
<li>ECB speeches and communications.</li>
<li>Inflation.</li>
<li>GDP growth.</li>
<li>Employment.</li>
<li>Business activity.</li>
<li>Bond yields.</li>
<li>Fiscal developments.</li>
<li>Banking and financial stability.</li>
</ul>
<h3>United States information</h3>
<ul>
<li>Federal Reserve decisions.</li>
<li>FOMC statements and minutes.</li>
<li>Inflation and employment.</li>
<li>GDP and consumption.</li>
<li>Treasury yields.</li>
<li>Labour-market conditions.</li>
<li>Fiscal and financial developments.</li>
</ul>
<h3>Wider market context</h3>
<ul>
<li>Geopolitical developments.</li>
<li>Global risk sentiment.</li>
<li>Energy prices.</li>
<li>Dollar strength.</li>
<li>Equity-market conditions.</li>
<li>Major international economic developments.</li>
</ul>
<h3>Economic calendar</h3>
<p>The system should eventually provide:</p>
<ul>
<li>Event name.</li>
<li>Currency affected.</li>
<li>Scheduled release time.</li>
<li>Kampala time conversion.</li>
<li>Previous reading.</li>
<li>Consensus forecast.</li>
<li>Actual reading.</li>
<li>Surprise relative to expectations.</li>
<li>Impact classification.</li>
<li>Source and publication time.</li>
</ul>
<p>Scheduled event times must be converted using the relevant date's timezone rules. The application should not rely on a permanently fixed UTC offset for every external market.</p>
<h3>News interpretation</h3>
<p>News analysis should distinguish:</p>
<ol>
<li>What happened.</li>
<li>What the market expected.</li>
<li>What was actually reported.</li>
<li>Whether the result surprised the market.</li>
<li>Which currency may be affected.</li>
<li>Whether the market had already priced in the development.</li>
</ol>
<p>A headline alone should never be treated as sufficient evidence for a trade.</p>
<h2>8. Quantitative Forecasting Layer</h2>
<p>This is the mathematical forecasting component.</p>
<p>It should estimate possible future price distributions rather than simply outputting one supposedly certain future price.</p>
<h3>Original long-horizon model concept</h3>
<p>The original model concept combines:</p>
<ul>
<li>Ornstein–Uhlenbeck mean reversion.</li>
<li>A purchasing-power-parity equilibrium anchor.</li>
<li>A two-regime Gaussian mixture volatility structure.</li>
<li>Probabilistic future price distributions.</li>
<li>Fan-chart visualization.</li>
</ul>
<p>The model is intended to investigate long-run exchange-rate behaviour.</p>
<p>The original concept also explored forecasts extending as far as ten years.</p>
<p>These long-horizon projections must be clearly distinguished from short-term trading forecasts.</p>
<h3>Shorter-horizon forecasting</h3>
<p>The platform also intends to support shorter analytical horizons, including:</p>
<ul>
<li>M15.</li>
<li>H1.</li>
<li>H4.</li>
<li>D1.</li>
</ul>
<p>H4 may be derived from H1 data, subject to correct candle construction.</p>
<p>Potential short-horizon model inputs include:</p>
<ul>
<li>Returns.</li>
<li>Trend features.</li>
<li>RSI.</li>
<li>ATR.</li>
<li>Volatility regimes.</li>
<li>Price deviations.</li>
<li>Macro variables.</li>
<li>Market-session information.</li>
</ul>
<p>Machine-learning models such as Random Forest or XGBoost may be investigated, but they must not be described as validated or operational until implemented and tested.</p>
<h3>Forecast outputs</h3>
<p>Depending on the model and horizon, outputs may include:</p>
<ul>
<li>Expected return.</li>
<li>Median forecast.</li>
<li>Prediction intervals.</li>
<li>Probability of an upward move.</li>
<li>Probability of a downward move.</li>
<li>Probability of remaining within a range.</li>
<li>Volatility estimate.</li>
<li>Scenario distributions.</li>
<li>Model confidence and validation status.</li>
</ul>
<p>A forecast probability is not a guarantee of the outcome.</p>
<h2>9. Model Validation and Monitoring</h2>
<p>A model should not be trusted simply because it produces convincing charts or plausible numbers.</p>
<p>Every forecasting model must undergo independent evaluation.</p>
<h3>Validation principles</h3>
<ul>
<li>Use chronological walk-forward testing.</li>
<li>Do not randomly shuffle time-series observations.</li>
<li>Prevent future information from entering historical features.</li>
<li>Apply appropriate purging or embargo when forecast horizons overlap.</li>
<li>Keep a final untouched holdout period.</li>
<li>Fit preprocessing and calibration only on training data.</li>
<li>Compare performance against simple baselines.</li>
</ul>
<h3>Evaluation metrics</h3>
<p>Depending on the forecast task:</p>
<ul>
<li>Brier score.</li>
<li>Log loss.</li>
<li>Calibration curves.</li>
<li>Mean absolute error.</li>
<li>Root mean squared error.</li>
<li>Prediction-interval coverage.</li>
<li>Prediction-interval width.</li>
<li>Directional accuracy.</li>
<li>Performance after realistic transaction costs.</li>
</ul>
<h3>Existing historical warning</h3>
<p>The earlier v4.4 validation record reported:</p>
<ul>
<li>Brier score: 0.3823.</li>
<li>Baseline Brier score: 0.2126.</li>
<li>Brier skill score: -0.7981.</li>
<li>Forecast validity: false.</li>
<li>Decision: HOLD.</li>
</ul>
<p>This historical result must remain visible in project documentation. It must not be represented as evidence that the newer v6 model has passed validation.</p>
<h3>Model monitoring</h3>
<p>The application should eventually monitor:</p>
<ul>
<li>Forecast accuracy over time.</li>
<li>Calibration deterioration.</li>
<li>Data distribution changes.</li>
<li>Model drift.</li>
<li>Performance by timeframe.</li>
<li>Performance by volatility regime.</li>
<li>Performance around major economic events.</li>
</ul>
<p>A model that stops performing adequately should be downgraded, suspended, or marked unavailable.</p>
<h2>10. Evidence Aggregation and Decision Engine</h2>
<p>This component combines information from the other analytical layers.</p>
<p>Its purpose is to produce a transparent assessment of the market.</p>
<h3>Possible evidence inputs</h3>
<ul>
<li>Market-data quality.</li>
<li>Technical conditions.</li>
<li>Trend and momentum.</li>
<li>Volatility.</li>
<li>Macro environment.</li>
<li>Economic calendar.</li>
<li>News developments.</li>
<li>Forecast distribution.</li>
<li>Model validation.</li>
<li>Risk conditions.</li>
</ul>
<h3>Decision states</h3>
<p><strong>BUY:</strong> Evidence supports a bullish EUR/USD scenario under the system's defined criteria.</p>
<p><strong>SELL:</strong> Evidence supports a bearish EUR/USD scenario under the system's defined criteria.</p>
<p><strong>HOLD:</strong> Evidence is insufficient, conflicting, weak, or unsuitable for action.</p>
<p><strong>ABSTAIN:</strong> The system cannot responsibly produce a decision because essential data or model requirements have failed.</p>
<p>HOLD and ABSTAIN are not system failures. They are legitimate outputs.</p>
<h3>Explainability requirements</h3>
<p>Every decision should explain:</p>
<ul>
<li>What supports the decision.</li>
<li>What contradicts it.</li>
<li>Which evidence is strongest.</li>
<li>Which evidence is weak or unavailable.</li>
<li>What assumptions are being made.</li>
<li>What would invalidate the current assessment.</li>
<li>Whether the model is validated for the relevant horizon.</li>
</ul>
<p>The system must not hide conflicting evidence behind one numerical confidence score.</p>
<h2>11. Risk and Scenario Analysis Layer</h2>
<p>This layer translates analytical findings into risk information.</p>
<p>It is not an automatic trade-execution engine.</p>
<h3>Intended features</h3>
<ul>
<li>Position-size calculations.</li>
<li>Risk-per-trade calculations.</li>
<li>Stop-loss distance analysis.</li>
<li>Reward-to-risk calculations.</li>
<li>Volatility-adjusted risk estimates.</li>
<li>Scenario analysis.</li>
<li>Drawdown monitoring.</li>
<li>Exposure monitoring.</li>
<li>Economic-event risk warnings.</li>
</ul>
<h3>Risk-first principles</h3>
<ul>
<li>A trade signal does not justify risking an unsuitable amount.</li>
<li>Position size must be calculated from account equity, permitted risk, and stop distance.</li>
<li>Confidence must never be used as a substitute for risk management.</li>
<li>The application should discourage trading when data is stale or the model is invalid.</li>
<li>Demo testing should precede any consideration of live execution.</li>
</ul>
<p>Live broker execution is outside the current approved scope.</p>
<h2>12. Backend API Layer</h2>
<p>The backend exposes analytical services to the user interface and other authorized clients.</p>
<h3>Current documented foundation</h3>
<p>The v6 development foundation includes:</p>
<ul>
<li>FastAPI application.</li>
<li><code>v6_app.py</code> entry point.</li>
<li><code>v6/market_data.py</code>.</li>
<li><code>v6/data_quality.py</code>.</li>
<li><code>v6/twelvedata.py</code>.</li>
<li><code>requirements-v6.txt</code>.</li>
</ul>
<p>Documented endpoints include:</p>

Endpoint | Purpose
-- | --
/health | Basic service health
/v6/status | Configured provider and service status
/v6/market-quality | Market-data quality information
/v6/market-snapshot-lite | Compact market-data snapshot


<p>A feature must only be labelled IMPLEMENTED-VERIFIED when there is evidence such as working code, successful tests, or verified deployed behaviour.</p>
<p>The Wiki is a living technical record. Whenever the architecture changes, update this page and the relevant detailed page rather than allowing the documentation to contradict the actual system.</p>
<p><strong>End of Product Architecture.</strong></p>
