<h1>Market Data Infrastructure</h1>
<p><strong>Project:</strong> EUR/USD Distribution Forecaster<br />
<strong>Architecture area:</strong> Market Data Infrastructure<br />
<strong>Document status:</strong> Living technical specification<br />
<strong>Priority:</strong> Critical</p>
<hr />
<h2>1. Purpose</h2>
<p>The Market Data Infrastructure is responsible for obtaining, validating, organizing, and delivering reliable financial market data to every analytical component of the application.</p>
<p>It is the foundation on which technical analysis, forecasting, market intelligence, scenario analysis, and decision support depend.</p>
<p>The system must not assume that data is reliable simply because an API returned a successful response.</p>
<p>A successful HTTP response does not guarantee:</p>
<ul>
<li>That the price is current.</li>
<li>That the candle is complete.</li>
<li>That the timestamp is correct.</li>
<li>That the observations are continuous.</li>
<li>That the provider has returned the requested instrument.</li>
<li>That the data agrees with other independent sources.</li>
<li>That the data represents an executable broker price.</li>
</ul>
<p>The infrastructure must evaluate these conditions before market data is accepted for analytical use.</p>
<h2>2. Core Design Principles</h2>
<p>The infrastructure must follow these principles:</p>
<ol>
<li><strong>Source transparency:</strong> Every observation should have identifiable provenance.</li>
<li><strong>Data integrity:</strong> Invalid observations must not silently enter the forecasting engine.</li>
<li><strong>Freshness awareness:</strong> The system must know how old its data is.</li>
<li><strong>Provider independence:</strong> The architecture should support multiple providers.</li>
<li><strong>Graceful degradation:</strong> Provider failure should not result in fabricated or misleading prices.</li>
<li><strong>Reproducibility:</strong> Historical inputs should be recoverable for later analysis.</li>
<li><strong>Broker distinction:</strong> Reference-market data and broker execution prices must remain distinguishable.</li>
<li><strong>Timeframe integrity:</strong> Candle construction must preserve correct market intervals.</li>
<li><strong>Auditability:</strong> Important data decisions must be recorded.</li>
<li><strong>Fail-safe behaviour:</strong> When data quality is inadequate, downstream analytical components must be warned or prevented from operating.</li>
</ol>
<h2>3. Data Provider Architecture</h2>
<h3>3.1 Existing documented provider arrangement</h3>
<p>The v6 development foundation documents:</p>
<ul>
<li>Twelve Data as the primary provider when configured.</li>
<li>Yahoo Finance as a fallback provider.</li>
</ul>
<p>This arrangement provides an initial mechanism for retrieving market data when the primary provider is unavailable.</p>
<p>However, it must be understood as a failover arrangement.</p>
<p>It does not establish that both providers are queried simultaneously or that their prices are independently compared on every request.</p>
<h3>3.2 Provider adapter architecture</h3>
<p>Each provider should have its own adapter.</p>
<p>An adapter is a component responsible for communicating with one external provider and converting its response into the application's standard internal format.</p>
<p>Proposed structure:</p>
<pre><code class="language-text">market_data/
│
├── providers/
│   ├── base_provider.py
│   ├── twelvedata_provider.py
│   ├── yahoo_provider.py
│   ├── provider_three.py
│   └── provider_four.py
│
├── normalization/
│   ├── candles.py
│   ├── timestamps.py
│   └── instruments.py
│
├── quality/
│   ├── freshness.py
│   ├── completeness.py
│   ├── validation.py
│   ├── outliers.py
│   └── source_comparison.py
│
├── routing/
│   ├── provider_selector.py
│   ├── fallback.py
│   └── consensus.py
│
└── storage/
    ├── historical_data.py
    └── cache.py
</code></pre>
<p>This is a proposed logical structure. It should not be interpreted as confirmation that all these files already exist in the repository.</p>
<h3>3.3 Why adapters matter</h3>
<p>Without adapters, each new provider may require changes throughout the application.</p>
<p>With adapters, the application communicates with a common internal interface.</p>
<p>For example:</p>
<pre><code class="language-python">class MarketDataProvider:

    def get_candles(
        self,
        symbol: str,
        timeframe: str,
        limit: int
    ):
        raise NotImplementedError
