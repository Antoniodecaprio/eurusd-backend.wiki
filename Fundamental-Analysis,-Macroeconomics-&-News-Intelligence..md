<h1>Fundamental Analysis, Macroeconomics &amp; News Intelligence</h1>
<p><strong>Project:</strong> EUR/USD Distribution Forecaster<br />
<strong>Architecture area:</strong> Fundamental and Macroeconomic Intelligence<br />
<strong>Priority:</strong> High<br />
<strong>Document status:</strong> Living technical specification</p>
<hr />
<h2>1. Purpose</h2>
<p>The Fundamental Analysis and News Intelligence Engine evaluates economic, monetary, financial, and geopolitical developments that may influence EUR/USD.</p>
<p>Its purpose is to provide context that technical analysis alone cannot fully explain.</p>
<p>EUR/USD represents the relative value of the euro against the US dollar. Its movement is influenced by changing expectations about the economic outlook, monetary policy, interest rates, inflation, growth, employment, financial conditions, and global risk.</p>
<p>The system must therefore examine both sides of the currency pair.</p>
<p>It must not assume that positive European economic news automatically makes EUR/USD bullish or that negative US economic news automatically makes it bearish.</p>
<p>The relevant question is:</p>
<p><strong>How does new information change the relative outlook for the euro compared with the US dollar, given what financial markets had already expected?</strong></p>
<h2>2. Core Analytical Principles</h2>
<p>The fundamental intelligence engine must follow these principles:</p>
<ol>
<li>Evaluate the euro and US dollar together.</li>
<li>Distinguish actual economic results from market expectations.</li>
<li>Track changes in central-bank policy expectations.</li>
<li>Consider interest-rate differentials.</li>
<li>Distinguish short-term news reactions from longer-term economic developments.</li>
<li>Preserve source attribution and publication timestamps.</li>
<li>Avoid treating headlines as complete evidence.</li>
<li>Identify uncertainty and conflicting information.</li>
<li>Account for whether an event was already anticipated.</li>
<li>Avoid claiming causation from simple temporal correlation.</li>
</ol>
<p>A news event may coincide with a price movement without being its actual cause.</p>
<h2>3. Fundamental Intelligence Architecture</h2>
<p>The proposed analytical pipeline is:</p>
<pre><code class="language-text">ECONOMIC DATA SOURCES
        |
        v
CENTRAL BANK COMMUNICATIONS
        |
        v
ECONOMIC CALENDAR
        |
        v
NEWS AND GEOPOLITICAL SOURCES
        |
        v
SOURCE VALIDATION
        |
        v
EVENT EXTRACTION AND CLASSIFICATION
        |
        v
EXPECTATION VS ACTUAL ANALYSIS
        |
        v
EUR VS USD RELATIVE ASSESSMENT
        |
        v
MACROECONOMIC SCENARIOS
        |
        v
