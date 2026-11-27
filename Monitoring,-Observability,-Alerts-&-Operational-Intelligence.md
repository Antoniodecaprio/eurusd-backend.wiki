<h1>18. Monitoring, Observability, Alerts &amp; Operational Intelligence</h1>
<h2>18.1 Purpose</h2>
<p>The EUR/USD Distribution Forecaster must do more than generate forecasts. It must continuously reveal whether its services, data sources, mathematical models, and decision processes are operating correctly.</p>
<p>A system can appear online while producing unreliable outputs.</p>
<p>For example:</p>
<ul>
<li>The API may respond successfully while market data is stale.</li>
<li>A provider may be returning incomplete candles.</li>
<li>A forecasting model may be producing unusually narrow distributions.</li>
<li>A background job may have stopped running.</li>
<li>The frontend may be displaying an outdated forecast.</li>
<li>A database write may have failed without an obvious user-facing error.</li>
</ul>
<p>Monitoring and observability help identify these problems before they undermine the usefulness of the application.</p>
<p>This page defines how the platform should observe its own behaviour, detect abnormal conditions, communicate failures, and support operational decisions.</p>
<p><strong>Important:</strong> This is the intended operational framework. Documenting a monitoring requirement does not prove that the corresponding monitoring mechanism is already active.</p>
<hr />
<h2>18.2 Monitoring Versus Observability</h2>
<p>These concepts are related but different.</p>
<h3>Monitoring</h3>
<p>Monitoring tracks known conditions and alerts when they cross defined thresholds.</p>
<p>Examples:</p>
<ul>
<li>API availability.</li>
<li>Response time.</li>
<li>Provider failure rate.</li>
<li>Data freshness.</li>
<li>Database connectivity.</li>
<li>Forecast-generation failures.</li>
</ul>
<p>Monitoring answers:</p>
<p><strong>Is the system operating within its expected conditions?</strong></p>
<h3>Observability</h3>
<p>Observability helps investigate why the system is behaving in a particular way.</p>
<p>It uses information such as:</p>
<ul>
<li>Logs.</li>
<li>Metrics.</li>
<li>Traces.</li>
<li>Data-quality reports.</li>
<li>Model execution records.</li>
<li>Forecast lineage.</li>
<li>Error details.</li>
</ul>
<p>Observability answers:</p>
<p><strong>Why is the system behaving this way?</strong></p>
<p>The platform needs both.</p>
<p>A monitoring alert may identify a failed forecast job. Observability should help determine whether the cause was insufficient data, a provider timeout, an invalid model parameter, or a database failure.</p>
<hr />
<h2>18.3 Operational Monitoring Architecture</h2>
<p>Monitoring should cover the entire forecasting pipeline.</p>
<p>The principal layers are:</p>
<ol>
<li>Infrastructure monitoring.</li>
<li>API monitoring.</li>
<li>Market-data monitoring.</li>
<li>Data-quality monitoring.</li>
<li>Quantitative-model monitoring.</li>
<li>Evidence and decision monitoring.</li>
<li>Database monitoring.</li>
<li>Background-job monitoring.</li>
<li>Frontend monitoring.</li>
<li>Security monitoring.</li>
</ol>
<p>These layers should be connected through a common operational view.</p>
<p>A useful operational architecture is:</p>
<p><escape>DATA PROVIDERS → DATA PIPELINE → QUALITY ENGINE → FEATURES → FORECAST ENGINE → EVIDENCE ENGINE → API → FRONTEND</escape></p>
<p>Each component should report its operational state and relevant errors.</p>
<hr />
<h2>18.4 Infrastructure Monitoring</h2>
<p>Infrastructure monitoring examines whether the hosting environment has sufficient resources and remains available.</p>
<p>Potential metrics include:</p>
<ul>
<li>CPU utilization.</li>
<li>Memory utilization.</li>
<li>Disk usage.</li>
<li>Network activity.</li>
<li>Process availability.</li>
<li>Application restarts.</li>
<li>Service uptime.</li>
<li>Deployment status.</li>
</ul>
<h3>Why this matters</h3>
<p>A forecasting calculation may become slower as the application handles more historical observations or more simultaneous requests.</p>
<p>Without infrastructure monitoring, performance deterioration may be incorrectly attributed to the forecasting model.</p>
<p>The application should distinguish infrastructure problems from mathematical or data-related problems.</p>
<h3>Monitoring requirements</h3>
<ul>
<li>[ ] Monitor application availability.</li>
<li>[ ] Track unexpected restarts.</li>
<li>[ ] Monitor memory consumption.</li>
<li>[ ] Monitor CPU usage.</li>
<li>[ ] Record deployment failures.</li>
<li>[ ] Identify resource exhaustion.</li>
</ul>
<hr />
<h2>18.5 API Monitoring</h2>
<p>The FastAPI backend should expose enough operational information to identify service problems.</p>
<h3>Important API metrics</h3>

