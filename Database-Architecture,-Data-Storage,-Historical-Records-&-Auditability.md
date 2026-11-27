<h1>Database Architecture, Data Storage, Historical Records &amp; Auditability</h1>
<h2>1. Purpose</h2>
<p>The database is the platform's long-term memory.</p>
<p>It should preserve the information required to operate the EUR/USD Distribution Forecaster, investigate its behaviour, evaluate its predictions, and improve its models.</p>
<p>The database must do more than store the latest EUR/USD price.</p>
<p>It should preserve the relationship between:</p>
<ul>
<li>Market observations.</li>
<li>Data sources.</li>
<li>Data-quality assessments.</li>
<li>Analytical features.</li>
<li>Macroeconomic information.</li>
<li>Forecast distributions.</li>
<li>Model versions.</li>
<li>Evidence assessments.</li>
<li>Decision states.</li>
<li>Risk calculations.</li>
<li>Historical outcomes.</li>
<li>Validation reports.</li>
<li>System events.</li>
</ul>
<p>The central requirement is historical integrity.</p>
<p>If the system generates a forecast at a particular time, it should be possible to reconstruct what information was available, which model was used, what the model produced, and how the result performed later.</p>
<p><strong>The database must preserve what the system knew at the time—not merely what it knows now.</strong></p>
<h2>2. Database Design Principles</h2>
<h3>2.1 Preserve historical truth</h3>
<p>Historical records should not be silently rewritten when new observations become available.</p>
<p>For example, if a provider corrects an old EUR/USD candle, the system should retain enough information to identify the original observation and the corrected version.</p>
<p>This is important because historical forecasts must be evaluated using the information that was available when they were generated.</p>
<h3>2.2 Separate raw data from derived data</h3>
<p>Raw market observations should be stored separately from calculated indicators, features, forecasts, and decisions.</p>
<p>This makes it easier to:</p>
<ul>
<li>Recalculate features.</li>
<li>Test alternative models.</li>
<li>Investigate calculation errors.</li>
<li>Compare model versions.</li>
<li>Trace an output back to its original inputs.</li>
</ul>
<h3>2.3 Maintain data provenance</h3>
<p>Every important record should identify its origin.</p>
<p>Where applicable, preserve:</p>
<ul>
<li>Provider.</li>
<li>Instrument.</li>
<li>Timeframe.</li>
<li>Observation timestamp.</li>
<li>Retrieval timestamp.</li>
<li>Processing timestamp.</li>
<li>Data version.</li>
<li>Transformation method.</li>
</ul>
<h3>2.4 Avoid unnecessary duplication</h3>
<p>The database should avoid storing identical information repeatedly without a clear reason.</p>
<p>However, avoiding duplication must not compromise historical reproducibility.</p>
<p>For example, a forecast record should be linked to the exact input dataset or immutable snapshot used to generate it.</p>
<h3>2.5 Design for growth</h3>
<p>The architecture should support increasing volumes of market observations, model outputs, and historical evaluations without requiring a complete redesign.</p>
<h3>2.6 Protect sensitive information</h3>
<p>Provider credentials, private account details, and user-specific information must be handled securely.</p>
<p>Public market data and private user information should not automatically share the same access permissions.</p>
<h2>3. Proposed Database Architecture</h2>
<p>The final database technology should be selected according to the project's operational requirements.</p>
<p>A relational database such as PostgreSQL is a strong candidate because the platform contains interconnected records that benefit from structured relationships and transactional integrity.</p>
<p>Time-series extensions may be considered if historical market-data volume justifies them.</p>
<p>A possible logical architecture is:</p>
<pre><code class="language-text">                 DATA PROVIDERS
                       |
                       v
              RAW DATA STORAGE
                       |
                       v
              NORMALIZED DATA
                       |
                       v
               QUALITY RECORDS
                       |
                       v
              FEATURE STORAGE
                       |
            +----------+----------+
            |                     |
            v                     v
       FORECAST RECORDS      EVIDENCE RECORDS
            |                     |
            +----------+----------+
                       |
                       v
                DECISION RECORDS
                       |
                       v
                 RISK RECORDS
                       |
                       v
                OUTCOME RECORDS
                       |
                       v
               VALIDATION REPORTS
