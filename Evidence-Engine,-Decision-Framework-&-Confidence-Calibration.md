<h1>Evidence Engine, Decision Framework &amp; Confidence Calibration</h1>
<h2>1. Purpose</h2>
<p>The Evidence Engine is the central reasoning layer of the EUR/USD Distribution Forecaster.</p>
<p>Its responsibility is to evaluate information from different analytical components and determine how much confidence the system should place in a particular market assessment.</p>
<p>It must answer five questions:</p>
<ol>
<li>What does the available evidence suggest?</li>
<li>How reliable is that evidence?</li>
<li>Which evidence sources independently support the conclusion?</li>
<li>What evidence contradicts the conclusion?</li>
<li>Is the evidence sufficient to justify a decision, or should the system abstain?</li>
</ol>
<p>The engine must not simply count bullish and bearish indicators.</p>
<p>Its purpose is to assess the quality, relevance, independence, consistency and predictive value of the available evidence.</p>
<p><strong>The central principle is that agreement is not the same as confirmation, and confidence is not the same as certainty.</strong></p>
<h2>2. Position in the architecture</h2>
<p>The Evidence Engine receives outputs from several upstream components.</p>
<p>These include:</p>
<ul>
<li>Market-data infrastructure.</li>
<li>Data-quality and integrity checks.</li>
<li>Technical analysis and market structure.</li>
<li>Fundamental and macroeconomic analysis.</li>
<li>News and event intelligence.</li>
<li>Quantitative forecasting.</li>
<li>Volatility and market-regime analysis.</li>
</ul>
<p>It evaluates these outputs and produces a structured assessment for the Decision Framework.</p>
<p>The intended flow is:</p>
<pre><code class="language-text">Market Data
    |
    v
Data Quality and Integrity
    |
    v
+-----------------------------+
| Analytical Components      |
|                             |
| Technical Analysis          |
| Fundamental Analysis        |
| News Intelligence           |
| Quantitative Forecasting    |
| Volatility and Regime       |
+-----------------------------+
    |
    v
Evidence Engine
    |
    v
Decision Framework
    |
    v
Risk and Trade Eligibility
    |
    v