</code></pre>
<p>Each provider implements the interface according to its own API.</p>
<p>This makes it easier to replace providers, add new sources, and test individual integrations.</p>
<h2>4. Multi-Provider Intelligence</h2>
<p>The long-term objective is not merely to have several providers available.</p>
<p>The application should eventually understand how their observations compare.</p>
<h3>4.1 Three distinct provider strategies</h3>
<p><strong>Strategy A: Primary and fallback</strong></p>
<p>The application requests data from one provider. If that provider fails, it attempts another.</p>
<p>Advantages:</p>
<ul>
<li>Simpler implementation.</li>
<li>Reduced API consumption.</li>
<li>Better continuity during outages.</li>
</ul>
<p>Limitation:</p>
<ul>
<li>No independent comparison when only one provider supplies the result.</li>
</ul>
<p><strong>Strategy B: Simultaneous provider comparison</strong></p>
<p>The application requests observations from multiple providers for the same instrument and timeframe.</p>
<p>It compares:</p>
<ul>
<li>Latest prices.</li>
<li>Candle open and close.</li>
<li>High and low.</li>
<li>Timestamp alignment.</li>
<li>Missing observations.</li>
<li>Differences between providers.</li>
</ul>
<p>Advantages:</p>
<ul>
<li>Better visibility into source disagreement.</li>
<li>Easier identification of abnormal provider responses.</li>
<li>More informative data-quality assessment.</li>
</ul>
<p>Limitations:</p>
<ul>
<li>Higher API consumption.</li>
<li>Different provider timestamps and candle boundaries.</li>
<li>Different market feeds may legitimately report slightly different prices.</li>
</ul>
<p><strong>Strategy C: Quality-weighted source aggregation</strong></p>
<p>The application evaluates providers using measurable quality criteria and may combine eligible observations.</p>
<p>Potential inputs:</p>
<ul>
<li>Data freshness.</li>
<li>Historical availability.</li>
<li>Timestamp alignment.</li>
<li>Missing-data frequency.</li>
<li>Price disagreement.</li>
<li>Provider reliability.</li>
<li>Instrument coverage.</li>
</ul>
<p>This strategy requires careful validation. A provider must not receive a high score simply because its prices happen to agree with another provider.</p>
<h3>4.2 Provider consensus must not mean blind averaging</h3>
<p>Averaging different provider prices is not automatically a valid solution.</p>
<p>Differences may result from:</p>
<ul>
<li>Bid versus ask prices.</li>
<li>Different liquidity sources.</li>
<li>Different candle closing times.</li>
<li>Different spreads.</li>
<li>Different sampling methods.</li>
<li>Different market-session conventions.</li>
</ul>
<p>Before comparing two prices, the system should establish that they represent comparable observations.</p>
<p>If comparability cannot be established, the application should report the disagreement without forcing a consensus value.</p>
<h2>5. Standard Internal Market Data Format</h2>
<p>All providers should be normalized into a consistent internal structure.</p>
<p>Proposed candle representation:</p>
<pre><code class="language-json">{
  &quot;symbol&quot;: &quot;EUR/USD&quot;,
  &quot;timeframe&quot;: &quot;H1&quot;,
  &quot;timestamp&quot;: &quot;2026-11-27T08:00:00Z&quot;,
  &quot;retrieved_at&quot;: &quot;2026-11-27T08:02:15Z&quot;,
  &quot;open&quot;: 1.16000,
  &quot;high&quot;: 1.16120,
  &quot;low&quot;: 1.15940,
  &quot;close&quot;: 1.16080,
  &quot;volume&quot;: null,
  &quot;provider&quot;: &quot;Twelve Data&quot;,
  &quot;price_type&quot;: &quot;provider_reference&quot;,
  &quot;is_complete&quot;: true,
  &quot;quality_status&quot;: &quot;pending_validation&quot;
}
</code></pre>
<p>The numerical values above are illustrative and are not live market prices.</p>
<h3>Required fields</h3>

Field | Purpose
-- | --
symbol | Identifies the instrument
timeframe | Identifies the candle interval
timestamp | Identifies the candle's market time
retrieved_at | Records when the application obtained it
open | Opening price
high | Highest price
low | Lowest price
close | Closing or latest price
volume | Volume, if supplied and meaningful
provider | Origin of the observation
price_type | Identifies reference or broker-specific pricing
is_complete | Indicates whether the candle is complete
quality_status | Records validation outcome