FORECAST AND DECISION ENGINE
</code></pre>
<p>Each stage should retain its source information and analytical reasoning.</p>
<h2>4. European Central Bank Intelligence</h2>
<p>The system should monitor the European Central Bank (ECB) and its influence on euro-area monetary conditions.</p>
<h3>4.1 Monetary policy decisions</h3>
<p>Monitor:</p>
<ul>
<li>Main refinancing rate.</li>
<li>Deposit facility rate.</li>
<li>Marginal lending facility rate.</li>
<li>Policy-rate changes.</li>
<li>Forward guidance.</li>
<li>Balance-sheet policy.</li>
<li>Asset-purchase programmes.</li>
<li>Liquidity operations.</li>
</ul>
<p>The system should record both the announced decision and how it compares with market expectations.</p>
<h3>4.2 ECB communications</h3>
<p>Monitor:</p>
<ul>
<li>Monetary policy statements.</li>
<li>Press conferences.</li>
<li>Governing Council speeches.</li>
<li>Meeting accounts.</li>
<li>Monetary policy reports.</li>
<li>Official economic projections.</li>
</ul>
<p>The language of central-bank communication can change expectations even when the policy rate remains unchanged.</p>
<h3>4.3 Hawkish and dovish interpretation</h3>
<p><strong>Hawkish communication</strong> generally indicates greater concern about inflation or a willingness to maintain tighter monetary conditions.</p>
<p><strong>Dovish communication</strong> generally indicates greater concern about economic weakness or a willingness to ease monetary conditions.</p>
<p>These labels must be interpreted relative to previous communication and market expectations.</p>
<p>A central bank can sound hawkish while still cutting rates if markets expected an even larger reduction.</p>
<p>The system should avoid simplistic keyword-based classification.</p>
<h2>5. Federal Reserve Intelligence</h2>
<p>The Federal Reserve is a major influence on the US dollar.</p>
<p>The application should monitor:</p>
<ul>
<li>Federal Open Market Committee decisions.</li>
<li>Federal funds target range.</li>
<li>FOMC statements.</li>
<li>Meeting minutes.</li>
<li>Federal Reserve projections.</li>
<li>Chair and governor speeches.</li>
<li>Press conferences.</li>
<li>Balance-sheet policy.</li>
<li>Liquidity and financial-condition developments.</li>
</ul>
<h3>5.1 Federal Reserve policy expectations</h3>
<p>The engine should evaluate:</p>
<ul>
<li>Expected future rate decisions.</li>
<li>Changes in the expected rate path.</li>
<li>Inflation risks.</li>
<li>Employment conditions.</li>
<li>Economic growth.</li>
<li>Financial stability concerns.</li>
</ul>
<h3>5.2 Relative policy analysis</h3>
<p>EUR/USD depends partly on the difference between expected European and US monetary conditions.</p>
<p>A more restrictive expected US policy path relative to the ECB may support the dollar.</p>
<p>A more restrictive expected ECB path relative to the Federal Reserve may support the euro.</p>
<p>However, interest-rate expectations are only one part of the exchange-rate process.</p>
<p>The application should not treat the policy-rate differential as a complete EUR/USD forecasting model.</p>
<h2>6. Inflation Intelligence</h2>
<p>Inflation is important because it influences central-bank decisions and real interest rates.</p>
<h3>Euro-area indicators</h3>
<p>Monitor:</p>
<ul>
<li>Euro-area Harmonised Index of Consumer Prices (HICP).</li>
<li>Core inflation.</li>
<li>Services inflation.</li>
<li>Producer prices.</li>
<li>Wage developments.</li>
<li>Inflation expectations.</li>
</ul>
<h3>US indicators</h3>
<p>Monitor:</p>
<ul>
<li>Consumer Price Index (CPI).</li>
<li>Core CPI.</li>
<li>Personal Consumption Expenditures (PCE).</li>
<li>Core PCE.</li>
<li>Producer Price Index (PPI).</li>
<li>Wage and inflation expectations.</li>
</ul>
<h3>Analytical requirements</h3>
<p>For each release, record:</p>
<ul>
<li>Previous reading.</li>
<li>Revised previous reading, where applicable.</li>
<li>Consensus expectation.</li>
<li>Actual reading.</li>
<li>Absolute surprise.</li>
<li>Relative surprise, where appropriate.</li>
<li>Relevant components.</li>
<li>Source.</li>
<li>Publication timestamp.</li>
</ul>
<p>The engine should distinguish headline inflation from core inflation and investigate which components explain the result.</p>
<p>A single inflation number may not accurately represent the broader inflation environment.</p>
<h2>7. Employment Intelligence</h2>
<p>Employment conditions influence economic growth, wages, consumption, and monetary policy.</p>
<h3>United States</h3>
<p>Potential indicators:</p>
<ul>
<li>Nonfarm payrolls.</li>
<li>Unemployment rate.</li>
<li>Average hourly earnings.</li>
<li>Initial jobless claims.</li>
<li>Continuing claims.</li>
<li>Job openings.</li>
<li>Labour-force participation.</li>
</ul>
<h3>Euro area</h3>
<p>Potential indicators:</p>
<ul>
<li>Unemployment rate.</li>
<li>Employment growth.</li>
<li>Wage growth.</li>
<li>Labour-force participation.</li>
<li>Vacancy indicators.</li>
<li>National employment reports.</li>
</ul>
<p>The system should assess the overall direction of labour-market conditions rather than reacting to one isolated number.</p>
<p>For example, payroll growth may be strong while unemployment rises and participation changes. Such a release requires a more careful interpretation than simply labelling it positive.</p>
<h2>8. Economic Growth Intelligence</h2>
<p>Growth data provides information about the relative economic performance of the euro area and United States.</p>
<p>Monitor:</p>
<ul>
<li>GDP growth.</li>
<li>Industrial production.</li>
<li>Retail sales.</li>
<li>Consumer spending.</li>
<li>Business investment.</li>
<li>Purchasing Managers' Index (PMI).</li>
<li>Services activity.</li>
<li>Manufacturing activity.</li>
<li>Consumer confidence.</li>
<li>Business confidence.</li>
</ul>
<h3>Relative growth assessment</h3>
<p>The system should evaluate:</p>
<ul>
<li>Whether European growth is accelerating or slowing.</li>
<li>Whether US growth is accelerating or slowing.</li>
<li>Whether the growth difference is widening or narrowing.</li>
<li>Whether market expectations already reflect these developments.</li>
</ul>
<p>A stronger economy does not automatically guarantee a stronger currency.</p>
<p>Financial markets also respond to monetary policy expectations, capital flows, risk sentiment, and the valuation already embedded in exchange rates.</p>
<h2>9. Interest Rates and Bond-Yield Intelligence</h2>
<p>Interest-rate expectations are particularly important to foreign-exchange analysis.</p>
<p>The system should eventually monitor:</p>
<ul>
<li>US Treasury yields.</li>
<li>German government bond yields.</li>
<li>Other major euro-area sovereign yields.</li>
<li>Short-term interest-rate expectations.</li>
<li>Yield-curve movements.</li>
<li>Real yields, where reliable data is available.</li>
</ul>
<h3>9.1 Yield differentials</h3>
<p>A basic relative-yield measure is:</p>
<pre><code class="language-text">Yield Differential = US Yield - German Yield
</code></pre>
<p>The chosen maturity must be stated.</p>
<p>Different maturities represent different expectations and risk considerations.</p>
<h3>9.2 Interpretation</h3>
<p>A widening US-German yield differential may indicate a relative yield advantage for US assets.</p>
<p>A narrowing differential may indicate a reduction in that relative advantage.</p>
<p>However, yield movements can reflect:</p>
<ul>
<li>Monetary policy expectations.</li>
<li>Inflation expectations.</li>
<li>Growth expectations.</li>
<li>Fiscal risk.</li>
<li>Safe-haven demand.</li>
<li>Liquidity conditions.</li>
</ul>
<p>The engine must not automatically interpret every increase in US yields as dollar bullish.</p>
<p>It should investigate what caused the movement.</p>
<h2>10. Economic Calendar Intelligence</h2>
<p>The application should include a reliable economic calendar.</p>
<p>Each event should contain:</p>

