<h1>Data Quality, Integrity &amp; Reliability</h1>
<p><strong>Project:</strong> EUR/USD Distribution Forecaster<br />
<strong>Architecture area:</strong> Data Quality and Reliability<br />
<strong>Priority:</strong> Critical<br />
<strong>Document status:</strong> Living technical specification</p>
<hr />
<h2>1. Purpose</h2>
<p>The purpose of this component is to ensure that every analytical output is supported by data that is sufficiently accurate, complete, current, consistent, and traceable.</p>
<p>The application must not confuse the availability of data with the reliability of data.</p>
<p>A provider can return a successful response containing:</p>
<ul>
<li>Old prices.</li>
<li>Missing candles.</li>
<li>Incorrect timestamps.</li>
<li>Duplicated observations.</li>
<li>Invalid OHLC values.</li>
<li>Incomplete candles.</li>
<li>Abnormal price movements.</li>
<li>Data from an unexpected instrument.</li>
<li>Values that disagree significantly with other sources.</li>
</ul>
<p>Without proper quality controls, these problems can propagate into technical indicators, volatility estimates, statistical models, probability calculations, and trading decisions.</p>
<p>The data-quality engine therefore acts as a control layer between raw market data and downstream analytical systems.</p>
<p><strong>Fundamental rule: Unreliable data must never be silently treated as reliable data.</strong></p>
<h2>2. Quality-Control Architecture</h2>
<p>The quality-control process should follow a defined sequence.</p>
<pre><code class="language-text">RAW MARKET DATA
      |
      v
SOURCE IDENTIFICATION
      |
      v
STRUCTURAL VALIDATION
      |
      v
TIMESTAMP VALIDATION
      |
      v
FRESHNESS ASSESSMENT
      |
      v
COMPLETENESS ASSESSMENT
      |
      v
OUTLIER AND ANOMALY DETECTION
      |
      v
SOURCE CONSISTENCY CHECK
      |
      v
QUALITY CLASSIFICATION
      |
      v
DOWNSTREAM ELIGIBILITY
      |
      v
