<h1>Risk Management, Position Sizing &amp; Capital Preservation</h1>
<h2>1. Purpose</h2>
<p>Risk Management is the protective layer of the EUR/USD Distribution Forecaster.</p>
<p>Its primary responsibility is to prevent analytical confidence, market excitement or forecasting errors from exposing an account to unacceptable losses.</p>
<p>The system must recognize that even a well-supported forecast can be wrong.</p>
<p>A trader can correctly identify the broader market direction and still lose money because of:</p>
<ul>
<li>Poor entry timing.</li>
<li>Excessive position size.</li>
<li>An unsuitable stop-loss.</li>
<li>Unexpected volatility.</li>
<li>Spread and slippage.</li>
<li>News events.</li>
<li>Overtrading.</li>
<li>Correlated positions.</li>
<li>Emotional decisions.</li>
</ul>
<p>The objective is not to eliminate losses. That is impossible.</p>
<p>The objective is to ensure that individual losses and sequences of losses remain controlled enough for the trader to preserve capital and continue learning.</p>
<p><strong>Capital preservation takes priority over maximizing returns.</strong></p>
<h2>2. Risk management principles</h2>
<p>The system must follow these principles:</p>
<ol>
<li>Define risk before entering a position.</li>
<li>Calculate position size from the permitted loss, not from confidence.</li>
<li>Require a defined exit or invalidation condition for every proposed trade.</li>
<li>Never increase risk simply because previous trades were profitable.</li>
<li>Never increase risk to recover a previous loss.</li>
<li>Avoid excessive exposure to correlated positions.</li>
<li>Account for spread, commission, swaps and slippage.</li>
<li>Treat stop-loss execution as subject to market conditions and broker execution.</li>
<li>Enforce daily and account-level risk limits.</li>
<li>Permit HOLD and ABSTAIN when risk cannot be calculated reliably.</li>
<li>Separate analytical confidence from financial exposure.</li>
<li>Make risk controls independent of the forecasting engine.</li>
</ol>
<h2>3. The relationship between analysis and risk</h2>
<p>The system must distinguish four different questions.</p>

Component | Question
-- | --
Market analysis | What might EUR/USD do?
Evidence assessment | How reliable is the available evidence?
Trade setup | Is there a defined entry and invalidation condition?
Risk management | Can the potential loss be kept within permitted limits?


<p>These states are independent of the bullish or bearish market assessment.</p>
<p>For example, a market setup can be analytically strong while its proposed position is REJECTED.</p>
<h2>21. Risk monitoring and audit trail</h2>
<p>The system should record:</p>
<ul>
<li>Account equity at assessment time.</li>
<li>Configured risk limits.</li>
<li>Entry price.</li>
<li>Stop-loss.</li>
<li>Position size.</li>
<li>Contract specifications.</li>
<li>Estimated pip value.</li>
<li>Estimated costs.</li>
<li>Aggregate exposure.</li>
<li>Daily and weekly loss status.</li>
<li>Risk decision.</li>
<li>Blocking reason.</li>
<li>Calculation version.</li>
<li>Timestamp.</li>
</ul>
<p>When a position is modified, the system should record the change and its effect on risk.</p>
<p>Risk calculations should be reproducible.</p>
<p>The system should not silently change a user's configured risk limits.</p>
<h2>22. Testing requirements</h2>
<h3>Position-size accuracy</h3>
<ul>
<li>Test different account currencies.</li>
<li>Test different contract sizes.</li>
<li>Test different stop distances.</li>
<li>Test minimum and maximum broker volumes.</li>
<li>Test volume-step rounding.</li>
<li>Confirm that rounding never exceeds the configured risk limit.</li>
</ul>
<h3>Stop-loss behaviour</h3>
<ul>
<li>Confirm that every proposed trade has a defined invalidation level.</li>
<li>Test stop modifications.</li>
<li>Test gaps and slippage assumptions.</li>
<li>Ensure that widening a stop does not silently increase permitted risk.</li>
</ul>
<h3>Account protection</h3>
<ul>
<li>Test daily loss limits.</li>
<li>Test weekly loss limits.</li>
<li>Test drawdown thresholds.</li>
<li>Test aggregate open-risk limits.</li>
<li>Test consecutive-loss review rules.</li>
</ul>
<h3>Correlated exposure</h3>
<ul>
<li>Test multiple positions with shared currency exposure.</li>
<li>Test changing correlations.</li>
<li>Confirm that portfolio exposure is not treated as a simple sum of independent risks without qualification.</li>
</ul>
<h3>Trading costs</h3>
<ul>
<li>Test spread.</li>
<li>Test commission.</li>
<li>Test swap.</li>
<li>Test slippage.</li>
<li>Test missing cost information.</li>
</ul>
<h3>Risk independence</h3>
<ul>
<li>Confirm that a high confidence score cannot override a risk rejection.</li>
<li>Confirm that the decision engine cannot bypass account-level restrictions.</li>
</ul>
<h2>23. Implementation status and roadmap</h2>
<p><strong>Core requirements</strong></p>
<ul>
<li>Risk-first architecture.</li>
<li>Position sizing from permitted monetary risk.</li>
<li>Stop-loss and invalidation requirements.</li>
<li>Independent risk checks.</li>
<li>Capital-preservation controls.</li>
<li>Demo-first learning support.</li>
</ul>
<p><strong>Proposed capabilities</strong></p>
<ul>
<li>Daily and weekly loss locks.</li>
<li>Portfolio exposure monitoring.</li>
<li>Correlation-aware risk.</li>
<li>Event-risk adjustments.</li>
<li>Automated risk audit logs.</li>
<li>Broker-specific contract specifications.</li>
<li>Drawdown monitoring.</li>
<li>Risk-aware scenario analysis.</li>
</ul>
<p><strong>Implementation status</strong></p>
<p>Every capability must be labelled:</p>
<ul>
<li>IMPLEMENTED AND VERIFIED.</li>
<li>IMPLEMENTED BUT NOT FULLY VALIDATED.</li>
<li>PROPOSED.</li>
<li>NOT IMPLEMENTED.</li>
<li>UNVERIFIED.</li>
</ul>
<p>Documentation alone does not prove that a risk control is active.</p>
<h3>Recommended implementation sequence</h3>
<ol>
<li>Define the account and instrument data structures.</li>
<li>Obtain broker-specific contract specifications.</li>
<li>Implement permitted-risk calculations.</li>
<li>Implement position-size calculations.</li>
<li>Implement stop-loss validation.</li>
<li>Add spread and transaction-cost estimates.</li>
<li>Add volume-step and minimum-size checks.</li>
<li>Add daily and weekly loss controls.</li>
<li>Add aggregate exposure calculations.</li>
<li>Add drawdown monitoring.</li>
<li>Add audit logging.</li>
<li>Test all controls with simulated accounts and positions.</li>
<li>Integrate risk results with the Decision Framework.</li>
<li>Verify that no analytical output can bypass risk restrictions.</li>
</ol>
<h2>24. Final design principle</h2>
<p>The purpose of risk management is not to help the trader take bigger positions.</p>
<p>It is to ensure that a single bad decision, a series of losing trades or an unexpected market event does not cause disproportionate damage.</p>
<p>The system must never confuse:</p>
<ul>
<li>Leverage with safety.</li>
<li>Confidence with certainty.</li>
<li>A good forecast with a good trade.</li>
<li>Available margin with affordable risk.</li>
<li>An unrealized loss with a reason to hold indefinitely.</li>
<li>Recovery ambition with a valid trading strategy.</li>
</ul>
<p><strong>A trader's first responsibility is to remain in a position to trade another day.</strong></p>