<p>The application must never invent a price to fill a gap.</p>
<h2>17. Relationship With Forecasting</h2>
<p>The market-data infrastructure must supply quality metadata alongside numerical observations.</p>
<p>The forecasting engine should be able to determine:</p>
<ul>
<li>Whether sufficient historical data exists.</li>
<li>Whether the latest observation is fresh enough.</li>
<li>Whether the timeframe is correctly aligned.</li>
<li>Whether missing data affects feature calculations.</li>
<li>Whether the data source changed.</li>
<li>Whether provider disagreement is material.</li>
<li>Whether the model can safely produce a forecast.</li>
</ul>
<p>A model should not silently continue operating on unsuitable data.</p>
<p>The forecasting engine should return an unavailable or abstention state when essential input requirements are not met.</p>
<h2>18. Testing Requirements</h2>
<p>The infrastructure should eventually have automated tests covering:</p>
<p><strong>Provider tests</strong></p>
<ul>
<li>Successful API response.</li>
<li>Invalid API response.</li>
<li>Timeout.</li>
<li>Authentication failure.</li>
<li>Rate-limit response.</li>
<li>Provider outage.</li>
</ul>
<p><strong>Normalization tests</strong></p>
<ul>
<li>Timestamp conversion.</li>
<li>Symbol mapping.</li>
<li>OHLC mapping.</li>
<li>Duplicate records.</li>
<li>Incorrect candle ordering.</li>
</ul>
<p><strong>Quality tests</strong></p>
<ul>
<li>Stale data.</li>
<li>Missing observations.</li>
<li>Invalid candles.</li>
<li>Extreme outliers.</li>
<li>Provider disagreement.</li>
</ul>
<p><strong>Timeframe tests</strong></p>
<ul>
<li>M15 construction.</li>
<li>H1 ordering.</li>
<li>H4 aggregation.</li>
<li>D1 alignment.</li>
</ul>
<p><strong>Recovery tests</strong></p>
<ul>
<li>Primary-provider failure.</li>
<li>Fallback-provider success.</li>
<li>Both providers unavailable.</li>
<li>Cache recovery.</li>
<li>Retry cooldown.</li>
</ul>
<p>Tests must include realistic examples and edge cases rather than only ideal responses.</p>
<h2>19. Implementation Priorities</h2>
<p>Recommended sequence:</p>
<h3>Phase 1 — Stabilize the existing foundation</h3>
<ul>
<li>Verify Twelve Data integration.</li>
<li>Verify Yahoo fallback.</li>
<li>Test provider failures.</li>
<li>Confirm normalized response structures.</li>
<li>Verify actual endpoint behaviour.</li>
</ul>
<h3>Phase 2 — Strengthen data quality</h3>
<ul>
<li>Implement freshness checks.</li>
<li>Improve completeness checks.</li>
<li>Validate OHLC structure.</li>
<li>Improve timestamp handling.</li>
<li>Make quality metadata available to consumers.</li>
</ul>
<h3>Phase 3 — Establish historical reliability</h3>
<ul>
<li>Build reproducible historical datasets.</li>
<li>Record provider provenance.</li>
<li>Investigate broker alignment.</li>
<li>Test timeframe aggregation.</li>
</ul>
<h3>Phase 4 — Introduce independent source comparison</h3>
<ul>
<li>Add additional provider adapters.</li>
<li>Query multiple sources where appropriate.</li>
<li>Measure source disagreement.</li>
<li>Develop quality-weighted comparison.</li>
</ul>
<h3>Phase 5 — Build advanced data intelligence</h3>
<ul>
<li>Historical provider reliability analysis.</li>
<li>Data anomaly monitoring.</li>
<li>Provider performance scoring.</li>
<li>Intelligent provider selection.</li>
<li>More sophisticated consensus mechanisms.</li>
</ul>
<hr />
<h2>20. Definition of Done</h2>
<p>The Market Data Infrastructure should not be considered mature until the following can be demonstrated:</p>
<ul>
<li>[ ] Providers can be independently tested.</li>
<li>[ ] Primary and fallback behaviour is verified.</li>
<li>[ ] Provider identity is recorded for every response.</li>
<li>[ ] Timestamps are normalized and auditable.</li>
<li>[ ] Freshness is calculated correctly.</li>
<li>[ ] OHLC validation is operational.</li>
<li>[ ] Missing observations are assessed appropriately.</li>
<li>[ ] Market closures are distinguished from data outages.</li>
<li>[ ] H4 aggregation is tested.</li>
<li>[ ] D1 session alignment is documented.</li>
<li>[ ] Source disagreement can be measured.</li>
<li>[ ] Reference prices are distinguished from broker prices.</li>
<li>[ ] Cache behaviour is tested.</li>
<li>[ ] Rate-limit recovery is tested.</li>
<li>[ ] Downstream models receive quality metadata.</li>
<li>[ ] Historical inputs are sufficiently reproducible.</li>
</ul>
<p><strong>Final principle:</strong> The forecasting system must never be more confident in its conclusions than the quality of the data supporting them.</p>
<p><strong>End of Market Data Infrastructure.</strong></p>