Metric | What it measures
-- | --
Request count | Number of incoming requests
Response time | Time taken to process requests
Error rate | Percentage of failed requests
Status-code distribution | Types of HTTP responses
Request rate | Requests per unit of time
Timeout rate | Requests exceeding allowed processing time
Endpoint availability | Whether required endpoints respond


<h3>Alert examples</h3>
<p><strong>Critical — Data integrity failure</strong></p>
<p>The market-data quality engine detected invalid candle values. Forecast generation for the affected timeframe has been blocked.</p>
<p><strong>High — Provider outage</strong></p>
<p>Both configured market-data sources are unavailable. Current market-data requests cannot be fulfilled.</p>
<p><strong>Medium — Forecast degradation</strong></p>
<p>Recent forecast calibration has deteriorated compared with the established reference period. Model review is recommended.</p>
<p><strong>Low — Background job delay</strong></p>
<p>The scheduled macroeconomic data refresh did not complete within its expected window.</p>
<p>These are illustrative messages, not reports of current system events.</p>
<hr />
<h2>18.13 Alert Fatigue and Notification Control</h2>
<p>Too many alerts can make important warnings easier to miss.</p>
<p>The platform should avoid sending repeated notifications for the same unresolved problem.</p>
<p>Useful controls include:</p>
<ul>
<li>Alert grouping.</li>
<li>Deduplication.</li>
<li>Severity-based routing.</li>
<li>Cooldown periods.</li>
<li>Escalation for unresolved critical issues.</li>
<li>Recovery notifications.</li>
<li>Alert acknowledgement.</li>
</ul>
<p>A recovery notification should identify which problem has been resolved.</p>
<p>For example:</p>
<p>&quot;Primary market-data provider connectivity has recovered. Data-quality checks are now passing.&quot;</p>
<p>A provider connection recovering does not automatically prove that all previously affected forecasts are valid. Those forecasts may still require review.</p>
<hr />
<h2>18.14 Operational Dashboard</h2>
<p>The platform should eventually include an operational dashboard separate from the ordinary trading and forecasting interface.</p>
<p>The operational dashboard should provide a consolidated view of system health.</p>
<h3>Suggested sections</h3>
<p><strong>1. Overall system status</strong></p>
<ul>
<li>API availability.</li>
<li>Backend version.</li>
<li>Deployment status.</li>
<li>Critical active alerts.</li>
</ul>
<p><strong>2. Market-data status</strong></p>
<ul>
<li>Provider connectivity.</li>
<li>Latest observation timestamps.</li>
<li>Timeframe freshness.</li>
<li>Data-quality classifications.</li>
</ul>
<p><strong>3. Forecast engine status</strong></p>
<ul>
<li>Latest successful forecast.</li>
<li>Model version.</li>
<li>Execution duration.</li>
<li>Forecast failures.</li>
<li>Distribution validity.</li>
</ul>
<p><strong>4. Evidence and decision status</strong></p>
<ul>
<li>Evidence availability.</li>
<li>Contradiction indicators.</li>
<li>Decision-state distribution.</li>
<li>Recent abstentions.</li>
</ul>
<p><strong>5. Database status</strong></p>
<ul>
<li>Connectivity.</li>
<li>Storage.</li>
<li>Recent write failures.</li>
<li>Backup status.</li>
</ul>
<p><strong>6. Background jobs</strong></p>
<ul>
<li>Last successful execution.</li>
<li>Pending jobs.</li>
<li>Failed jobs.</li>
<li>Retry activity.</li>
</ul>
<p><strong>7. Historical performance</strong></p>
<ul>
<li>Forecast validation metrics.</li>
<li>Calibration trends.</li>
<li>Model drift indicators.</li>
</ul>
<h3>Operational versus analytical dashboards</h3>
<p>The ordinary user dashboard answers:</p>
<p>&quot;What does the forecasting system currently estimate about EUR/USD?&quot;</p>
<p>The operational dashboard answers:</p>
<p>&quot;Can the system be trusted to produce and deliver that estimate under its current operating conditions?&quot;</p>
<p>These should not be confused.</p>
<hr />
<h2>18.15 Logging and Distributed Tracing</h2>
<p>Logs should provide a chronological record of application behaviour.</p>
<p>For a complex request, distributed tracing can help follow its progress through multiple services.</p>
<h3>Correlation identifiers</h3>
<p>Each important request or processing operation should receive a traceable identifier.</p>
<p>This allows related events to be connected across:</p>
<ul>
<li>API requests.</li>
<li>Provider calls.</li>
<li>Data-quality checks.</li>
<li>Feature calculations.</li>
<li>Model execution.</li>
<li>Database writes.</li>
<li>Forecast responses.</li>
</ul>
<h3>Structured logging</h3>
<p>Where practical, logs should use structured fields rather than inconsistent free-text messages.</p>
<p>Suggested fields include:</p>
<ul>
<li>Timestamp.</li>
<li>Log level.</li>
<li>Service name.</li>
<li>Component.</li>
<li>Request ID.</li>
<li>Job ID.</li>
<li>Model version.</li>
<li>Event category.</li>
<li>Error category.</li>
<li>Execution duration.</li>
</ul>
<p>Logs must follow the privacy and secrets-management requirements defined in Page 15.</p>
<p>Never log API keys, passwords, or authentication tokens.</p>
<hr />
<h2>18.16 Operational Reliability and Service Objectives</h2>
<p>The platform should eventually define measurable reliability objectives.</p>
<p>Examples include:</p>
<ul>
<li>Service availability.</li>
<li>API response-time targets.</li>
<li>Data freshness targets.</li>
<li>Forecast-generation completion targets.</li>
<li>Background-job success rates.</li>
<li>Recovery times.</li>
</ul>
<p>These targets should be based on actual requirements and measured system behaviour.</p>
<p>Do not invent an availability percentage and present it as an achieved service level.</p>
<h3>Service Level Indicator (SLI)</h3>
<p>An SLI is a measured indicator of service behaviour.</p>
<p>Example: Percentage of valid API requests completed successfully.</p>
<h3>Service Level Objective (SLO)</h3>
<p>An SLO is a target for an SLI.</p>
<p>Example: A defined percentage of valid requests should complete successfully within an agreed period.</p>
<h3>Service Level Agreement (SLA)</h3>
<p>An SLA is a formal service commitment, generally involving an agreement with users or customers.</p>
<p>An internal project target is not automatically an SLA.</p>
<hr />
<h2>18.17 Monitoring Failure Modes</h2>
<p>Monitoring itself can fail.</p>
<p>Possible problems include:</p>
<ul>
<li>Monitoring service unavailable.</li>
<li>Incorrect thresholds.</li>
<li>Missing telemetry.</li>
<li>Alerts not delivered.</li>
<li>Duplicate notifications.</li>
<li>Incorrect system clocks.</li>
<li>Monitoring data becoming stale.</li>
<li>Monitoring overhead affecting application performance.</li>
</ul>
<p>The system should avoid relying on one monitoring mechanism for every critical condition.</p>
<p>Critical monitoring processes should themselves be periodically checked.</p>
<hr />
<h2>18.18 Operational Intelligence Roadmap</h2>
<h3>Phase 1: Basic visibility</h3>
<ul>
<li>[ ] Monitor API availability.</li>
<li>[ ] Record application errors.</li>
<li>[ ] Track provider requests.</li>
<li>[ ] Record data freshness.</li>
<li>[ ] Track forecast execution status.</li>
<li>[ ] Record deployment versions.</li>
</ul>
<h3>Phase 2: Pipeline monitoring</h3>
<ul>
<li>[ ] Monitor data-quality classifications.</li>
<li>[ ] Monitor background-job execution.</li>
<li>[ ] Track database failures.</li>
<li>[ ] Monitor model execution duration.</li>
<li>[ ] Track invalid forecast outputs.</li>
<li>[ ] Introduce request correlation identifiers.</li>
</ul>
<h3>Phase 3: Alerts and operational dashboard</h3>
<ul>
<li>[ ] Define alert severity levels.</li>
<li>[ ] Implement alert deduplication.</li>
<li>[ ] Establish critical notifications.</li>
<li>[ ] Build an operational dashboard.</li>
<li>[ ] Add recovery notifications.</li>
<li>[ ] Document incident response procedures.</li>
</ul>
<h3>Phase 4: Advanced monitoring</h3>
<ul>
<li>[ ] Monitor statistical forecast performance.</li>
<li>[ ] Track model drift.</li>
<li>[ ] Monitor probability calibration.</li>
<li>[ ] Define reliability objectives.</li>
<li>[ ] Establish trend-based anomaly detection.</li>
<li>[ ] Evaluate monitoring effectiveness periodically.</li>
</ul>
<hr />
<h2>18.19 Final Operational Principle</h2>
<p>A reliable forecasting platform must understand its own operating condition.</p>
<p>It should know whether its data is fresh, whether its providers are functioning, whether its calculations are valid, whether its forecasts are being generated correctly, and whether its services are available.</p>
<p>It must also communicate when those conditions are not satisfied.</p>
<p><strong>The platform should never confuse being online with being reliable.</strong></p>
<p>A successful HTTP response is only one part of operational health. Trust requires visibility into the entire process that produced the result.</p>