TECHNICAL ANALYSIS / FORECASTING
</code></pre>
<p>Each stage should produce an identifiable result.</p>
<p>The system should retain warnings and validation outcomes rather than reducing the entire process to a single unexplained score.</p>
<h2>3. Dimensions of Data Quality</h2>
<h3>3.1 Accuracy</h3>
<p>Accuracy concerns whether the observation plausibly represents the market value it claims to represent.</p>
<p>Checks should include:</p>
<ul>
<li>Price validity.</li>
<li>Correct instrument identification.</li>
<li>Correct decimal precision.</li>
<li>Comparison against eligible independent sources.</li>
<li>Detection of abnormal price deviations.</li>
</ul>
<p>The application should not assume that two providers must report identical prices. Differences must be interpreted in the context of their feeds, timestamps, spreads, and candle conventions.</p>
<h3>3.2 Completeness</h3>
<p>Completeness concerns whether the expected observations are present.</p>
<p>The system should identify:</p>
<ul>
<li>Missing candles.</li>
<li>Missing fields.</li>
<li>Duplicate records.</li>
<li>Incomplete historical periods.</li>
<li>Missing timeframe constituents.</li>
<li>Unexpected interruptions.</li>
</ul>
<p>A completeness assessment must account for weekends, holidays, and legitimate market closures.</p>
<h3>3.3 Timeliness</h3>
<p>Timeliness concerns whether information is recent enough for the analytical task.</p>
<p>An observation may be structurally valid but too old for a short-term trading assessment.</p>
<p>The application must retain both:</p>
<ul>
<li>Observation timestamp.</li>
<li>Retrieval timestamp.</li>
</ul>
<p>These timestamps serve different purposes and must not be confused.</p>
<h3>3.4 Consistency</h3>
<p>Consistency concerns whether observations agree with their expected structure and with comparable sources.</p>
<p>Examples:</p>
<ul>
<li>OHLC relationships are valid.</li>
<li>Candle timestamps follow the correct interval.</li>
<li>Records are chronologically ordered.</li>
<li>Comparable providers do not exhibit unexplained material differences.</li>
<li>Derived candles agree with their underlying observations.</li>
</ul>
<h3>3.5 Validity</h3>
<p>Validity concerns whether data conforms to the application's technical and analytical requirements.</p>
<p>Examples:</p>
<ul>
<li>Positive EUR/USD prices.</li>
<li>Finite numerical values.</li>
<li>Supported timeframe identifiers.</li>
<li>Recognized instrument symbols.</li>
<li>Correct data types.</li>
<li>Valid timestamp formats.</li>
</ul>
<h3>3.6 Provenance</h3>
<p>Provenance concerns the origin and history of an observation.</p>
<p>The application should know:</p>
<ul>
<li>Which provider supplied it.</li>
<li>When it was retrieved.</li>
<li>Whether it was transformed.</li>
<li>Whether it was derived from other observations.</li>
<li>Which validation checks were performed.</li>
<li>Whether a later correction occurred.</li>
</ul>
<h2>4. Structural Integrity Rules</h2>
<p>Every candle must pass basic structural validation.</p>
<p>For an OHLC observation:</p>
<pre><code class="language-text">High &gt;= Open
High &gt;= Close
Low &lt;= Open
Low &lt;= Close
High &gt;= Low
</code></pre>
<p>Additional requirements:</p>
<ul>
<li>All required numerical values must be finite.</li>
<li>Prices must be positive.</li>
<li>The symbol must match the requested instrument.</li>
<li>The timeframe must be recognized.</li>
<li>Timestamps must be valid.</li>
<li>Duplicate records must be identified.</li>
<li>Candle ordering must be correct.</li>
</ul>
<p>A structurally invalid candle must not silently enter indicator calculations.</p>
<p>The system should preserve the rejected observation and the reason for rejection for audit purposes.</p>
<h2>5. Freshness and Stale-Data Detection</h2>
<p>Freshness is especially important for short-term forecasting.</p>
<p>A market observation that was acceptable several hours ago may be unsuitable for an M15 or H1 decision.</p>
<h3>Freshness calculation</h3>
<pre><code class="language-text">Data Age = Current Time - Observation Timestamp
</code></pre>
<p>The system should classify freshness according to timeframe-specific thresholds.</p>
<h3>Proposed freshness states</h3>

Status | Meaning | Analytical treatment
-- | -- | --
FRESH | Within permitted age | Eligible for further checks
AGING | Approaching age limit | Warning may be required
STALE | Exceeds permitted age | Restrict short-term use
UNKNOWN | Timestamp unreliable | Do not assume freshness
UNAVAILABLE | No usable observation | No market-dependent forecast