</code></pre>
<p>This is a conceptual data architecture, not a representation of a verified existing database schema.</p>
<h2>4. Core Database Entities</h2>
<p>The following entities describe the proposed logical data model.</p>
<h3>4.1 Market observations</h3>
<p>Stores normalized market candles and other price observations.</p>
<p>Suggested table: <code>market_candles</code></p>

Field | Type | Purpose
-- | -- | --
id | UUID or BIGINT | Unique record identifier
instrument | VARCHAR | Example: EUR/USD
timeframe | VARCHAR | M15, H1, H4, D1
timestamp | TIMESTAMPTZ | Candle observation time
open | NUMERIC | Opening price
high | NUMERIC | Highest price
low | NUMERIC | Lowest price
close | NUMERIC | Closing price
volume | NUMERIC, nullable | Volume if available
provider | VARCHAR | Actual data source
retrieved_at | TIMESTAMPTZ | Retrieval time
data_version | INTEGER | Observation version


<p>A uniqueness strategy should prevent accidental duplicate candle records while still allowing corrected observations to be preserved.</p>
<p>For example, a natural identity may include instrument, timeframe, timestamp, provider, and observation version.</p>
<h3>4.2 Provider request records</h3>
<p>Suggested table: <code>provider_requests</code></p>
<p>Stores information about external data requests.</p>
<p>Possible fields:</p>
<ul>
<li>Request ID.</li>
<li>Provider.</li>
<li>Endpoint or data category.</li>
<li>Request time.</li>
<li>Response time.</li>
<li>HTTP status.</li>
<li>Success or failure.</li>
<li>Retry count.</li>
<li>Rate-limit information.</li>
<li>Error classification.</li>
</ul>
<p>This table helps investigate provider outages, delays, and fallback behaviour.</p>
<h3>4.3 Data-quality records</h3>
<p>Suggested table: <code>data_quality_reports</code></p>
<p>Stores the quality assessment associated with a dataset.</p>
<p>Possible fields:</p>
<ul>
<li>Quality report ID.</li>
<li>Dataset identifier.</li>
<li>Assessment timestamp.</li>
<li>Timeframe.</li>
<li>Quality status.</li>
<li>Freshness result.</li>
<li>Completeness result.</li>
<li>Anomaly count.</li>
<li>Provider consistency result.</li>
<li>Warnings.</li>
<li>Analysis eligibility.</li>
</ul>
<p>The quality report should refer to the dataset it evaluated.</p>
<p>It should not be assumed that a quality report remains valid after the underlying dataset changes.</p>
<h3>4.4 Feature records</h3>
<p>Suggested table: <code>market_features</code></p>
<p>Stores calculated variables used by analytical models.</p>
<p>Examples include:</p>
<ul>
<li>RSI.</li>
<li>MACD.</li>
<li>ATR.</li>
<li>Rate of Change.</li>
<li>Moving averages.</li>
<li>Volatility measures.</li>
<li>Trend measurements.</li>
<li>Price-distance or z-score measures.</li>
</ul>
<p>Each feature record should identify:</p>
<ul>
<li>Instrument.</li>
<li>Timeframe.</li>
<li>Observation timestamp.</li>
<li>Feature name.</li>
<li>Feature value.</li>
<li>Calculation version.</li>
<li>Input dataset version.</li>
</ul>
<p>This makes it possible to investigate whether a model used an outdated or incorrectly calculated feature.</p>
<h3>4.5 Macroeconomic records</h3>
<p>Suggested table: <code>economic_observations</code></p>
<p>Stores relevant economic information.</p>
<p>Possible fields:</p>
<ul>
<li>Event or indicator ID.</li>
<li>Economic region.</li>
<li>Indicator name.</li>
<li>Observation period.</li>
<li>Scheduled release time.</li>
<li>Actual value.</li>
<li>Previous value.</li>
<li>Revised previous value.</li>
<li>Consensus estimate.</li>
<li>Publication source.</li>
<li>Publication timestamp.</li>
<li>Retrieval timestamp.</li>
<li>Revision status.</li>
</ul>
<p>Actual, previous, revised, and consensus values must remain distinguishable.</p>
<p>The system should not overwrite a previous value when an official source later revises it.</p>
<h3>4.6 News records</h3>
<p>Suggested table: <code>news_items</code></p>
<p>Possible fields:</p>
<ul>
<li>News ID.</li>
<li>Headline.</li>
<li>Source.</li>
<li>Publication time.</li>
<li>Retrieval time.</li>
<li>URL.</li>
<li>Relevant currency or region.</li>
<li>Category.</li>
<li>Processing status.</li>
<li>Duplicate-group identifier.</li>
<li>Analytical interpretation, if generated.</li>
</ul>
<p>The original source information should remain available even if the system later changes its interpretation.</p>
<h3>4.7 Forecast records</h3>
<p>Suggested table: <code>forecast_records</code></p>
<p>This is one of the most important tables in the system.</p>
<p>Every generated forecast should have a unique identifier.</p>
<p>Possible fields:</p>
<ul>
<li>Forecast ID.</li>
<li>Instrument.</li>
<li>Forecast generation time.</li>
<li>Input-data cutoff time.</li>
<li>Forecast horizon.</li>
<li>Reference price.</li>
<li>Model ID.</li>
<li>Model version.</li>
<li>Forecast status.</li>
<li>Median forecast.</li>
<li>Lower quantiles.</li>
<li>Upper quantiles.</li>
<li>Scenario probabilities.</li>
<li>Input dataset reference.</li>
<li>Calibration version.</li>
<li>Limitations.</li>
</ul>
<p>A forecast must be preserved as originally generated.</p>
<p>If a new model later produces a different forecast, that should create a new record rather than replace the old one.</p>
<h3>4.8 Model registry</h3>
<p>Suggested table: <code>model_versions</code></p>
<p>Stores information about model versions.</p>
<p>Possible fields:</p>
<ul>
<li>Model ID.</li>
<li>Model name.</li>
<li>Version.</li>
<li>Model family.</li>
<li>Configuration.</li>
<li>Training period.</li>
<li>Training dataset reference.</li>
<li>Creation timestamp.</li>
<li>Validation status.</li>
<li>Deployment status.</li>
<li>Known limitations.</li>
<li>Retirement timestamp.</li>
</ul>
<p>A model should not be considered production-ready merely because it has been trained successfully.</p>
<p>Its validation evidence must also be recorded.</p>
<h3>4.9 Evidence records</h3>
<p>Suggested table: <code>evidence_assessments</code></p>
<p>Stores the evidence considered during a forecast or decision.</p>
<p>Possible fields:</p>
<ul>
<li>Evidence assessment ID.</li>
<li>Related forecast ID.</li>
<li>Assessment timestamp.</li>
<li>Supporting evidence.</li>
<li>Contradicting evidence.</li>
<li>Neutral evidence.</li>
<li>Evidence dependencies.</li>
<li>Reliability assessments.</li>
<li>Data-quality warnings.</li>
<li>Unresolved questions.</li>
</ul>
<p>Where possible, individual evidence items should be stored separately and linked to their source records.</p>
<p>This allows the system to identify repeated or correlated evidence instead of treating every indicator as independent confirmation.</p>
<h3>4.10 Decision records</h3>
<p>Suggested table: <code>decision_records</code></p>
<p>Stores the decision framework's output.</p>
<p>Possible fields:</p>
<ul>
<li>Decision ID.</li>
<li>Related forecast ID.</li>
<li>Evidence assessment ID.</li>
<li>Decision timestamp.</li>
<li>Decision state.</li>
<li>Decision explanation.</li>
<li>Applicable thresholds.</li>
<li>Rule or framework version.</li>
<li>Warnings.</li>
<li>Abstention reason, where applicable.</li>
</ul>
<p>The decision record should preserve the framework's conclusion at that particular time.</p>
<h3>4.11 Risk assessment records</h3>
<p>Suggested table: <code>risk_assessments</code></p>
<p>Possible fields:</p>
<ul>
<li>Risk assessment ID.</li>
<li>Related decision ID, where applicable.</li>
<li>Instrument.</li>
<li>Account currency.</li>
<li>Account balance or equity basis.</li>
<li>Entry price.</li>
<li>Stop-loss price.</li>
<li>Risk percentage.</li>
<li>Monetary risk.</li>
<li>Position-size estimate.</li>
<li>Broker specification version.</li>
<li>Transaction-cost assumptions.</li>
<li>Risk warnings.</li>
<li>Assessment timestamp.</li>
</ul>
<p>Sensitive account information should have appropriate access restrictions and retention rules.</p>
<h3>4.12 Forecast outcome records</h3>
<p>Suggested table: <code>forecast_outcomes</code></p>
<p>This table stores the observations needed to evaluate forecasts after their horizons have elapsed.</p>
<p>Possible fields:</p>
<ul>
<li>Outcome ID.</li>
<li>Forecast ID.</li>
<li>Evaluation timestamp.</li>
<li>Observed reference price.</li>
<li>Observed return.</li>
<li>Forecast error.</li>
<li>Interval coverage.</li>
<li>Scenario outcome.</li>
<li>Evaluation method.</li>
<li>Data source.</li>
<li>Evaluation status.</li>
</ul>
<p>The evaluation method must be defined carefully.</p>
<p>For example, a forecast of the median price after 24 hours should be evaluated against the price at the defined 24-hour horizon, not whichever price later appears most convenient.</p>
<h2>5. Relationships Between Records</h2>
<p>The database should preserve relationships between the entities.</p>
<p>A simplified relationship model:</p>
<pre><code class="language-text">MODEL VERSION
      |
      v
