<h1>Technical Analysis &amp; Market Structure</h1>
<p><strong>Project:</strong> EUR/USD Distribution Forecaster<br />
<strong>Architecture area:</strong> Technical Analysis<br />
<strong>Priority:</strong> High<br />
<strong>Document status:</strong> Living technical specification</p>
<hr />
<h2>1. Purpose</h2>
<p>The Technical Analysis Engine evaluates price behaviour, market structure, momentum, volatility, and potential changes in market conditions.</p>
<p>Its purpose is not to generate trading signals from isolated indicators. It must interpret how different aspects of price behaviour interact and determine whether the available evidence supports a bullish, bearish, neutral, or uncertain market scenario.</p>
<p>The engine should answer questions such as:</p>
<ul>
<li>Is EUR/USD trending or ranging?</li>
<li>Is the current trend strengthening or weakening?</li>
<li>Is price approaching an important structural level?</li>
<li>Is momentum confirming the price movement?</li>
<li>Is volatility expanding or contracting?</li>
<li>Is the market breaking out or rejecting a level?</li>
<li>Is the current movement consistent across timeframes?</li>
<li>Is the market behaving unusually?</li>
<li>What evidence would invalidate the current interpretation?</li>
</ul>
<p><strong>Core principle:</strong> Technical analysis should explain market behaviour, not manufacture certainty.</p>
<h2>2. Analytical Framework</h2>
<p>The engine should organize technical analysis into distinct evidence categories.</p>
<ol>
<li>Market structure.</li>
<li>Trend direction and strength.</li>
<li>Momentum.</li>
<li>Volatility.</li>
<li>Support and resistance.</li>
<li>Breakouts and reversals.</li>
<li>Mean reversion.</li>
<li>Candlestick and price-action behaviour.</li>
<li>Multi-timeframe alignment.</li>
<li>Market-session context.</li>
</ol>
<p>These categories should be evaluated individually before being combined.</p>
<p>The system must distinguish between a measurement, its interpretation, and the conclusion drawn from it.</p>
<p>For example:</p>
<ul>
<li>Measurement: RSI is 72.</li>
<li>Interpretation: Momentum is elevated under the selected RSI settings.</li>
<li>Possible implication: Price may be extended, but strong trends can remain overbought.</li>
<li>Conclusion: RSI alone does not establish a SELL opportunity.</li>
</ul>
<h2>3. Market Structure Analysis</h2>
<p>Market structure describes how price forms successive highs and lows.</p>
<p>It provides context for understanding whether buyers or sellers are controlling the broader price movement.</p>
<h3>3.1 Bullish structure</h3>
<p>A bullish structure generally develops through:</p>
<ul>
<li>Higher highs.</li>
<li>Higher lows.</li>
<li>Successful upward breaks of previous swing highs.</li>
<li>Support forming above previous support.</li>
<li>Buyers defending important retracement levels.</li>
</ul>
<p>A sequence of higher highs and higher lows suggests that buyers are maintaining control.</p>
<p>However, one isolated higher high does not automatically establish a sustained bullish trend.</p>
<h3>3.2 Bearish structure</h3>
<p>A bearish structure generally develops through:</p>
<ul>
<li>Lower highs.</li>
<li>Lower lows.</li>
<li>Successful downward breaks of previous swing lows.</li>
<li>Resistance forming below previous resistance.</li>
<li>Sellers defending important retracement levels.</li>
</ul>
<p>A sequence of lower highs and lower lows suggests sustained selling pressure.</p>
<h3>3.3 Range-bound structure</h3>
<p>A ranging market may exhibit:</p>
<ul>
<li>Repeated rejection near resistance.</li>
<li>Repeated support near a lower boundary.</li>
<li>Limited directional progress.</li>
<li>Price oscillating between identifiable levels.</li>
<li>Weak or inconsistent trend strength.</li>
</ul>
<p>The system should identify when a market is ranging rather than forcing a bullish or bearish interpretation.</p>
<h3>3.4 Swing-point identification</h3>
<p>The engine should identify meaningful swing highs and swing lows.</p>
<p>Possible approaches include:</p>
<ul>
<li>Local extrema.</li>
<li>Fractal-based swing detection.</li>
<li>ATR-filtered swing detection.</li>
<li>Zigzag-style structural analysis.</li>
</ul>
<p>Swing detection must avoid look-ahead bias.</p>
<p>A swing point that requires future candles to confirm must not be treated as known at the original candle's timestamp during historical backtesting.</p>
<h2>4. Trend Identification</h2>
<p>Trend analysis should evaluate both direction and strength.</p>
<p>A market may have a bullish direction but weak trend strength. It may also have strong momentum without a stable longer-term trend.</p>
<h3>4.1 Moving averages</h3>
<p>Potential indicators include:</p>
<ul>
<li>Simple Moving Average (SMA).</li>
<li>Exponential Moving Average (EMA).</li>
</ul>
<p>Possible uses:</p>
<ul>
<li>Trend direction.</li>
<li>Dynamic reference levels.</li>
<li>Moving-average slopes.</li>
<li>Price displacement from averages.</li>
<li>Short-term versus long-term trend comparison.</li>
</ul>
<p>A possible configuration for research:</p>
<ul>
<li>EMA 20.</li>
<li>EMA 50.</li>
<li>EMA 200.</li>
</ul>
<p>These are candidate settings, not universally optimal parameters.</p>
<h3>4.2 Moving-average relationships</h3>
<p>Examples:</p>
<ul>
<li>EMA 20 above EMA 50: potential short-term bullish structure.</li>
<li>EMA 20 below EMA 50: potential short-term bearish structure.</li>
<li>Price above EMA 200: potential longer-term bullish context.</li>
<li>Price below EMA 200: potential longer-term bearish context.</li>
</ul>
<p>These relationships must be interpreted alongside actual market structure.</p>
<p>Moving-average crossovers are lagging measurements and should not independently trigger trades.</p>
<h3>4.3 Trend strength</h3>
<p>Potential measurements include:</p>
<ul>
<li>ADX.</li>
<li>Moving-average slope.</li>
<li>Directional movement.</li>
<li>Price progression.</li>
<li>Swing structure.</li>
<li>Trend persistence.</li>
</ul>
<p>ADX measures trend strength rather than directly identifying bullish or bearish direction.</p>
<p>The system should avoid interpreting a high ADX reading as automatically bullish or bearish.</p>
<h2>5. Momentum Analysis</h2>
<p>Momentum analysis examines the speed and persistence of price movement.</p>
<p>It helps determine whether directional movement is strengthening, weakening, or becoming inconsistent.</p>
<h3>5.1 Relative Strength Index</h3>
<p>RSI is a momentum oscillator.</p>
<p>A conventional interpretation uses:</p>
<ul>
<li>Above 70: traditionally considered overbought.</li>
<li>Below 30: traditionally considered oversold.</li>
<li>Around 50: a possible momentum balance reference.</li>
</ul>
<p>However, these thresholds are contextual.</p>
<p>In a strong bullish trend, RSI may remain above 70 for extended periods. In a strong bearish trend, RSI may remain below 30.</p>
<p>The system must not treat overbought as an automatic SELL instruction or oversold as an automatic BUY instruction.</p>
<h3>5.2 MACD</h3>
<p>MACD evaluates the relationship between moving averages.</p>
<p>Potential uses:</p>
<ul>
<li>Momentum direction.</li>
<li>Signal-line crossovers.</li>
<li>Histogram expansion or contraction.</li>
<li>Momentum divergence.</li>
</ul>
<p>MACD and moving averages are related measurements. They should not be counted as fully independent confirmation.</p>
<h3>5.3 Rate of Change</h3>
<p>Rate of Change measures the percentage change in price over a specified lookback period.</p>
<p>It can help identify:</p>
<ul>
<li>Acceleration.</li>
<li>Deceleration.</li>
<li>Momentum reversals.</li>
<li>Differences between short-term and longer-term movement.</li>
</ul>
<h3>5.4 Momentum divergence</h3>
<p>Divergence occurs when price movement and an oscillator develop different patterns.</p>
<p>Examples:</p>
<p><strong>Bearish divergence:</strong> Price forms a higher high while an oscillator forms a lower high.</p>
<p><strong>Bullish divergence:</strong> Price forms a lower low while an oscillator forms a higher low.</p>
<p>Divergence can indicate weakening momentum, but it does not guarantee a reversal.</p>
<p>The system should record divergence as contextual evidence and identify whether price structure confirms it.</p>
<h2>6. Volatility Analysis</h2>
<p>Volatility measures how widely prices fluctuate.</p>
<p>It is essential because the same price movement can have different meanings under different volatility conditions.</p>
<h3>6.1 Average True Range</h3>
<p>ATR measures average price movement over a selected period.</p>
<p>Potential applications:</p>
<ul>
<li>Stop-distance research.</li>
<li>Volatility classification.</li>
<li>Candle-range analysis.</li>
<li>Breakout assessment.</li>
<li>Position-sizing calculations.</li>
</ul>
<p>ATR does not indicate direction.</p>
<p>A high ATR means greater recent price movement, not necessarily bullish or bearish momentum.</p>
<h3>6.2 Historical volatility</h3>
<p>Historical volatility can be estimated from returns over a defined period.</p>
<p>The engine should distinguish:</p>
<ul>
<li>Short-term volatility.</li>
<li>Medium-term volatility.</li>
<li>Longer-term volatility.</li>
</ul>
<p>The selected return frequency and annualization method must be documented.</p>
<h3>6.3 Volatility expansion</h3>
<p>Volatility expansion occurs when price fluctuations increase.</p>
<p>Possible evidence:</p>
<ul>
<li>Increasing ATR.</li>
<li>Wider candle ranges.</li>
<li>Increasing absolute returns.</li>
<li>Wider Bollinger Bands.</li>
<li>Greater realized volatility.</li>
</ul>
<p>Volatility expansion may accompany breakouts, economic announcements, or unstable market conditions.</p>
<h3>6.4 Volatility contraction</h3>
<p>Volatility contraction occurs when price fluctuations become smaller.</p>
<p>Possible evidence:</p>
<ul>
<li>Declining ATR.</li>
<li>Narrower candle ranges.</li>
<li>Narrower Bollinger Bands.</li>
<li>Lower realized volatility.</li>
</ul>
<p>A contraction may precede a larger movement, but it does not reliably identify the direction of that movement.</p>
<h2>7. Support and Resistance</h2>
<p>Support and resistance describe areas where price has historically experienced buying or selling pressure.</p>
<p>They should generally be represented as zones rather than perfectly precise lines.</p>
<h3>7.1 Support</h3>
<p>Support is an area where downward movement may encounter buying interest.</p>
<p>Potential evidence:</p>
<ul>
<li>Previous swing lows.</li>
<li>Repeated price rejection.</li>
<li>Historical consolidation.</li>
<li>Previous breakout levels.</li>
<li>Significant volume or liquidity evidence where reliable data exists.</li>
</ul>
<h3>7.2 Resistance</h3>
<p>Resistance is an area where upward movement may encounter selling interest.</p>
<p>Potential evidence:</p>
<ul>
<li>Previous swing highs.</li>
<li>Repeated rejection.</li>
<li>Historical consolidation.</li>
<li>Previous breakdown levels.</li>
<li>Significant price reaction zones.</li>
</ul>
<h3>7.3 Level strength</h3>
<p>The system may evaluate levels using:</p>
<ul>
<li>Number of meaningful reactions.</li>
<li>Recency.</li>
<li>Magnitude of previous reactions.</li>
<li>Time spent near the level.</li>
<li>Confluence with broader market structure.</li>
<li>Whether the level has already been broken and retested.</li>
</ul>
<p>Repeated touches do not automatically make a level stronger. Repeated tests can also weaken the orders supporting a level.</p>
<h3>7.4 Support-resistance role reversal</h3>
<p>A broken support level may later act as resistance.</p>
<p>A broken resistance level may later act as support.</p>
<p>The system should distinguish a confirmed structural break from a temporary move beyond a level.</p>
<h2>8. Breakout and False-Breakout Detection</h2>
<p>A breakout occurs when price moves beyond an established structural boundary.</p>
<p>However, not every movement beyond support or resistance represents a sustained breakout.</p>
<h3>8.1 Breakout evidence</h3>
<p>Potential evidence includes:</p>
<ul>
<li>Candle close beyond the level.</li>
<li>Increased volatility.</li>
<li>Strong directional movement.</li>
<li>Sustained price acceptance beyond the level.</li>
<li>Successful retest.</li>
<li>Consistent higher-timeframe structure.</li>
</ul>
<h3>8.2 False breakout</h3>
<p>A false breakout occurs when price moves beyond a level but fails to sustain the movement.</p>
<p>Potential warning signs:</p>
<ul>
<li>Immediate rejection.</li>
<li>Return into the previous range.</li>
<li>Weak follow-through.</li>
<li>Failed retest.</li>
<li>Conflicting higher-timeframe structure.</li>
</ul>
<p>The system should classify breakout evidence by strength rather than treating every level crossing as a signal.</p>
<h2>9. Candlestick and Price-Action Analysis</h2>
<p>Candlestick analysis should focus on the relationship between open, high, low, and close.</p>
<p>Potential patterns include:</p>
<ul>
<li>Pin bars.</li>
<li>Engulfing candles.</li>
<li>Inside bars.</li>
<li>Outside bars.</li>
<li>Doji candles.</li>
<li>Strong directional candles.</li>
<li>Long-wick rejection candles.</li>
</ul>
<h3>Interpretation requirements</h3>
<p>A candlestick pattern should be evaluated using:</p>
<ul>
<li>Its location.</li>
<li>The preceding price structure.</li>
<li>The timeframe.</li>
<li>Volatility conditions.</li>
<li>The surrounding candles.</li>
<li>Whether subsequent price action confirms the interpretation.</li>
</ul>
<p>A bullish engulfing candle in the middle of a strong bearish trend is not equivalent to one appearing after a confirmed support rejection.</p>
<p>Candlestick names should never replace contextual analysis.</p>
<h2>10. Mean-Reversion Analysis</h2>
<p>Mean reversion examines whether price has moved unusually far from a reference value and whether historical behaviour suggests a tendency to return.</p>
<p>Potential measurements include:</p>
<ul>
<li>Rolling mean.</li>
<li>Standard deviation.</li>
<li>Z-score.</li>
<li>Distance from moving average.</li>
<li>Bollinger Band position.</li>
<li>Historical reversion speed.</li>
</ul>
<p>A standardized deviation may be calculated as:</p>
<pre><code class="language-text">Z-score = (Price - Rolling Mean) / Rolling Standard Deviation
</code></pre>
<p>A large positive z-score indicates that price is above its selected reference mean.</p>
<p>A large negative z-score indicates that price is below its selected reference mean.</p>
<p>However, a large deviation does not prove that price will reverse.</p>
<p>Strong trends can remain far from their historical averages.</p>
<p>The engine must evaluate whether current conditions support mean reversion or continued directional movement.</p>
<h2>11. Multi-Timeframe Analysis</h2>
<p>The application should evaluate market conditions across multiple timeframes.</p>
<p>Initial documented timeframes:</p>
<ul>
<li>M15.</li>
<li>H1.</li>
<li>H4.</li>
<li>D1.</li>
</ul>
<h3>11.1 Role of each timeframe</h3>
<p><strong>M15 — Short-term execution context</strong></p>
<p>Useful for studying:</p>
<ul>
<li>Short-term price structure.</li>
<li>Local momentum.</li>
<li>Intraday volatility.</li>
<li>Entry-area behaviour.</li>
</ul>
<p><strong>H1 — Intraday analytical context</strong></p>
<p>Useful for:</p>
<ul>
<li>Intraday trend.</li>
<li>Momentum development.</li>
<li>Structural levels.</li>
<li>Short-term directional consistency.</li>
</ul>
<p><strong>H4 — Intermediate context</strong></p>
<p>Useful for:</p>
<ul>
<li>Broader intraday structure.</li>
<li>Major swings.</li>
<li>More significant support and resistance.</li>
<li>Intermediate trend conditions.</li>
</ul>
<p><strong>D1 — Broader market context</strong></p>
<p>Useful for:</p>
<ul>
<li>Major directional structure.</li>
<li>Longer-term support and resistance.</li>
<li>Larger market regimes.</li>
<li>Broader price positioning.</li>
</ul>
<h3>11.2 Timeframe disagreement</h3>
<p>Different timeframes may legitimately show different directions.</p>
<p>For example:</p>
<ul>
<li>D1 may be bullish.</li>
<li>H4 may be bearish during a correction.</li>
<li>H1 may be ranging.</li>
<li>M15 may show a short-term bullish recovery.</li>
</ul>
<p>This is not necessarily a data error.</p>
<p>The system should explain the hierarchy of these conditions rather than forcing all timeframes into one direction.</p>
<h3>11.3 Timeframe weighting</h3>
<p>The system may assign different analytical roles to each timeframe.</p>
<p>However, weights must be:</p>
<ul>
<li>Explicitly defined.</li>
<li>Justified.</li>
<li>Tested historically.</li>
<li>Reviewed for redundancy.</li>
<li>Appropriate to the intended forecast horizon.</li>
</ul>
<p>The system must not assume that adding more timeframes automatically improves accuracy.</p>
<h2>12. Market Sessions and Time Context</h2>
<p>EUR/USD behaviour may vary across trading sessions.</p>
<p>The application should eventually identify:</p>
<ul>
<li>Asian session.</li>
<li>London session.</li>
<li>New York session.</li>
<li>London-New York overlap.</li>
<li>Session transitions.</li>
<li>Major scheduled economic releases.</li>
</ul>
<p>All session calculations should use timezone-aware timestamps.</p>
<p>The application should display event and checkpoint times in Kampala time (Africa/Kampala, UTC+3), while preserving the original source timezone.</p>
<p>Session labels are contextual variables, not independent proof of future direction.</p>
<h2>13. Indicator Dependency and Evidence Independence</h2>
<p>This is a central design requirement.</p>
<p>A common analytical mistake is to assume that a larger number of indicators automatically creates stronger evidence.</p>
<p>For example:</p>
<ul>
<li>RSI uses price changes.</li>
<li>MACD uses moving averages of price.</li>
<li>Moving-average crossovers use price history.</li>
<li>Momentum indicators often measure related changes in price.</li>
</ul>
<p>These indicators may describe overlapping information.</p>
<p>If five indicators all respond to the same underlying price movement, the system must not count them as five independent confirmations.</p>
<h3>13.1 Evidence categories</h3>
<p>The engine should organize evidence into broader groups:</p>
<ol>
<li>Price structure.</li>
<li>Trend.</li>
<li>Momentum.</li>
<li>Volatility.</li>
<li>Macro and fundamental context.</li>
<li>Market positioning or flow data, where reliable and available.</li>
<li>Independent data-source confirmation.</li>
</ol>
<h3>13.2 Correlation awareness</h3>
<p>Potential approaches:</p>
<ul>
<li>Correlation analysis.</li>
<li>Feature clustering.</li>
<li>Principal component analysis.</li>
<li>Redundancy detection.</li>
<li>Feature ablation.</li>
<li>Out-of-sample contribution testing.</li>
</ul>
<p>These are candidate techniques and must be evaluated before adoption.</p>
<h3>13.3 Incremental evidence value</h3>
<p>An indicator should only receive additional weight if it contributes useful information beyond what the existing evidence already provides.</p>
<p>The application should test whether adding a feature improves out-of-sample forecasting performance.</p>
<p>If removing an indicator makes no meaningful difference, the system should question whether that indicator deserves a major role.</p>
<h2>14. Technical Evidence Scoring</h2>
<p>The engine may eventually calculate category-level evidence scores.</p>
<p>An illustrative structure:</p>