Final Assessment
</code></pre>
<p>The Evidence Engine should not bypass upstream validation.</p>
<p>If critical market data is invalid, downstream evidence must not be treated as dependable merely because an analytical component produced an output.</p>
<h2>3. Evidence categories</h2>
<p>Evidence should be classified according to its source and what it contributes.</p>
<h3>3.1 Data integrity evidence</h3>
<p>This establishes whether the underlying information is usable.</p>
<p>Examples:</p>
<ul>
<li>Data freshness.</li>
<li>Missing observations.</li>
<li>Abnormal prices.</li>
<li>Provider disagreement.</li>
<li>Timeframe completeness.</li>
<li>Source reliability.</li>
</ul>
<p>Data integrity is a prerequisite for dependable analysis.</p>
<p>It is not bullish or bearish evidence.</p>
<h3>3.2 Technical evidence</h3>
<p>Technical evidence describes observable market behaviour.</p>
<p>Examples:</p>
<ul>
<li>Higher highs and higher lows.</li>
<li>Lower highs and lower lows.</li>
<li>Breakouts and failed breakouts.</li>
<li>Support and resistance reactions.</li>
<li>Momentum.</li>
<li>Volatility.</li>
<li>Price rejection.</li>
<li>Multi-timeframe structure.</li>
</ul>
<p>Technical evidence should be linked to a specific timeframe and observation timestamp.</p>
<h3>3.3 Fundamental evidence</h3>
<p>Fundamental evidence describes the relative economic and monetary conditions affecting the euro and US dollar.</p>
<p>Examples:</p>
<ul>
<li>ECB policy expectations.</li>
<li>Federal Reserve policy expectations.</li>
<li>Inflation differences.</li>
<li>Employment conditions.</li>
<li>Economic growth.</li>
<li>Interest-rate expectations.</li>
<li>Bond-yield differences.</li>
</ul>
<p>The system should assess the relative effect on EUR/USD rather than interpreting an economic release in isolation.</p>
<h3>3.4 News and event evidence</h3>
<p>This includes:</p>
<ul>
<li>Scheduled economic releases.</li>
<li>Central-bank communications.</li>
<li>Unexpected political developments.</li>
<li>Geopolitical events.</li>
<li>Financial instability.</li>
<li>Major changes in risk sentiment.</li>
</ul>
<p>The system must distinguish between confirmed information, reported information and unverified claims.</p>
<h3>3.5 Quantitative evidence</h3>
<p>This includes:</p>
<ul>
<li>Forecast distributions.</li>
<li>Predicted probabilities.</li>
<li>Model calibration.</li>
<li>Predictive intervals.</li>
<li>Volatility estimates.</li>
<li>Regime probabilities.</li>
<li>Out-of-sample validation results.</li>
</ul>
<p>A quantitative model's output should be discounted or rejected when its validation is inadequate.</p>
<h2>4. Evidence quality versus evidence direction</h2>
<p>These concepts must remain separate.</p>
<p><strong>Direction</strong> describes what the evidence suggests.</p>
<p>Possible directional classifications:</p>
<ul>
<li>Bullish EUR/USD.</li>
<li>Bearish EUR/USD.</li>
<li>Neutral.</li>
<li>Mixed.</li>
</ul>
<p><strong>Quality</strong> describes how much trust can reasonably be placed in that evidence.</p>
<p>Possible quality classifications:</p>
<ul>
<li>High.</li>
<li>Moderate.</li>
<li>Low.</li>
<li>Invalid.</li>
<li>Insufficient evidence.</li>
</ul>
<p>For example:</p>
<p>A technical model may identify a bullish breakout. However, if the underlying price data is stale or incomplete, the bullish observation may be invalid.</p>
<p>Similarly, a reliable economic release may be correctly reported but have an uncertain effect on the exchange rate.</p>
<p>The system must never allow directional strength to conceal poor evidence quality.</p>
<h2>5. Independence and correlation of evidence</h2>
<p>One of the most important requirements is to avoid double-counting related evidence.</p>
<p>Different indicators may represent the same underlying market information.</p>
<p>For example:</p>
<ul>
<li>RSI measures price momentum.</li>
<li>MACD also reflects price momentum.</li>
<li>Rate of change measures price movement over a period.</li>
<li>Moving-average relationships can reflect the same directional movement.</li>
</ul>
<p>If all four indicate bullish conditions, that does not necessarily represent four independent confirmations.</p>
<p>They may be four measurements of one underlying phenomenon.</p>
<p>The Evidence Engine should group related evidence into broader families and identify dependencies.</p>
<h3>5.1 Evidence families</h3>
<p>A proposed classification:</p>

Evidence family | Examples
-- | --
Price structure | Trend, swing highs and lows, breakouts
Momentum | RSI, MACD, ROC
Volatility | ATR, realised volatility, volatility regime
Macro policy | ECB, Federal Reserve, interest-rate expectations
Economic activity | Inflation, employment, GDP
News and events | Announcements, geopolitical developments
Quantitative models | OU, GARCH, ARIMA, predictive distributions
Data integrity | Freshness, completeness, source consistency