<p>The forecasting engine must not compensate for bad data by increasing its confidence.</p>
<h2>13. Quality-Aware Decision Engine</h2>
<p>The decision engine must treat data quality as an input to its final assessment.</p>
<p>For example:</p>
<ul>
<li>Strong bullish technical evidence with stale prices should not produce an ordinary BUY decision.</li>
<li>A bearish forecast based on structurally invalid candles should be rejected.</li>
<li>A strong model output with unresolved source disagreement may require HOLD or ABSTAIN.</li>
<li>Missing macro data should be disclosed if the decision claims to incorporate macroeconomic evidence.</li>
</ul>
<p>The system should be able to explain exactly which quality condition prevented a decision.</p>
<p>HOLD and ABSTAIN must remain valid outcomes.</p>
<h2>14. Data Quality Dashboard</h2>
<p>A dedicated data-quality dashboard should eventually display:</p>
<h3>Overall market-data status</h3>
<ul>
<li>Current availability.</li>
<li>Latest observation time.</li>
<li>Retrieval time.</li>
<li>Provider used.</li>
<li>Quality classification.</li>
</ul>
<h3>Timeframe status</h3>
<p>Separate indicators for:</p>
<ul>
<li>M15.</li>
<li>H1.</li>
<li>H4.</li>
<li>D1.</li>
</ul>
<h3>Provider status</h3>
<ul>
<li>Availability.</li>
<li>Response latency.</li>
<li>Recent failures.</li>
<li>Rate-limit status.</li>
<li>Last successful retrieval.</li>
</ul>
<h3>Integrity status</h3>
<ul>
<li>Missing observations.</li>
<li>Duplicate records.</li>
<li>Invalid candles.</li>
<li>Detected anomalies.</li>
<li>Timestamp problems.</li>
</ul>
<h3>Cross-provider status</h3>
<ul>
<li>Providers compared.</li>
<li>Price differences.</li>
<li>Timestamp differences.</li>
<li>Comparison eligibility.</li>
<li>Unresolved disagreements.</li>
</ul>
<h3>Model eligibility</h3>
<ul>
<li>Which models can operate.</li>
<li>Which models are restricted.</li>
<li>Which models are unavailable.</li>
<li>Reasons for restrictions.</li>
</ul>
<p>The dashboard should prioritize understandable explanations over decorative scores.</p>
<h2>15. Quality Event Logging and Audit Trail</h2>
<p>Every important quality event should be recorded.</p>
<p>Examples:</p>
<ul>
<li>Provider timeout.</li>
<li>Stale observation detected.</li>
<li>Invalid candle rejected.</li>
<li>Duplicate observation identified.</li>
<li>Source disagreement detected.</li>
<li>H4 construction failed.</li>
<li>Data-quality classification changed.</li>
<li>Forecast blocked because of insufficient data.</li>
</ul>
<p>A quality event should ideally contain:</p>
<pre><code class="language-json">{
  &quot;event_type&quot;: &quot;STALE_DATA_DETECTED&quot;,
  &quot;symbol&quot;: &quot;EUR/USD&quot;,
  &quot;timeframe&quot;: &quot;M15&quot;,
  &quot;provider&quot;: &quot;Example Provider&quot;,
  &quot;observation_timestamp&quot;: &quot;2026-11-27T08:00:00Z&quot;,
  &quot;detected_at&quot;: &quot;2026-11-27T08:20:00Z&quot;,
  &quot;severity&quot;: &quot;WARNING&quot;,
  &quot;reason&quot;: &quot;Observation exceeded the configured freshness threshold&quot;,
  &quot;action&quot;: &quot;RESTRICTED&quot;
}
</code></pre>
<p>This is an illustrative event structure, not a record of an actual incident.</p>
<p>Logs should be searchable and sufficiently detailed to reproduce important data-quality decisions.</p>
<h2>16. Monitoring and Reliability Metrics</h2>
<p>The system should eventually measure its own reliability.</p>
<p>Potential metrics include:</p>
<ul>
<li>Provider availability percentage.</li>
<li>Successful retrieval rate.</li>
<li>Average retrieval latency.</li>
<li>Median retrieval latency.</li>
<li>Stale-data frequency.</li>
<li>Missing-observation frequency.</li>
<li>Rejected-candle frequency.</li>
<li>Provider disagreement frequency.</li>
<li>Fallback activation frequency.</li>
<li>Forecasts blocked by data quality.</li>
<li>Data-quality classification distribution.</li>
</ul>
<p>Metrics should be measured over meaningful time periods and broken down by provider and timeframe.</p>
<h2>17. Testing Strategy</h2>
<p>Automated tests should cover normal conditions and failure conditions.</p>
<h3>Structural tests</h3>
<ul>
<li>Valid OHLC candles.</li>
<li>Invalid OHLC candles.</li>
<li>Non-finite values.</li>
<li>Negative or zero prices.</li>
<li>Incorrect symbols.</li>
<li>Invalid timestamps.</li>
</ul>
<h3>Freshness tests</h3>
<ul>
<li>Fresh data.</li>
<li>Aging data.</li>
<li>Stale data.</li>
<li>Unknown timestamps.</li>
<li>Legitimate market closures.</li>
</ul>
<h3>Completeness tests</h3>
<ul>
<li>Complete historical series.</li>
<li>Missing candles.</li>
<li>Duplicate timestamps.</li>
<li>Partial H4 candles.</li>
<li>Unexpected gaps.</li>
</ul>
<h3>Anomaly tests</h3>
<ul>
<li>Genuine large price movements.</li>
<li>Artificial price spikes.</li>
<li>Abnormal repeated prices.</li>
<li>Extreme candle ranges.</li>
<li>Provider disagreement.</li>
</ul>
<h3>Integration tests</h3>
<ul>
<li>Primary provider failure.</li>
<li>Fallback success.</li>
<li>Both providers unavailable.</li>
<li>Rate-limit cooldown.</li>
<li>Cache expiration.</li>
<li>Quality metadata returned through the API.</li>
</ul>
<h3>Forecast protection tests</h3>
<ul>
<li>Rejected data blocks forecasting.</li>
<li>Stale M15 data restricts short-term decisions.</li>
<li>Incomplete H4 data is not silently accepted.</li>
<li>Model outputs disclose data limitations.</li>
<li>HOLD or ABSTAIN is returned when requirements fail.</li>
</ul>
<h2>18. Implementation Roadmap</h2>
<h3>Phase 1 — Essential controls</h3>
<ul>
<li>Structural OHLC validation.</li>
<li>Timestamp validation.</li>
<li>Freshness assessment.</li>
<li>Missing-data detection.</li>
<li>Explicit quality states.</li>
</ul>
<h3>Phase 2 — Analytical protection</h3>
<ul>
<li>Timeframe-specific eligibility.</li>
<li>Quality metadata in API responses.</li>
<li>Forecast restrictions.</li>
<li>Decision-engine integration.</li>
</ul>
<h3>Phase 3 — Advanced integrity</h3>
<ul>
<li>Statistical anomaly detection.</li>
<li>Cross-provider disagreement measurement.</li>
<li>Better market-session awareness.</li>
<li>Historical correction tracking.</li>
</ul>
<h3>Phase 4 — Monitoring and auditability</h3>
<ul>
<li>Quality-event logging.</li>
<li>Provider reliability metrics.</li>
<li>Data-quality dashboard.</li>
<li>Automated quality regression tests.</li>
</ul>
<h3>Phase 5 — Continuous improvement</h3>
<ul>
<li>Provider reliability analysis.</li>
<li>Adaptive but controlled thresholds.</li>
<li>More sophisticated anomaly detection.</li>
<li>Historical quality research.</li>
</ul>
<hr />
<h2>19. Definition of Done</h2>
<p>The data-quality system should not be considered complete until:</p>
<ul>
<li>[ ] Every observation has identifiable provenance.</li>
<li>[ ] Structural OHLC validation is operational.</li>
<li>[ ] Timestamp validation is operational.</li>
<li>[ ] Freshness is measured correctly.</li>
<li>[ ] Missing observations are detected.</li>
<li>[ ] Market closures are distinguished from outages.</li>
<li>[ ] Duplicate records are detected.</li>
<li>[ ] Anomalies are flagged.</li>
<li>[ ] Cross-provider comparison is supported where applicable.</li>
<li>[ ] Quality states are explicit.</li>
<li>[ ] Critical failures block affected analytical operations.</li>
<li>[ ] Warnings reach the frontend.</li>
<li>[ ] Forecasts disclose relevant data limitations.</li>
<li>[ ] Quality events are logged.</li>
<li>[ ] Automated tests cover failure scenarios.</li>
<li>[ ] The system can explain why a dataset was accepted or rejected.</li>
</ul>
<h2>20. Final Design Principle</h2>
<p>The application must never treat data quality as a cosmetic dashboard feature.</p>
<p>Data quality is part of the forecasting process itself.</p>
<p>A sophisticated model operating on unreliable data can produce sophisticated-looking errors. The system must therefore be capable of refusing to calculate, refusing to issue a signal, and explaining why.</p>
<p><strong>Reliability is not demonstrated by always producing an answer. It is demonstrated by knowing when an answer cannot be trusted.</strong></p>
<p><strong>End of Data Quality, Integrity &amp; Reliability.</strong></p>