Category | Possible output
-- | --
Market structure | Bullish / Bearish / Neutral
Trend | Bullish / Bearish / Weak
Momentum | Positive / Negative / Mixed
Volatility | Low / Normal / High
Support and resistance | Supportive / Restrictive / Unclear
Breakout evidence | Confirmed / Weak / Failed / None
Mean reversion | Supported / Not supported / Unclear
Multi-timeframe context | Aligned / Mixed / Conflicting


<p>A combined technical assessment may be calculated later.</p>
<p>However, numerical scoring must not hide:</p>
<ul>
<li>Missing evidence.</li>
<li>Correlated indicators.</li>
<li>Conflicting conditions.</li>
<li>Poor historical reliability.</li>
<li>Unvalidated parameter choices.</li>
</ul>
<p>The engine must retain the original category-level findings.</p>
<h2>15. Technical Scenario Generation</h2>
<p>The system should generate conditional market scenarios rather than unconditional predictions.</p>
<h3>Bullish scenario</h3>
<p>Example conditions:</p>
<ul>
<li>Bullish structure.</li>
<li>Price holds above important support.</li>
<li>Momentum improves.</li>
<li>A resistance break receives follow-through.</li>
<li>Higher-timeframe conditions are supportive.</li>
</ul>
<p>Possible invalidation:</p>
<ul>
<li>Failure of support.</li>
<li>Confirmed bearish structural break.</li>
<li>Sustained rejection after the breakout.</li>
</ul>
<h3>Bearish scenario</h3>
<p>Example conditions:</p>
<ul>
<li>Bearish structure.</li>
<li>Price remains below important resistance.</li>
<li>Momentum weakens.</li>
<li>Support breaks with follow-through.</li>
<li>Higher-timeframe conditions are supportive.</li>
</ul>
<p>Possible invalidation:</p>
<ul>
<li>Recovery above resistance.</li>
<li>Confirmed bullish structural break.</li>
<li>Sustained acceptance above the broken level.</li>
</ul>
<h3>Range-bound scenario</h3>
<p>Example conditions:</p>
<ul>
<li>Repeated rejection at range boundaries.</li>
<li>Weak directional progress.</li>
<li>Limited trend strength.</li>
<li>Price remains inside established boundaries.</li>
</ul>
<p>Possible invalidation:</p>
<ul>
<li>Sustained acceptance outside the range.</li>
<li>Confirmed structural breakout.</li>
</ul>
<h3>Uncertain scenario</h3>
<p>The system should explicitly classify conditions as uncertain when:</p>
<ul>
<li>Structure is unclear.</li>
<li>Timeframes conflict.</li>
<li>Momentum is inconsistent.</li>
<li>Price is between important levels.</li>
<li>Volatility is abnormal.</li>
<li>Data quality is insufficient.</li>
</ul>
<h2>16. Technical Analysis and Fundamental Context</h2>
<p>Technical and fundamental evidence should be evaluated separately before being combined.</p>
<p>A technical bullish setup may exist during a period of negative euro-area economic developments.</p>
<p>Similarly, a bearish technical structure may appear shortly before a major positive economic surprise.</p>
<p>The application should:</p>
<ul>
<li>Preserve the technical assessment.</li>
<li>Preserve the fundamental assessment.</li>
<li>Identify agreement or disagreement.</li>
<li>Explain relevant event risks.</li>
<li>Avoid assuming that one category must always dominate.</li>
</ul>
<p>The final decision engine should consider the forecast horizon and the reliability of each input.</p>
<h2>17. Backtesting and Validation Requirements</h2>
<p>Every technical strategy or feature must be tested historically.</p>
<p>Requirements:</p>
<ul>
<li>Chronological data splits.</li>
<li>No look-ahead bias.</li>
<li>No future-confirmed swing points used prematurely.</li>
<li>Realistic spreads and transaction costs.</li>
<li>Slippage assumptions.</li>
<li>Appropriate trading-session treatment.</li>
<li>Sufficient sample size.</li>
<li>Out-of-sample evaluation.</li>
<li>Comparison against simple baselines.</li>
</ul>
<p>Potential evaluation metrics:</p>
<ul>
<li>Directional accuracy.</li>
<li>Precision and recall for defined event labels.</li>
<li>Brier score for probability outputs.</li>
<li>Log loss.</li>
<li>Calibration.</li>
<li>Average return after costs.</li>
<li>Maximum drawdown.</li>
<li>Risk-adjusted performance.</li>
<li>Performance across volatility regimes.</li>
</ul>
<p>A technically convincing setup is not necessarily a profitable trading strategy.</p>
<h2>18. API and Output Requirements</h2>
<p>The technical analysis service should eventually return structured results.</p>
<p>Illustrative response:</p>
<pre><code class="language-json">{
  &quot;symbol&quot;: &quot;EUR/USD&quot;,
  &quot;timeframe&quot;: &quot;H1&quot;,
  &quot;analysis_timestamp&quot;: &quot;2026-11-27T09:00:00Z&quot;,
  &quot;market_structure&quot;: &quot;BULLISH&quot;,
  &quot;trend&quot;: &quot;MODERATE_BULLISH&quot;,
  &quot;momentum&quot;: &quot;MIXED&quot;,
  &quot;volatility&quot;: &quot;ELEVATED&quot;,
  &quot;support_zones&quot;: [],
  &quot;resistance_zones&quot;: [],
  &quot;breakout_status&quot;: &quot;NOT_CONFIRMED&quot;,
  &quot;mean_reversion_status&quot;: &quot;UNCLEAR&quot;,
  &quot;technical_assessment&quot;: &quot;MIXED&quot;,
  &quot;warnings&quot;: [],
  &quot;data_quality&quot;: &quot;REQUIRES_VALIDATION&quot;
}
</code></pre>
<p>All values are illustrative.</p>
<p>The actual response must include sufficient metadata to explain the assessment and identify the data used.</p>
<h2>19. User Interface Requirements</h2>
<p>The technical analysis interface should make the reasoning understandable.</p>
<p>Suggested displays:</p>
<p><strong>Market structure panel</strong></p>
<ul>
<li>Recent swing highs.</li>
<li>Recent swing lows.</li>
<li>Current structure classification.</li>
<li>Important structural breaks.</li>
</ul>
<p><strong>Trend panel</strong></p>
<ul>
<li>Trend direction.</li>
<li>Trend strength.</li>
<li>Moving-average relationships.</li>
</ul>
<p><strong>Momentum panel</strong></p>
<ul>
<li>RSI.</li>
<li>MACD.</li>
<li>Momentum direction.</li>
<li>Divergence observations.</li>
</ul>
<p><strong>Volatility panel</strong></p>
<ul>
<li>ATR.</li>
<li>Historical volatility.</li>
<li>Volatility regime.</li>
</ul>
<p><strong>Price levels panel</strong></p>
<ul>
<li>Support zones.</li>
<li>Resistance zones.</li>
<li>Breakout and retest status.</li>
</ul>
<p><strong>Multi-timeframe panel</strong></p>
<ul>
<li>M15.</li>
<li>H1.</li>
<li>H4.</li>
<li>D1.</li>
<li>Agreement and disagreement.</li>
</ul>
<p><strong>Explanation panel</strong></p>
<ul>
<li>Strongest supporting evidence.</li>
<li>Contradicting evidence.</li>
<li>Uncertainties.</li>
<li>Scenario invalidation conditions.</li>
</ul>
<p>The interface should avoid displaying a large collection of indicators without explaining their meaning.</p>
<h2>20. Implementation Roadmap</h2>
<h3>Phase 1 — Foundational analysis</h3>
<ul>
<li>Implement reliable indicator calculations.</li>
<li>Establish swing-point detection.</li>
<li>Identify basic trend and range conditions.</li>
<li>Calculate ATR and RSI.</li>
<li>Validate timeframe data.</li>
</ul>
<h3>Phase 2 — Structural intelligence</h3>
<ul>
<li>Support and resistance zones.</li>
<li>Breakout detection.</li>
<li>False-breakout analysis.</li>
<li>Multi-timeframe interpretation.</li>
</ul>
<h3>Phase 3 — Advanced analysis</h3>
<ul>
<li>Momentum divergence.</li>
<li>Mean-reversion assessment.</li>
<li>Volatility regime classification.</li>
<li>Market-session context.</li>
</ul>
<h3>Phase 4 — Evidence independence</h3>
<ul>
<li>Indicator correlation analysis.</li>
<li>Feature redundancy testing.</li>
<li>Incremental predictive-value assessment.</li>
<li>Category-level evidence scoring.</li>
</ul>
<h3>Phase 5 — Forecast integration</h3>
<ul>
<li>Technical scenario generation.</li>
<li>Integration with macroeconomic intelligence.</li>
<li>Integration with probabilistic forecasting.</li>
<li>Explainable decision support.</li>
</ul>
<hr />
<h2>21. Definition of Done</h2>
<p>The Technical Analysis Engine should not be considered complete until:</p>
<ul>
<li>[ ] Market structure is identified without look-ahead bias.</li>
<li>[ ] Trend direction and strength are distinguished.</li>
<li>[ ] Momentum is measured and contextualized.</li>
<li>[ ] Volatility is measured across relevant horizons.</li>
<li>[ ] Support and resistance are represented transparently.</li>
<li>[ ] Breakouts and false breakouts are distinguished.</li>
<li>[ ] Mean-reversion evidence is contextualized.</li>
<li>[ ] Multi-timeframe disagreement is explained.</li>
<li>[ ] Market-session timestamps are handled correctly.</li>
<li>[ ] Indicator dependencies are investigated.</li>
<li>[ ] Technical scenarios have explicit invalidation conditions.</li>
<li>[ ] Outputs include explanations and warnings.</li>
<li>[ ] Features are evaluated out of sample.</li>
<li>[ ] Backtests include realistic trading costs.</li>
</ul>
<h2>22. Final Principle</h2>
<p>The purpose of technical analysis is not to find more indicators that agree with one another.</p>
<p>It is to understand what the market is doing, identify what evidence supports that interpretation, recognize what contradicts it, and determine what new information would change the conclusion.</p>
<p><strong>The system must reward useful independent evidence, not indicator quantity.</strong></p>
<p><strong>End of Technical Analysis &amp; Market Structure.</strong></p>