<p>The exact thresholds must be established through validation.</p>
<p>Until then, these labels are descriptive categories, not validated statistical guarantees.</p>
<h3>10.2 Confidence must be horizon-specific</h3>
<p>A system may have:</p>
<ul>
<li>Moderate confidence in the H1 outlook.</li>
<li>Low confidence in the M15 outlook.</li>
<li>High confidence in the quality of a macroeconomic observation.</li>
<li>Insufficient evidence for a multi-day forecast.</li>
</ul>
<p>These statements are not contradictory because they refer to different questions and time horizons.</p>
<h2>11. Decision framework</h2>
<p>The Decision Framework receives the Evidence Engine's assessment and determines the appropriate system response.</p>
<p>The possible outputs should include:</p>
<h3>BUY</h3>
<p>A bullish assessment meets the defined evidence, data-quality and risk requirements.</p>
<h3>SELL</h3>
<p>A bearish assessment meets the defined evidence, data-quality and risk requirements.</p>
<h3>HOLD</h3>
<p>The available evidence does not justify opening a new position, or the conditions for a trade are not currently satisfied.</p>
<h3>ABSTAIN</h3>
<p>The system cannot responsibly produce a dependable directional assessment because critical information is unavailable, invalid or insufficient.</p>
<h3>WAIT FOR CONFIRMATION</h3>
<p>A potential market setup exists, but a defined condition has not yet occurred.</p>
<p>These outputs are analytical states. They do not authorize automatic execution.</p>
<h2>12. Conditions that should prevent a trade recommendation</h2>
<p>A bullish or bearish assessment must not automatically become a trade recommendation.</p>
<p>Potential blocking conditions include:</p>
<ul>
<li>Critical data-quality failure.</li>
<li>Stale market observations.</li>
<li>Missing essential inputs.</li>
<li>Invalid quantitative forecast.</li>
<li>Unresolved major evidence contradictions.</li>
<li>Uncalibrated probability estimates.</li>
<li>Excessive spread or trading costs.</li>
<li>Inadequate stop-loss distance.</li>
<li>Unacceptable potential loss.</li>
<li>Imminent high-impact event where the strategy is not designed for that event.</li>
<li>Insufficient evidence for the intended timeframe.</li>
</ul>
<p>The system should identify the specific blocking reason.</p>
<p>For example:</p>
<p><code>HOLD — bullish structure detected, but the quantitative model failed validation.</code></p>
<p>Or:</p>
<p><code>ABSTAIN — critical market data is stale and the current price assessment is unreliable.</code></p>
<p>These explanations are more useful than displaying a generic low-confidence percentage.</p>
<h2>13. Separating market direction from trade quality</h2>
<p>A correct market direction does not necessarily create a good trade.</p>
<p>For example, EUR/USD may be expected to rise, but:</p>
<ul>
<li>The entry may be too late.</li>
<li>The stop-loss distance may be excessive.</li>
<li>The potential reward may be too small.</li>
<li>The spread may consume the expected gain.</li>
<li>The market may be approaching a major resistance area.</li>
</ul>
<p>The system should distinguish:</p>
<p><strong>Market assessment:</strong> What direction does the available evidence favour?</p>
<p><strong>Trade setup:</strong> Is there a defined entry condition?</p>
<p><strong>Risk assessment:</strong> Is the potential loss acceptable?</p>
<p><strong>Execution assessment:</strong> Can the position be entered and managed under the user's constraints?</p>
<p>A bullish market assessment can coexist with a decision not to buy.</p>
<h2>14. Risk independence</h2>
<p>Risk management must operate as an independent control layer.</p>
<p>A strong evidence assessment must never override:</p>
<ul>
<li>Maximum risk per trade.</li>
<li>Maximum daily loss.</li>
<li>Position-size limits.</li>
<li>Stop-loss requirements.</li>
<li>Account-equity constraints.</li>
<li>Maximum simultaneous exposure.</li>
<li>Restrictions following a drawdown.</li>
</ul>
<p>The Evidence Engine must not increase position size merely because confidence is high.</p>
<p>Risk limits should be defined before trade execution.</p>
<p>For a beginner or a user practising on a demo account, the system should prioritize process discipline and learning rather than maximizing trade frequency.</p>
<h2>15. Explainability and audit trail</h2>
<p>Every final assessment should have an explanation.</p>
<p>The system should record:</p>
<ul>
<li>Assessment timestamp.</li>
<li>Instrument.</li>
<li>Forecast horizon.</li>
<li>Directional assessment.</li>
<li>Evidence quality.</li>
<li>Supporting evidence.</li>
<li>Contradictory evidence.</li>
<li>Source timestamps.</li>
<li>Data-quality state.</li>
<li>Quantitative model validity.</li>
<li>Confidence classification.</li>
<li>Decision output.</li>
<li>Blocking conditions.</li>
<li>Reasons for HOLD or ABSTAIN.</li>
<li>Model and rule versions.</li>
</ul>
<p>The explanation should be understandable without requiring the user to interpret internal model scores.</p>
<p>The system should be able to answer:</p>
<ul>
<li>Why is the outlook bullish?</li>
<li>Which evidence supports it?</li>
<li>Which evidence contradicts it?</li>
<li>Are the supporting indicators independent?</li>
<li>Is the quantitative model validated?</li>
<li>What would invalidate the current assessment?</li>
<li>Why is the system recommending HOLD?</li>
<li>What condition would justify reassessment?</li>
</ul>
<h2>16. Example assessment</h2>
<p>The following is a hypothetical illustration, not a live EUR/USD forecast.</p>
<p><strong>Situation</strong></p>
<ul>
<li>H1 market structure is bullish.</li>
<li>RSI and MACD are bullish.</li>
<li>A macroeconomic development favours the euro.</li>
<li>The quantitative model estimates a positive expected return.</li>
<li>A high-impact US economic release is approaching.</li>
<li>The quantitative model has not demonstrated reliable calibration.</li>
</ul>
<p><strong>Naive system response</strong></p>
<p><code>BUY — 4 bullish signals.</code></p>
<p>This is inadequate because it ignores evidence dependence, model validation and event risk.</p>
<p><strong>Evidence-aware system response</strong></p>
<p><code>BULLISH BIAS — MODERATE EVIDENCE</code></p>
<p>Supporting evidence:</p>
<ul>
<li>Bullish H1 market structure.</li>
<li>Positive euro-related macroeconomic development.</li>
</ul>
<p>Limitations:</p>
<ul>
<li>RSI and MACD may provide overlapping momentum evidence.</li>
<li>Quantitative model calibration is unverified.</li>
<li>High-impact US economic release is approaching.</li>
</ul>
<p>Decision:</p>
<p><code>HOLD — wait for the event and reassess after new information becomes available.</code></p>
<p>The system has identified a directional bias without pretending that a trade is justified.</p>
<h2>17. Proposed API output</h2>
<p>The Evidence Engine should eventually expose a structured assessment.</p>
<p>Illustrative schema:</p>
<pre><code class="language-json">{
  &quot;instrument&quot;: &quot;EUR/USD&quot;,
  &quot;assessment_timestamp&quot;: &quot;2026-11-27T10:00:00+03:00&quot;,
  &quot;horizon&quot;: &quot;H1&quot;,
  &quot;directional_bias&quot;: &quot;BULLISH&quot;,
  &quot;evidence_quality&quot;: &quot;MODERATE&quot;,
  &quot;confidence_label&quot;: &quot;MODERATE&quot;,
  &quot;supporting_evidence&quot;: [],
  &quot;contradictory_evidence&quot;: [],
  &quot;evidence_dependencies&quot;: [],
  &quot;data_quality&quot;: &quot;UNKNOWN&quot;,
  &quot;quantitative_model_validity&quot;: &quot;UNVERIFIED&quot;,
  &quot;decision&quot;: &quot;HOLD&quot;,
  &quot;blocking_conditions&quot;: [
    &quot;HIGH_IMPACT_EVENT_APPROACHING&quot;,
    &quot;MODEL_CALIBRATION_UNVERIFIED&quot;
  ],
  &quot;invalidation_conditions&quot;: [],
  &quot;explanation&quot;: &quot;Illustrative assessment only.&quot;
}
</code></pre>
<p>This is a proposed structure. It must not be described as an existing API response until implementation is verified.</p>
<h2>18. Testing requirements</h2>
<p>The Evidence Engine must be tested for:</p>
<h3>Evidence dependence</h3>
<ul>
<li>Multiple indicators derived from the same price series should not be treated as fully independent confirmations.</li>
<li>Correlated inputs should be identified where possible.</li>
</ul>
<h3>Contradictory evidence</h3>
<ul>
<li>Bullish and bearish evidence should both appear in the assessment.</li>
<li>The engine should not silently discard contradictory information.</li>
</ul>
<h3>Data-quality failures</h3>
<ul>
<li>Invalid critical data should block dependent assessments.</li>
<li>Stale observations should be identified.</li>
</ul>
<h3>Model validity</h3>
<ul>
<li>Invalid or unvalidated models should not receive the same influence as validated models.</li>
<li>Failed validation should be visible in the final explanation.</li>
</ul>
<h3>Confidence calibration</h3>
<ul>
<li>Confidence labels should be checked against actual historical outcomes.</li>
<li>Probability estimates should be evaluated over appropriate samples.</li>
</ul>
<h3>Decision consistency</h3>
<ul>
<li>The same input evidence and rule version should produce reproducible assessments.</li>
<li>HOLD and ABSTAIN should remain valid outcomes.</li>
</ul>
<h3>Risk independence</h3>
<ul>
<li>High confidence must never override risk constraints.</li>
</ul>
<h2>19. Implementation status and roadmap</h2>
<p>Every feature must be classified accurately.</p>
<p><strong>Proposed capabilities</strong></p>
<ul>
<li>Evidence-family classification.</li>
<li>Correlation and dependence analysis.</li>
<li>Contradiction detection.</li>
<li>Evidence-quality scoring.</li>
<li>Confidence calibration.</li>
<li>Explainable decision outputs.</li>
<li>Horizon-specific evidence evaluation.</li>
<li>Automated HOLD and ABSTAIN rules.</li>
</ul>
<p><strong>Implementation status</strong></p>
<p>Use the following labels:</p>
<ul>
<li>IMPLEMENTED AND VERIFIED.</li>
<li>IMPLEMENTED BUT NOT FULLY VALIDATED.</li>
<li>PROPOSED.</li>
<li>NOT IMPLEMENTED.</li>
<li>UNVERIFIED.</li>
</ul>
<p>Do not claim that a capability exists merely because it appears in this documentation.</p>
<h3>Recommended implementation sequence</h3>
<ol>
<li>Define a common evidence-object schema.</li>
<li>Connect validated outputs from upstream components.</li>
<li>Classify evidence by source and analytical family.</li>
<li>Record supporting and contradictory evidence.</li>
<li>Identify correlated and dependent evidence.</li>
<li>Implement data-quality and model-validity gates.</li>
<li>Define explainable decision rules.</li>
<li>Implement HOLD and ABSTAIN conditions.</li>
<li>Develop confidence calibration using chronological historical testing.</li>
<li>Add audit logs and reproducibility controls.</li>
<li>Test the system under conflicting and incomplete evidence.</li>
<li>Integrate the decision output with the independent risk layer.</li>
</ol>
<h2>20. Final design principle</h2>
<p>The Evidence Engine should not try to make the system sound confident.</p>
<p>It should make the system more honest, more transparent and more difficult to mislead.</p>
<p>A reliable analytical system must recognize the difference between:</p>
<ul>
<li>Several indicators agreeing.</li>
<li>Several independent evidence sources agreeing.</li>
<li>A validated model supporting a conclusion.</li>
<li>A conclusion that remains uncertain despite supporting evidence.</li>
<li>A situation where the available information is insufficient.</li>
</ul>
<p><strong>The objective is not to eliminate uncertainty. It is to measure it, explain it and prevent it from being disguised as confidence.</strong></p>
