<h1>Quantitative Forecasting &amp; Mathematical Models</h1>
<h2>1. Purpose</h2>
<p>The quantitative forecasting engine estimates possible future EUR/USD behaviour using mathematical and statistical models.</p>
<p>Its purpose is not to announce an exact future exchange rate. It is to estimate a range of plausible outcomes, quantify uncertainty, identify the assumptions behind a forecast, and measure how well the model performs against simple benchmarks.</p>
<p>A forecast is not a trading instruction.</p>
<p>The quantitative engine must remain separate from:</p>
<ul>
<li>Market-data collection.</li>
<li>Data-quality assessment.</li>
<li>Technical analysis.</li>
<li>Fundamental and news analysis.</li>
<li>The evidence and decision engine.</li>
<li>Trade execution and risk management.</li>
</ul>
<p>The output of a quantitative model is one source of evidence. It must not automatically determine whether a trade is taken.</p>
<h2>2. Core design principles</h2>
<p>The forecasting system must follow these principles:</p>
<ol>
<li><strong>Probability over certainty:</strong> Forecast distributions and probabilities rather than unsupported claims about exact future prices.</li>
<li><strong>Uncertainty is explicit:</strong> Every forecast must communicate uncertainty and limitations.</li>
<li><strong>Baselines matter:</strong> A complex model must demonstrate that it performs better than simpler alternatives.</li>
<li><strong>No data leakage:</strong> A model must never use information that would not have been available at the time of the forecast.</li>
<li><strong>Out-of-sample validation:</strong> Historical fit alone is insufficient evidence of forecasting ability.</li>
<li><strong>Horizon separation:</strong> A model designed for multi-year equilibrium analysis must not automatically be used for intraday trading decisions.</li>
<li><strong>Reproducibility:</strong> Model versions, parameters, input data, and forecast timestamps must be recorded.</li>
<li><strong>Abstention is permitted:</strong> The system must be able to report that a forecast is unreliable or unavailable.</li>
<li><strong>No indicator-count confidence:</strong> The number of indicators agreeing with a forecast does not establish that the forecast is correct.</li>
<li><strong>Risk remains independent:</strong> Even a statistically favourable forecast does not justify excessive exposure.</li>
</ol>
<h2>3. Forecasting horizons</h2>
<p>Different forecasting horizons represent different market processes.</p>

Horizon | Main purpose | Potential inputs
-- | -- | --
M15 | Short-term price behaviour | Price structure, momentum, volatility, spread
H1 | Intraday market behaviour | Trend, volatility, momentum, session context
H4 | Broader short-term structure | H1-derived candles, trend, volatility and macro context
D1 | Daily market behaviour | Daily price structure, macroeconomic conditions and volatility
Multi-year | Long-run equilibrium and distribution analysis | Inflation differentials, purchasing power, macroeconomic variables and long-term exchange-rate history