Field | Description
-- | --
Event ID | Unique event identifier
Event name | Official event title
Currency | EUR, USD, or other relevant currency
Country or region | Origin of the release
Scheduled time | Original event time
Kampala time | Converted Africa/Kampala time
Impact level | Low, medium, or high
Previous | Previous published result
Forecast | Market consensus
Actual | Released result
Revision | Revised previous result, where applicable
Source | Original publication source
Publication time | When the result became available


<p>The final analysis should explain whether the relative fundamental outlook is:</p>
<ul>
<li>EUR-positive.</li>
<li>USD-positive.</li>
<li>Mixed.</li>
<li>Neutral.</li>
<li>Unclear.</li>
</ul>
<p>These are analytical classifications, not guaranteed exchange-rate outcomes.</p>
<h2>16. Event Impact and Time Horizons</h2>
<p>Different economic developments operate over different time horizons.</p>
<h3>Immediate horizon</h3>
<p>Potentially affected by:</p>
<ul>
<li>Central-bank announcements.</li>
<li>Inflation releases.</li>
<li>Employment releases.</li>
<li>Unexpected geopolitical developments.</li>
<li>Major policy statements.</li>
</ul>
<h3>Short-term horizon</h3>
<p>Potentially affected by:</p>
<ul>
<li>Follow-up commentary.</li>
<li>Repricing of interest-rate expectations.</li>
<li>Changes in yields.</li>
<li>Market positioning.</li>
<li>Continued interpretation of economic data.</li>
</ul>
<h3>Longer-term horizon</h3>
<p>Potentially affected by:</p>
<ul>
<li>Structural growth differences.</li>
<li>Persistent inflation differences.</li>
<li>Monetary-policy regimes.</li>
<li>Fiscal developments.</li>
<li>Long-term capital flows.</li>
</ul>
<p>The application should not assume that the first market reaction represents the final market interpretation.</p>
<h2>17. Fundamental Scenario Generation</h2>
<p>The system should generate conditional scenarios.</p>
<h3>EUR-positive scenario</h3>
<p>Possible conditions:</p>
<ul>
<li>ECB policy expectations become relatively more restrictive.</li>
<li>Euro-area growth improves relative to US growth.</li>
<li>European inflation dynamics support a more restrictive expected policy path.</li>
<li>Euro-area yields strengthen relative to US yields.</li>
<li>Relevant risk developments favour the euro.</li>
</ul>
<h3>USD-positive scenario</h3>
<p>Possible conditions:</p>
<ul>
<li>Federal Reserve policy expectations become relatively more restrictive.</li>
<li>US economic performance strengthens relative to the euro area.</li>
<li>US yields strengthen relative to euro-area yields.</li>
<li>Dollar demand increases because of global risk developments.</li>
</ul>
<h3>Neutral or mixed scenario</h3>
<p>Possible conditions:</p>
<ul>
<li>Economic evidence is balanced.</li>
<li>Central-bank expectations remain similar.</li>
<li>Market expectations have already adjusted.</li>
<li>Major indicators provide conflicting information.</li>
</ul>
<h3>Uncertain scenario</h3>
<p>Possible conditions:</p>
<ul>
<li>Important data is unavailable.</li>
<li>News authenticity is unclear.</li>
<li>Central-bank communication is ambiguous.</li>
<li>Several major events are approaching.</li>
<li>Market reactions are inconsistent.</li>
</ul>
<p>Every scenario should identify supporting evidence, contradictory evidence, assumptions, and invalidation conditions.</p>
<h2>18. Fundamental and Technical Evidence Integration</h2>
<p>Fundamental and technical assessments should remain separate before being combined.</p>
<p>For example:</p>
<ul>
<li>Technical analysis may identify a bullish structure.</li>
<li>Macroeconomic analysis may indicate a relatively stronger dollar outlook.</li>
</ul>
<p>This disagreement should be visible.</p>
<p>The application should investigate:</p>
<ul>
<li>Forecast horizon.</li>
<li>Upcoming economic events.</li>
<li>Relative policy expectations.</li>
<li>Current price structure.</li>
<li>Whether the market has already repriced the fundamental information.</li>
</ul>
<p>It should not force artificial agreement between the two analytical systems.</p>
<h2>19. Fundamental Data Provenance</h2>
<p>Every economic release and news item should retain:</p>
<ul>
<li>Original source.</li>
<li>Original publication URL.</li>
<li>Publication timestamp.</li>
<li>Retrieval timestamp.</li>
<li>Original reported value.</li>
<li>Revised value, where applicable.</li>
<li>Consensus source.</li>
<li>Currency relevance.</li>
<li>Classification method.</li>
<li>AI-generated interpretation, if used.</li>
</ul>
<p>The system should distinguish official releases from third-party commentary.</p>
<p>Official statistical agencies and central banks should be preferred for primary economic data.</p>
<p>Potential primary institutions include:</p>
<ul>
<li>European Central Bank.</li>
<li>Federal Reserve.</li>
<li>Eurostat.</li>
<li>US Bureau of Labor Statistics.</li>
<li>US Bureau of Economic Analysis.</li>
<li>US Census Bureau.</li>
<li>National statistical agencies.</li>
<li>Relevant government departments.</li>
</ul>
<h2>20. API Output Requirements</h2>
<p>The fundamental intelligence service should eventually return structured results.</p>
<p>Illustrative response:</p>
<pre><code class="language-json">{
  &quot;symbol&quot;: &quot;EUR/USD&quot;,
  &quot;analysis_timestamp&quot;: &quot;2026-11-27T09:00:00Z&quot;,
  &quot;eur_outlook&quot;: &quot;NEUTRAL&quot;,
  &quot;usd_outlook&quot;: &quot;MODERATELY_BULLISH&quot;,
  &quot;relative_fundamental_assessment&quot;: &quot;USD_POSITIVE&quot;,
  &quot;ecb_policy&quot;: &quot;UNCHANGED_EXPECTATIONS&quot;,
  &quot;fed_policy&quot;: &quot;RESTRICTIVE_EXPECTATIONS&quot;,
  &quot;yield_differential&quot;: &quot;WIDENING&quot;,
  &quot;economic_surprise&quot;: &quot;MIXED&quot;,
  &quot;upcoming_events&quot;: [],
  &quot;news_risk&quot;: &quot;MODERATE&quot;,
  &quot;evidence&quot;: [],
  &quot;contradictions&quot;: [],
  &quot;warnings&quot;: [],
  &quot;source_quality&quot;: &quot;REQUIRES_VALIDATION&quot;
}
</code></pre>
<p>All values are illustrative.</p>
<p>The real implementation must use verified source information and must not invent unavailable values.</p>
<h2>21. User Interface Requirements</h2>
<p>The application should eventually include:</p>
<h3>Macro dashboard</h3>
<ul>
<li>ECB policy outlook.</li>
<li>Federal Reserve policy outlook.</li>
<li>Inflation trends.</li>
<li>Employment trends.</li>
<li>Growth indicators.</li>
<li>Yield differentials.</li>
</ul>
<h3>Economic calendar</h3>
<ul>
<li>Upcoming events.</li>
<li>Kampala time.</li>
<li>Impact level.</li>
<li>Previous, forecast, and actual values.</li>
<li>Release surprises.</li>
</ul>
<h3>News intelligence</h3>
<ul>
<li>Important headlines.</li>
<li>Original source links.</li>
<li>Currency relevance.</li>
<li>Event summaries.</li>
<li>Evidence and uncertainty.</li>
</ul>
<h3>Relative currency outlook</h3>
<ul>
<li>EUR assessment.</li>
<li>USD assessment.</li>
<li>Relative fundamental balance.</li>
<li>Supporting and opposing factors.</li>
</ul>
<h3>Event-risk panel</h3>
<ul>
<li>Upcoming high-impact events.</li>
<li>Time until release.</li>
<li>Potential affected timeframes.</li>
<li>Data availability and source quality.</li>
</ul>
<p>The interface should separate verified facts from AI interpretation.</p>
<h2>22. Testing and Validation</h2>
<p>The system should test:</p>
<ul>
<li>Correct event identification.</li>
<li>Accurate timezone conversion.</li>
<li>Correct previous and revised values.</li>
<li>Accurate consensus and actual comparisons.</li>
<li>Source attribution.</li>
<li>Duplicate news detection.</li>
<li>Publication-time ordering.</li>
<li>Currency classification.</li>
<li>News authenticity handling.</li>
<li>Correct interpretation of indicator direction.</li>
<li>Historical event-response analysis.</li>
</ul>
<p>Historical relationships should be evaluated using chronological testing.</p>
<p>The application must avoid look-ahead bias by ensuring that a historical forecast only uses information available at the time it would have been generated.</p>
<h2>23. Implementation Roadmap</h2>
<h3>Phase 1 — Economic calendar foundation</h3>
<ul>
<li>Identify reliable calendar sources.</li>
<li>Normalize event records.</li>
<li>Implement Kampala time conversion.</li>
<li>Store previous, forecast, and actual values.</li>
<li>Verify event publication timestamps.</li>
</ul>
<h3>Phase 2 — Central-bank intelligence</h3>
<ul>
<li>Monitor ECB communications.</li>
<li>Monitor Federal Reserve communications.</li>
<li>Extract policy decisions and guidance.</li>
<li>Track changes in policy expectations.</li>
</ul>
<h3>Phase 3 — Economic indicator analysis</h3>
<ul>
<li>Inflation.</li>
<li>Employment.</li>
<li>Growth.</li>
<li>Retail sales.</li>
<li>Business activity.</li>
<li>Bond yields.</li>
</ul>
<h3>Phase 4 — News intelligence</h3>
<ul>
<li>News ingestion.</li>
<li>Source verification.</li>
<li>Event classification.</li>
<li>Currency relevance.</li>
<li>Duplicate detection.</li>
<li>AI-assisted summarization.</li>
</ul>
<h3>Phase 5 — Relative macroeconomic assessment</h3>
<ul>
<li>EUR versus USD comparison.</li>
<li>Yield-differential analysis.</li>
<li>Economic-surprise analysis.</li>
<li>Fundamental scenario generation.</li>
</ul>
<h3>Phase 6 — Forecast integration</h3>
<ul>
<li>Connect fundamental features to forecasting models.</li>
<li>Evaluate incremental predictive value.</li>
<li>Integrate event-risk warnings.</li>
<li>Monitor model performance around major releases.</li>
</ul>
<hr />
<h2>24. Definition of Done</h2>
<p>The Fundamental Analysis and News Intelligence Engine should not be considered complete until:</p>
<ul>
<li>[ ] ECB communications can be retrieved and attributed.</li>
<li>[ ] Federal Reserve communications can be retrieved and attributed.</li>
<li>[ ] Economic releases are stored with original timestamps.</li>
<li>[ ] Event times are correctly converted to Kampala time.</li>
<li>[ ] Previous, forecast, actual, and revised values are distinguished.</li>
<li>[ ] Economic surprises are calculated correctly.</li>
<li>[ ] Inflation and employment developments are evaluated.</li>
<li>[ ] Growth indicators are evaluated.</li>
<li>[ ] Yield differentials are monitored.</li>
<li>[ ] News sources are traceable.</li>
<li>[ ] Verified facts are separated from AI interpretation.</li>
<li>[ ] EUR and USD are evaluated relatively.</li>
<li>[ ] Fundamental scenarios identify contradictions and uncertainty.</li>
<li>[ ] Historical testing avoids look-ahead bias.</li>
<li>[ ] Forecasts disclose relevant upcoming event risks.</li>
</ul>
<h2>25. Final Principle</h2>
<p>The market does not react simply to whether news is good or bad.</p>
<p>It reacts to how new information changes expectations, valuations, policy assumptions, and positioning.</p>
<p>A strong economic release may weaken a currency if the market expected an even stronger result. A weak release may strengthen a currency if investors had anticipated something worse.</p>
<p><strong>The system must analyse the difference between what happened and what the market expected to happen.</strong></p>
<p><strong>End of Fundamental Analysis, Macroeconomics &amp; News Intelligence.</strong></p>
