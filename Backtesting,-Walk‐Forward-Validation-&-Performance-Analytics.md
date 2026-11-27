<h1>Backtesting, Walk-Forward Validation &amp; Performance Analytics</h1>
<h2>1. Purpose</h2>
<p>The Backtesting and Performance Analytics layer evaluates whether the EUR/USD Distribution Forecaster's models, analytical methods and decision rules have demonstrated useful performance on historical data.</p>
<p>Its purpose is to answer a fundamental question:</p>
<p><strong>Would this system have produced useful, reliable and risk-controlled assessments when applied to historical market conditions using only information available at the time?</strong></p>
<p>A model that produces attractive forecasts today is not necessarily a useful model.</p>
<p>A strategy that performs well on a selected historical period may simply have adapted to noise or benefited from conditions that are unlikely to repeat.</p>
<p>The backtesting system must therefore prioritize:</p>
<ul>
<li>Historical realism.</li>
<li>Chronological testing.</li>
<li>Data integrity.</li>
<li>Reproducibility.</li>
<li>Benchmark comparison.</li>
<li>Risk-adjusted performance.</li>
<li>Out-of-sample evidence.</li>
<li>Transparent reporting.</li>
</ul>
<p>Backtesting is not proof of future profitability.</p>
<p>It is a method of evaluating historical behaviour under documented assumptions.</p>
<h2>2. Backtesting principles</h2>
<p>The system must follow these principles:</p>
<ol>
<li>Never use future information when generating a historical forecast.</li>
<li>Preserve chronological order during time-series validation.</li>
<li>Separate training, validation and testing data.</li>
<li>Include realistic trading costs where strategy performance is evaluated.</li>
<li>Compare complex models against simple baselines.</li>
<li>Report losing periods as well as profitable periods.</li>
<li>Avoid selecting models solely because they performed best historically.</li>
<li>Record the exact data, parameters and code version used.</li>
<li>Test performance across different market regimes.</li>
<li>Report uncertainty around performance estimates.</li>
<li>Distinguish forecasting accuracy from trading profitability.</li>
<li>Treat failed validation as useful information rather than hiding it.</li>
</ol>
<h2>3. Forecast validation versus strategy backtesting</h2>
<p>These are related but different activities.</p>
<h3>3.1 Forecast validation</h3>
<p>Forecast validation examines whether the model predicted future market outcomes accurately.</p>
<p>Examples:</p>
<ul>
<li>Did the predicted direction match the eventual direction?</li>
<li>Was the predicted probability calibrated?</li>
<li>Did actual prices fall within the predictive interval at the expected frequency?</li>
<li>Did the model outperform a random-walk or no-change baseline?</li>
</ul>
<p>Forecast validation does not require the system to execute trades.</p>
<h3>3.2 Strategy backtesting</h3>
<p>Strategy backtesting evaluates the financial performance of a defined trading strategy.</p>
<p>It considers:</p>
<ul>
<li>Entry rules.</li>
<li>Exit rules.</li>
<li>Position sizing.</li>
<li>Stop-loss rules.</li>
<li>Take-profit rules.</li>
<li>Trading costs.</li>
<li>Slippage.</li>
<li>Exposure.</li>
<li>Drawdown.</li>
<li>Account equity.</li>
</ul>
<p>A forecasting model can be accurate without generating a profitable trading strategy.</p>
<p>Likewise, a strategy may make money during a particular historical period without having a reliable forecasting model.</p>
<p>The system must report these two evaluations separately.</p>
<h2>4. Historical data requirements</h2>
<p>A backtest is only as reliable as the data used.</p>
<p>The historical dataset should contain:</p>
<ul>
<li>Instrument.</li>
<li>Timestamp.</li>
<li>Open.</li>
<li>High.</li>
<li>Low.</li>
<li>Close.</li>
<li>Volume, where available and meaningful.</li>
<li>Data provider.</li>
<li>Timeframe.</li>
<li>Price convention.</li>
<li>Data-quality status.</li>
</ul>
<p>Additional data may be required for realistic strategy testing:</p>
<ul>
<li>Bid and ask prices.</li>
<li>Historical spread.</li>
<li>Commission.</li>
<li>Swap or financing costs.</li>
<li>Trading-session information.</li>
<li>Broker contract specifications.</li>
<li>Economic announcement timestamps.</li>
</ul>
<p>The system must document whether historical prices represent bid, ask, midpoint or another price convention.</p>
<p>A midpoint-price backtest that ignores spread may substantially overstate real trading performance.</p>
<h3>4.1 Data completeness</h3>
<p>Before testing, the system should check:</p>
<ul>
<li>Missing observations.</li>
<li>Duplicate timestamps.</li>
<li>Invalid OHLC relationships.</li>
<li>Abnormal price jumps.</li>
<li>Incorrect time ordering.</li>
<li>Unexpected gaps.</li>
<li>Timezone inconsistencies.</li>
<li>Changes in data-provider methodology.</li>
</ul>
<p>Missing observations must not automatically be filled using future information.</p>
<p>Any interpolation or data-repair procedure must be documented and justified.</p>
<h3>4.2 Historical data limitations</h3>
<p>Historical FX data may differ between providers and brokers.</p>
<p>The system should identify:</p>
<ul>
<li>Whether data comes from a broker or reference provider.</li>
<li>Whether spreads are actual historical spreads or estimates.</li>
<li>Whether tick-level data is available.</li>
<li>Whether candle prices include bid and ask information.</li>
<li>Whether historical volume represents centralized exchange volume or provider-specific activity.</li>
</ul>
<p>Spot foreign exchange is a decentralized market. Provider-specific data should not be presented as a complete record of all global FX trading activity.</p>
<h2>5. Data splitting</h2>
<p>Historical observations should be divided chronologically.</p>
<p>A general structure is:</p>