<p>These states must not be confused with bullish or bearish direction.</p>
<p>A model can be bullish but invalid. It can also be bearish but insufficiently supported.</p>
<h2>18. Proposed forecast output structure</h2>
<p>The API should eventually expose a structured forecast object.</p>
<p>Illustrative schema:</p>
<pre><code class="language-json">{
  &quot;model_name&quot;: &quot;example_model&quot;,
  &quot;model_version&quot;: &quot;0.1.0&quot;,
  &quot;forecast_origin&quot;: &quot;2026-11-27T10:00:00+03:00&quot;,
  &quot;instrument&quot;: &quot;EUR/USD&quot;,
  &quot;horizon&quot;: &quot;H1&quot;,
  &quot;target_definition&quot;: &quot;future_log_return&quot;,
  &quot;central_estimate&quot;: null,
  &quot;probability_up&quot;: null,
  &quot;probability_down&quot;: null,
  &quot;probability_range&quot;: null,
  &quot;predictive_interval&quot;: {
    &quot;level&quot;: 0.90,
    &quot;lower&quot;: null,
    &quot;upper&quot;: null
  },
  &quot;volatility_regime&quot;: null,
  &quot;model_validity&quot;: &quot;INSUFFICIENT_EVIDENCE&quot;,
  &quot;data_quality&quot;: null,
  &quot;assumptions&quot;: [],
  &quot;limitations&quot;: [],
  &quot;validation_summary&quot;: null,
  &quot;input_data_version&quot;: null
}
</code></pre>
<p>This is an illustrative proposed schema, not a claim that the current API already returns these fields.</p>
<p>All timestamps should be timezone-aware. User-facing economic events and checkpoints should use Kampala time, Africa/Kampala (UTC+3).</p>
<h2>19. Relationship with the evidence and decision engine</h2>
<p>The quantitative forecast is one evidence source among several.</p>
<p>The decision engine should evaluate it alongside:</p>
<ul>
<li>Data quality.</li>
<li>Technical market structure.</li>
<li>Fundamental and macroeconomic conditions.</li>
<li>News and event risk.</li>
<li>Volatility.</li>
<li>Model validation.</li>
<li>Risk constraints.</li>
</ul>
<p>A model forecast must not automatically become a BUY or SELL instruction.</p>
<p>For example:</p>
<p>A quantitative model may estimate an upward probability of 65%. However:</p>
<ul>
<li>The model may be poorly calibrated.</li>
<li>The input data may be stale.</li>
<li>A major ECB announcement may be imminent.</li>
<li>Technical structure may be bearish.</li>
<li>The expected movement may be too small to cover trading costs.</li>
</ul>
<p>In such a situation, the system should not treat the 65% estimate as sufficient evidence for a trade.</p>
<p>A HOLD or ABSTAIN decision may be more appropriate.</p>
<h2>20. Evidence strength is not indicator count</h2>
<p>A major design requirement is to avoid treating the number of agreeing indicators as a measure of truth.</p>
<p>Five indicators can agree because they are all transformations of the same price history.</p>
<p>For example, RSI, MACD, moving averages and momentum measurements may all respond to the same underlying price movement.</p>
<p>Their agreement does not necessarily represent four independent confirmations.</p>
<p>Evidence strength should instead consider:</p>
<ul>
<li>Whether the underlying information is reliable.</li>
<li>Whether evidence sources are genuinely independent.</li>
<li>Whether the model has demonstrated out-of-sample predictive value.</li>
<li>Whether probabilities are calibrated.</li>
<li>Whether the forecast remains stable under reasonable assumptions.</li>
<li>Whether the market regime resembles the model's validation conditions.</li>
<li>Whether contradictory evidence has been considered.</li>
<li>Whether the forecast adds value beyond a baseline.</li>
</ul>
<p>The system must be able to explain why evidence is strong or weak.</p>
<p>A high numerical score without an auditable explanation is not sufficient.</p>
<h2>21. Monitoring and auditability</h2>
<p>Every generated forecast should be traceable.</p>
<p>The system should retain:</p>
<ul>
<li>Forecast timestamp.</li>
<li>Instrument and horizon.</li>
<li>Model name and version.</li>
<li>Model parameters.</li>
<li>Input-data identifiers or version.</li>
<li>Data-quality status.</li>
<li>Forecast distribution.</li>
<li>Predicted probabilities.</li>
<li>Actual outcome once available.</li>
<li>Validation metrics.</li>
<li>Model state.</li>
<li>Any abstention reason.</li>
</ul>
<p>Monitoring should identify:</p>
<ul>
<li>Deteriorating performance.</li>
<li>Probability miscalibration.</li>
<li>Parameter instability.</li>
<li>Increasing model error.</li>
<li>Regime changes.</li>
<li>Repeated invalid forecasts.</li>
<li>Unexpected differences between model versions.</li>
</ul>
<p>Historical forecasts should not be silently overwritten when a model is recalibrated.</p>
<h2>22. Implementation status and roadmap</h2>
<p>The following distinctions must be maintained throughout development.</p>
<p><strong>Original project concept</strong></p>
<ul>
<li>OU mean reversion applied to log EUR/USD.</li>
<li>PPP-related long-run equilibrium anchor.</li>
<li>Two-regime Gaussian mixture volatility.</li>
<li>Long-horizon fan chart, originally envisioned for up to ten years.</li>
</ul>
<p><strong>Candidate improvements</strong></p>
<ul>
<li>Random-walk and no-change baselines.</li>
<li>AR/ARIMA and GARCH comparisons.</li>
<li>Regime-switching models.</li>
<li>Walk-forward validation.</li>
<li>Probability calibration.</li>
<li>Monte Carlo simulation.</li>
<li>Model ensembles.</li>
<li>Sensitivity and stress testing.</li>
<li>Automated model monitoring.</li>
</ul>
<p><strong>Implementation status</strong>
Each component must be marked as one of:</p>
<ul>
<li>IMPLEMENTED AND VERIFIED.</li>
<li>IMPLEMENTED BUT NOT FULLY VALIDATED.</li>
<li>PROPOSED.</li>
<li>NOT IMPLEMENTED.</li>
<li>UNVERIFIED.</li>
</ul>
<p>The presence of a mathematical equation, API field, or user-interface element does not prove that a model is operational or validated.</p>
<h3>Recommended implementation sequence</h3>
<ol>
<li>Establish a reproducible historical dataset.</li>
<li>Define forecast targets and horizons precisely.</li>
<li>Implement simple no-change and random-walk baselines.</li>
<li>Implement and test the OU model separately for its intended horizon.</li>
<li>Document the equilibrium estimation methodology.</li>
<li>Add volatility modelling.</li>
<li>Implement chronological walk-forward validation.</li>
<li>Measure calibration and predictive-interval coverage.</li>
<li>Compare candidate models against baselines.</li>
<li>Add model validity and abstention rules.</li>
<li>Expose structured forecasts through the API.</li>
<li>Integrate validated outputs with the evidence and decision engine.</li>
<li>Monitor performance after deployment.</li>
</ol>
<h2>23. Final design principle</h2>
<p>The objective is not to build a model that always produces a forecast.</p>
<p>The objective is to build a system that can distinguish between:</p>
<ul>
<li>A forecast supported by reliable evidence.</li>
<li>A forecast with meaningful uncertainty.</li>
<li>A forecast that is unstable.</li>
<li>A forecast that has not demonstrated predictive value.</li>
<li>A situation where no dependable forecast should be issued.</li>
</ul>
<p>The system must prefer an honest HOLD or ABSTAIN over a mathematically impressive but unreliable prediction.</p>
<p><strong>A forecast is a measured hypothesis about the future, not a promise about what the market will do.</strong></p>
