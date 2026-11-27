<h1>16. Testing Strategy, Quality Assurance &amp; Release Management</h1>
<h2>16.1 Purpose</h2>
<p>The EUR/USD Distribution Forecaster combines market-data acquisition, data-quality assessment, technical analysis, macroeconomic intelligence, quantitative forecasting, evidence evaluation, risk management, and API delivery.</p>
<p>A defect in any one of these components can affect the reliability of the entire system.</p>
<p>For example:</p>
<ul>
<li>A market-data error can produce incorrect technical indicators.</li>
<li>Incorrect timestamps can distort historical analysis.</li>
<li>Data leakage can make a forecasting model appear more accurate than it really is.</li>
<li>A mathematical implementation error can distort a probability distribution.</li>
<li>An API response error can cause the frontend to display misleading information.</li>
<li>A deployment mistake can leave users interacting with an outdated version.</li>
</ul>
<p>Testing must therefore evaluate both individual components and the complete system.</p>
<p>The objective is not simply to make the application run. The objective is to establish whether its outputs are correct, reproducible, explainable, and sufficiently reliable for their intended use.</p>
<p><strong>Important:</strong> This page defines the testing and release framework. A test is considered passed only when it has actually been executed and its result recorded.</p>
<hr />
<h2>16.2 Quality Assurance Principles</h2>
<p>The project should follow these principles.</p>
<h3>1. Correctness before complexity</h3>
<p>A simple model implemented correctly is more valuable than a sophisticated model containing untested assumptions or mathematical errors.</p>
<h3>2. Test each layer independently</h3>
<p>Market data, technical indicators, quantitative models, risk calculations, API endpoints, and frontend components should each have their own tests.</p>
<h3>3. Test the complete system</h3>
<p>Passing individual unit tests does not guarantee that the components work correctly together.</p>
<p>Integration and end-to-end testing are therefore necessary.</p>
<h3>4. Prevent future information leakage</h3>
<p>A historical forecast must use only information that would genuinely have been available at the time the forecast was generated.</p>
<h3>5. Reproducibility</h3>
<p>The project should retain enough information to reproduce important forecasts and validation results.</p>
<h3>6. Test failure conditions</h3>
<p>The system must be tested when providers fail, data is incomplete, calculations return invalid values, or the database is unavailable.</p>
<h3>7. Never confuse a successful test with proven profitability</h3>
<p>A technically correct forecast engine does not automatically produce a profitable trading strategy.</p>
<p>Software quality, forecasting quality, and trading performance are separate evaluation areas.</p>
<hr />
<h2>16.3 Testing Levels</h2>
<p>The testing architecture should contain several complementary levels.</p>

Testing level | Main purpose | Example
-- | -- | --
Unit testing | Test an individual function or component | ATR calculation
Integration testing | Test communication between components | Provider adapter and data normalizer
API testing | Verify endpoint behaviour and response contracts | /v6/market-snapshot-lite
End-to-end testing | Test a complete user workflow | Market data to dashboard
Regression testing | Detect previously fixed problems | Previously failing data-quality test
Statistical validation | Evaluate forecasting performance | Brier score and calibration
Strategy backtesting | Evaluate a defined trading strategy | EUR/USD historical simulation
Security testing | Identify vulnerabilities | Input validation and access control
Deployment testing | Verify the deployed service | Health check and version verification


<p>Failed tests should not be silently removed from reports.</p>
<p>Where a test is blocked by an unavailable provider or service, record the reason rather than marking it as passed.</p>
<hr />
<h2>16.21 Testing Roadmap</h2>
<h3>Phase 1: Foundation</h3>
<ul>
<li>[ ] Establish a consistent testing framework.</li>
<li>[ ] Create unit tests for data normalization.</li>
<li>[ ] Test data-quality rules.</li>
<li>[ ] Test core technical indicators.</li>
<li>[ ] Test API response schemas.</li>
<li>[ ] Add regression tests for known defects.</li>
</ul>
<h3>Phase 2: Quantitative verification</h3>
<ul>
<li>[ ] Test OU model mathematics.</li>
<li>[ ] Test volatility-regime calculations.</li>
<li>[ ] Test forecast distributions.</li>
<li>[ ] Verify probability normalization.</li>
<li>[ ] Test edge cases and numerical stability.</li>
<li>[ ] Establish reproducible historical validation.</li>
</ul>
<h3>Phase 3: Statistical and strategy evaluation</h3>
<ul>
<li>[ ] Implement walk-forward evaluation.</li>
<li>[ ] Compare against appropriate baselines.</li>
<li>[ ] Evaluate calibration.</li>
<li>[ ] Evaluate distributional forecasts.</li>
<li>[ ] Test realistic trading costs.</li>
<li>[ ] Evaluate drawdown and risk-adjusted performance.</li>
</ul>
<h3>Phase 4: System and deployment quality</h3>
<ul>
<li>[ ] Add integration tests.</li>
<li>[ ] Add end-to-end frontend tests.</li>
<li>[ ] Add controlled failure testing.</li>
<li>[ ] Automate CI quality gates.</li>
<li>[ ] Verify staging deployments.</li>
<li>[ ] Document rollback procedures.</li>
</ul>
<h3>Phase 5: Continuous improvement</h3>
<ul>
<li>[ ] Monitor production behaviour.</li>
<li>[ ] Track model performance drift.</li>
<li>[ ] Reassess baselines periodically.</li>
<li>[ ] Review dependencies and vulnerabilities.</li>
<li>[ ] Maintain test evidence.</li>
<li>[ ] Retire models that no longer meet acceptance requirements.</li>
</ul>
<hr />
<h2>16.22 Final Quality Principle</h2>
<p>The purpose of testing is not to prove that the system is always right.</p>
<p>It is to discover where the system is wrong, understand why it is wrong, measure the consequences, and prevent unsupported outputs from being presented as reliable conclusions.</p>
<p>The EUR/USD Distribution Forecaster should earn trust through repeatable evidence.</p>
<p>A forecast should be traceable to its data, model, assumptions, validation history, and release version.</p>
<p>When the evidence is insufficient, the system must be allowed to say so.</p>
<p><strong>A system that knows when not to make a forecast is more trustworthy than one that always produces an answer.</strong></p>