Dataset | Purpose
-- | --
Training | Estimate model parameters
Validation | Select model configuration and tune parameters
Test | Evaluate performance on previously unseen observations


<p>A model validated on daily observations should not automatically be described as validated for M15 trading.</p>
<p>Each horizon requires its own evaluation evidence.</p>
<h2>15. Robustness and sensitivity testing</h2>
<p>Robustness testing examines whether a model's performance depends on a narrow or fragile set of assumptions.</p>
<p>Tests may include:</p>
<ul>
<li>Alternative training windows.</li>
<li>Different parameter values.</li>
<li>Different data providers.</li>
<li>Different spreads.</li>
<li>Higher slippage assumptions.</li>
<li>Different market regimes.</li>
<li>Different stop-loss distances.</li>
<li>Different entry thresholds.</li>
<li>Different forecast horizons.</li>
<li>Exclusion of unusual historical periods.</li>
</ul>
<p>A strategy that collapses after a small parameter change may be overfitted or unstable.</p>
<p>The system should report sensitivity rather than selecting only the most favourable result.</p>
<h2>16. Overfitting and model selection</h2>
<p>Overfitting occurs when a model learns patterns that describe historical noise rather than relationships likely to persist.</p>
<p>Warning signs include:</p>
<ul>
<li>Very high historical performance but poor out-of-sample results.</li>
<li>Extreme sensitivity to parameter changes.</li>
<li>Large performance differences across adjacent periods.</li>
<li>Too many model parameters relative to available data.</li>
<li>Repeated optimization against the same test period.</li>
<li>Dependence on a small number of unusually profitable trades.</li>
</ul>
<p>Possible controls include:</p>
<ul>
<li>Simpler models.</li>
<li>Regularization.</li>
<li>Limited parameter searches.</li>
<li>Walk-forward validation.</li>
<li>Untouched holdout periods.</li>
<li>Benchmark comparison.</li>
<li>Stability analysis.</li>
</ul>
<p>The system should not automatically prefer the model with the highest historical return.</p>
<h2>17. Statistical uncertainty</h2>
<p>Backtest results are estimates based on finite historical observations.</p>
<p>They are not exact measurements of future performance.</p>
<p>The system should consider:</p>
<ul>
<li>Sample size.</li>
<li>Variance of returns.</li>
<li>Confidence intervals.</li>
<li>Stability across periods.</li>
<li>Number of independent observations.</li>
<li>Dependence between overlapping forecasts.</li>
<li>Sensitivity to exceptional events.</li>
</ul>
<p>A strategy with ten trades does not provide the same level of evidence as one tested over hundreds of suitably distributed trades.</p>
<p>However, a large trade count alone does not guarantee validity if the observations are highly dependent or the backtest contains leakage.</p>
<h2>18. Performance reports</h2>
<p>The system should generate reports that are understandable and auditable.</p>
<p>A report should contain:</p>
<h3>Dataset information</h3>
<ul>
<li>Instrument.</li>
<li>Provider.</li>
<li>Timeframe.</li>
<li>Start date.</li>
<li>End date.</li>
<li>Number of observations.</li>
<li>Data-quality summary.</li>
</ul>
<h3>Model information</h3>
<ul>
<li>Model name.</li>
<li>Model version.</li>
<li>Training method.</li>
<li>Parameter set.</li>
<li>Forecast horizon.</li>
<li>Validation procedure.</li>
</ul>
<h3>Forecast performance</h3>
<ul>
<li>MAE.</li>
<li>RMSE.</li>
<li>Brier score.</li>
<li>Log loss.</li>
<li>Calibration.</li>
<li>Predictive-interval coverage.</li>
<li>Benchmark comparison.</li>
</ul>
<h3>Strategy performance</h3>
<ul>
<li>Total net return.</li>
<li>Gross profit.</li>
<li>Gross loss.</li>
<li>Win rate.</li>
<li>Profit factor.</li>
<li>Maximum drawdown.</li>
<li>Expectancy.</li>
<li>Average win.</li>
<li>Average loss.</li>
<li>Number of trades.</li>
<li>Trading costs.</li>
</ul>
<h3>Limitations</h3>
<ul>
<li>Data limitations.</li>
<li>Execution assumptions.</li>
<li>Sample-size concerns.</li>
<li>Regime dependence.</li>
<li>Parameter sensitivity.</li>
<li>Unvalidated assumptions.</li>
</ul>
<p>Reports should show losing periods and failed tests, not only successful examples.</p>
<h2>19. Proposed backtest result schema</h2>
<p>Illustrative API structure:</p>
<pre><code class="language-json">{
  &quot;backtest_id&quot;: &quot;example_run&quot;,
  &quot;instrument&quot;: &quot;EUR/USD&quot;,
  &quot;timeframe&quot;: &quot;H1&quot;,
  &quot;dataset&quot;: {
    &quot;provider&quot;: null,
    &quot;start&quot;: null,
    &quot;end&quot;: null,
    &quot;observations&quot;: null,
    &quot;quality_status&quot;: &quot;UNKNOWN&quot;
  },
  &quot;model&quot;: {
    &quot;name&quot;: null,
    &quot;version&quot;: null,
    &quot;training_method&quot;: &quot;WALK_FORWARD&quot;
  },
  &quot;forecast_metrics&quot;: {
    &quot;mae&quot;: null,
    &quot;rmse&quot;: null,
    &quot;brier_score&quot;: null,
    &quot;log_loss&quot;: null,
    &quot;calibration&quot;: null,
    &quot;interval_coverage&quot;: null
  },
  &quot;strategy_metrics&quot;: {
    &quot;net_return&quot;: null,
    &quot;win_rate&quot;: null,
    &quot;profit_factor&quot;: null,
    &quot;maximum_drawdown&quot;: null,
    &quot;expectancy&quot;: null,
    &quot;trade_count&quot;: null
  },
  &quot;benchmark_comparison&quot;: null,
  &quot;robustness_status&quot;: &quot;UNVERIFIED&quot;,
  &quot;limitations&quot;: [],
  &quot;overall_status&quot;: &quot;NOT_VALIDATED&quot;
}
</code></pre>
<p>This is a proposed schema, not a claim that the current API already provides these fields.</p>
<h2>20. Historical performance versus live monitoring</h2>
<p>Backtesting evaluates historical behaviour.</p>
<p>Forward testing evaluates performance as new market data becomes available.</p>
<p>The system should support both.</p>
<h3>Historical testing</h3>
<p>Uses previously collected data and documented simulation assumptions.</p>
<h3>Demo forward testing</h3>
<p>Generates forecasts and records hypothetical or demo-account decisions as new market conditions develop.</p>
<h3>Live monitoring</h3>
<p>Observes deployed model performance using current data and actual outcomes.</p>
<p>These stages must remain distinguishable.</p>
<p>A model that passes historical testing should still be monitored for performance deterioration after deployment.</p>
<h2>21. Model acceptance criteria</h2>
<p>A model should not be promoted into operational use simply because it produces a forecast.</p>
<p>Before acceptance, it should demonstrate:</p>
<ul>
<li>Reliable input data.</li>
<li>Reproducible calculations.</li>
<li>No known look-ahead leakage.</li>
<li>Chronological validation.</li>
<li>Comparison against appropriate baselines.</li>
<li>Acceptable forecast performance.</li>
<li>Appropriate probability calibration where probabilities are displayed.</li>
<li>Robustness across relevant market conditions.</li>
<li>Transparent limitations.</li>
<li>Sufficient evidence for its intended horizon.</li>
</ul>
<p>Acceptance thresholds must be defined before the final evaluation where practical.</p>
<p>They must not be changed retrospectively to make a failed model appear successful.</p>
<h2>22. Failure conditions</h2>
<p>The system should reject or qualify backtest results when:</p>
<ul>
<li>Historical data is materially incomplete.</li>
<li>Future information has entered the calculations.</li>
<li>Training and test periods overlap incorrectly.</li>
<li>Execution costs are ignored where they are material.</li>
<li>The test sample is too small.</li>
<li>The strategy is highly sensitive to small parameter changes.</li>
<li>The benchmark comparison is missing.</li>
<li>The model's intended horizon differs from the tested horizon.</li>
<li>Results cannot be reproduced.</li>
<li>The report omits important losing periods.</li>
</ul>
<p>A failed backtest is not a reason to hide the result.</p>
<p>It is evidence that the model or strategy needs improvement.</p>
<h2>23. Implementation status and roadmap</h2>
<p><strong>Core requirements</strong></p>
<ul>
<li>Historical data-quality checks.</li>
<li>Chronological data splitting.</li>
<li>Walk-forward validation.</li>
<li>Benchmark comparison.</li>
<li>Forecast-performance metrics.</li>
<li>Trading-cost assumptions.</li>
<li>Reproducible reports.</li>
</ul>
<p><strong>Proposed capabilities</strong></p>
<ul>
<li>Automated backtest runner.</li>
<li>Multi-regime performance analysis.</li>
<li>Robustness testing.</li>
<li>Parameter sensitivity reports.</li>
<li>Forecast calibration dashboards.</li>
<li>Demo forward-testing integration.</li>
<li>Automated model acceptance gates.</li>
<li>Historical model-version comparison.</li>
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
<p>Documentation does not prove that a backtesting capability is operational.</p>
<h3>Recommended implementation sequence</h3>
<ol>
<li>Establish a clean historical EUR/USD dataset.</li>
<li>Define forecast targets and outcomes.</li>
<li>Implement simple benchmarks.</li>
<li>Build chronological train-validation-test procedures.</li>
<li>Implement walk-forward evaluation.</li>
<li>Add leakage checks.</li>
<li>Implement forecast metrics.</li>
<li>Add probability calibration tests.</li>
<li>Add strategy simulation separately from forecast validation.</li>
<li>Add realistic spread and execution-cost assumptions.</li>
<li>Add drawdown and risk metrics.</li>
<li>Add regime-based evaluation.</li>
<li>Add sensitivity and robustness testing.</li>
<li>Generate reproducible performance reports.</li>
<li>Connect validated results to model acceptance rules.</li>
<li>Monitor performance through demo forward testing.</li>
</ol>
<h2>24. Final design principle</h2>
<p>A backtest should not be designed to prove that a model works.</p>
<p>It should be designed to discover whether the model works, where it works, where it fails and how much confidence the available evidence justifies.</p>
<p>The system must not confuse:</p>
<ul>
<li>Historical profitability with future profitability.</li>
<li>High win rate with positive expectancy.</li>
<li>Forecast accuracy with trading success.</li>
<li>A large sample with independent evidence.</li>
<li>Optimized performance with robust performance.</li>
<li>A successful backtest with a validated live system.</li>
</ul>
<p><strong>The purpose of backtesting is not to manufacture confidence. It is to expose weaknesses before they become expensive in real trading.</strong></p>