FORECAST RECORD
      |
      +----------&gt; INPUT DATASET
      |
      +----------&gt; QUALITY REPORT
      |
      +----------&gt; EVIDENCE ASSESSMENT
                         |
                         v
                  DECISION RECORD
                         |
                         v
                  RISK ASSESSMENT

FORECAST RECORD
      |
      v
FORECAST OUTCOME
      |
      v
VALIDATION REPORT
</code></pre>
<p>The purpose of these relationships is traceability.</p>
<p>A forecast should not exist as an isolated number without an identifiable model and input history.</p>
<h2>6. Historical Data Integrity</h2>
<p>Historical integrity is essential for meaningful model evaluation.</p>
<h3>6.1 The look-ahead bias problem</h3>
<p>Suppose the system generates a forecast on Monday using the information available at that time.</p>
<p>On Wednesday, new economic information is released.</p>
<p>If the database later reconstructs Monday's forecast using Wednesday's information, the evaluation becomes invalid.</p>
<p>The system would be evaluating a forecast using information that was unavailable when the forecast was made.</p>
<p>This is look-ahead bias.</p>
<p>To prevent it:</p>
<ul>
<li>Preserve forecast generation timestamps.</li>
<li>Preserve input-data cutoff timestamps.</li>
<li>Preserve model versions.</li>
<li>Preserve feature-generation versions.</li>
<li>Preserve original data snapshots or immutable references.</li>
<li>Ensure evaluation processes use only information available at the relevant historical time.</li>
</ul>
<h3>6.2 Corrected market data</h3>
<p>Providers may revise historical observations.</p>
<p>The database should preserve the distinction between:</p>
<ul>
<li>Original observation.</li>
<li>Corrected observation.</li>
<li>Correction time.</li>
<li>Source of correction.</li>
</ul>
<p>The project should define whether analytical recalculations use the original or corrected dataset.</p>
<p>For historical forecast evaluation, the original information available at forecast time is especially important.</p>
<h3>6.3 Economic data revisions</h3>
<p>Economic indicators may be revised after initial publication.</p>
<p>For example, an employment or GDP figure may be released and subsequently revised.</p>
<p>The system should retain both versions and their publication timestamps.</p>
<p>Otherwise, historical macroeconomic analysis may accidentally benefit from information that traders did not possess at the time.</p>
<h2>7. Database Indexing and Performance</h2>
<p>Historical market data can grow rapidly.</p>
<p>Database design should support efficient retrieval without compromising integrity.</p>
<p>Potential indexes include:</p>
<ul>
<li>Instrument and timeframe.</li>
<li>Instrument, timeframe, and timestamp.</li>
<li>Provider and retrieval time.</li>
<li>Forecast generation time.</li>
<li>Model ID and model version.</li>
<li>Forecast horizon.</li>
<li>Evidence assessment ID.</li>
<li>Outcome evaluation time.</li>
</ul>
<p>Time-based partitioning may be considered for large historical candle and event tables.</p>
<p>Partitioning should only be introduced when justified by data volume and query performance.</p>
<p>Premature optimization can create unnecessary operational complexity.</p>
<h2>8. Retention and Archiving</h2>
<p>Not every record requires the same retention policy.</p>
<h3>High-value historical records</h3>
<p>These should generally be retained for long-term evaluation:</p>
<ul>
<li>Forecasts.</li>
<li>Model versions.</li>
<li>Validation reports.</li>
<li>Decisions.</li>
<li>Forecast outcomes.</li>
<li>Important data-quality reports.</li>
<li>Audit records.</li>
</ul>
<h3>High-volume records</h3>
<p>These may require an archiving strategy:</p>
<ul>
<li>Raw provider responses.</li>
<li>Large historical candle datasets.</li>
<li>Detailed execution logs.</li>
<li>Temporary processing records.</li>
</ul>
<p>The project should define retention periods according to storage cost, research requirements, legal obligations, and privacy requirements.</p>
<p>Important forecast and audit records should not be deleted merely to reduce storage usage.</p>
<h2>9. Database Security</h2>
<p>Security should be considered from the beginning.</p>
<p>Requirements:</p>
<ol>
<li>Use environment variables or a secret manager for database credentials.</li>
<li>Never commit credentials to GitHub.</li>
<li>Use separate credentials for development, staging, and production.</li>
<li>Apply least-privilege access.</li>
<li>Restrict administrative access.</li>
<li>Encrypt network connections.</li>
<li>Maintain secure backups.</li>
<li>Avoid exposing database connections directly to the public internet.</li>
<li>Validate database inputs.</li>
<li>Protect private account records.</li>
</ol>
<p>Database access should be granted according to the responsibilities of each application component.</p>
<p>The frontend should not receive unrestricted database access simply because it needs to display market information.</p>
<h2>10. Backups and Disaster Recovery</h2>
<p>A reliable database requires a recovery strategy.</p>
<h3>10.1 Backups</h3>
<p>The system should define:</p>
<ul>
<li>Backup frequency.</li>
<li>Backup retention.</li>
<li>Backup encryption.</li>
<li>Backup storage location.</li>
<li>Backup verification.</li>
<li>Recovery procedures.</li>
</ul>
<h3>10.2 Recovery testing</h3>
<p>A backup that has never been restored is not proven to be useful.</p>
<p>The project should periodically test whether it can restore:</p>
<ul>
<li>Market observations.</li>
<li>Forecast history.</li>
<li>Model registry.</li>
<li>Validation records.</li>
<li>Important audit information.</li>
</ul>
<h3>10.3 Recovery objectives</h3>
<p>Define:</p>
<p><strong>Recovery Point Objective (RPO):</strong> How much recent data can the project tolerate losing?</p>
<p><strong>Recovery Time Objective (RTO):</strong> How long can the service remain unavailable before restoration?</p>
<p>The appropriate values depend on the project's stage and operational requirements.</p>
<h2>11. Data Migration and Schema Versioning</h2>
<p>Database changes should be controlled.</p>
<p>A schema migration may involve:</p>
<ul>
<li>Adding a new table.</li>
<li>Adding a column.</li>
<li>Changing a data type.</li>
<li>Introducing a new relationship.</li>
<li>Creating an index.</li>
<li>Changing a constraint.</li>
</ul>
<p>Use version-controlled migration scripts where appropriate.</p>
<p>Each migration should:</p>
<ol>
<li>Have a clear purpose.</li>
<li>Be tested before production.</li>
<li>Preserve existing records.</li>
<li>Include rollback considerations.</li>
<li>Be documented.</li>
<li>Avoid destructive changes without explicit review.</li>
</ol>
<p>Application code and database schema must remain compatible.</p>
<p>A deployment should not unexpectedly break an older running application because a database field was removed or renamed.</p>
<h2>12. Historical Performance and Research Integrity</h2>
<p>The database is also the foundation of the project's scientific credibility.</p>
<p>It should allow the team to investigate questions such as:</p>
<ul>
<li>Did the forecast outperform a simple baseline?</li>
<li>Were prediction intervals properly calibrated?</li>
<li>Did the model perform differently in high-volatility conditions?</li>
<li>Did performance deteriorate after a particular model update?</li>
<li>Were forecast errors concentrated around economic releases?</li>
<li>Did the system abstain when evidence was genuinely weak?</li>
<li>Did a new model improve performance out of sample?</li>
</ul>
<p>Historical data should support independent analysis rather than merely confirm the model's existing assumptions.</p>
<p>The project should preserve unsuccessful forecasts and poor-performing model versions.</p>
<p>Deleting failures would create a misleading picture of model performance.</p>
<h2>13. Proposed Database Technology and Implementation Roadmap</h2>
<h3>Stage 1 — Define the logical schema</h3>
<ul>
<li>Identify core entities.</li>
<li>Define relationships.</li>
<li>Establish primary keys.</li>
<li>Define timestamp standards.</li>
<li>Define uniqueness constraints.</li>
<li>Define data-retention requirements.</li>
</ul>
<h3>Stage 2 — Establish persistent storage</h3>
<ul>
<li>Select the database engine.</li>
<li>Configure development and staging environments.</li>
<li>Secure credentials.</li>
<li>Create initial migrations.</li>
<li>Test database connectivity.</li>
</ul>
<h3>Stage 3 — Store core market and quality records</h3>
<ul>
<li>Market candles.</li>
<li>Provider request history.</li>
<li>Data-quality reports.</li>
<li>Feature records.</li>
</ul>
<h3>Stage 4 — Store analytical history</h3>
<ul>
<li>Model registry.</li>
<li>Forecast records.</li>
<li>Evidence assessments.</li>
<li>Decision records.</li>
<li>Risk assessments.</li>
</ul>
<h3>Stage 5 — Build evaluation history</h3>
<ul>
<li>Forecast outcomes.</li>
<li>Calibration records.</li>
<li>Backtest reports.</li>
<li>Walk-forward results.</li>
<li>Model performance history.</li>
</ul>
<h3>Stage 6 — Production hardening</h3>
<ul>
<li>Backups.</li>
<li>Recovery testing.</li>
<li>Indexing.</li>
<li>Monitoring.</li>
<li>Retention policies.</li>
<li>Access controls.</li>
<li>Migration testing.</li>
</ul>
<h2>14. Critical Database Design Questions</h2>
<p>Before production, the project should be able to answer:</p>
<ol>
<li>Can every forecast be traced to its exact model version?</li>
<li>Can every forecast be traced to the data available when it was generated?</li>
<li>Can corrected historical data be distinguished from original observations?</li>
<li>Are economic-data revisions preserved?</li>
<li>Can failed forecasts be evaluated without deleting or rewriting them?</li>
<li>Can the database prevent duplicate candle records?</li>
<li>Can model updates be compared against previous versions?</li>
<li>Can historical performance be reconstructed independently?</li>
<li>Can a database failure be recovered from verified backups?</li>
<li>Can private information be protected without compromising public analytical functionality?</li>
</ol>
<h2>15. Definition of Success</h2>
<p>The database architecture should be considered successful when:</p>
<ul>
<li>Market observations are stored consistently.</li>
<li>Provider provenance is preserved.</li>
<li>Data-quality assessments are traceable.</li>
<li>Derived features identify their calculation versions.</li>
<li>Forecasts are immutable historical records.</li>
<li>Model versions can be reconstructed.</li>
<li>Decisions retain their original reasoning.</li>
<li>Outcomes can be linked to the forecasts they evaluate.</li>
<li>Data corrections do not silently rewrite historical truth.</li>
<li>Backups can be restored successfully.</li>
<li>Access is appropriately controlled.</li>
</ul>
<h2>16. Final Engineering Principle</h2>
<p>A forecasting platform cannot honestly evaluate its intelligence if it cannot remember what it predicted.</p>
<p>It cannot explain its mistakes if it cannot reconstruct the information it used.</p>
<p>It cannot demonstrate improvement if unsuccessful forecasts disappear from its history.</p>
<p>The database must therefore be designed not merely as storage, but as the foundation of accountability, reproducibility, and continuous scientific evaluation.</p>
<p><strong>The system should remember its mistakes as carefully as it remembers its successes.</strong></p>
