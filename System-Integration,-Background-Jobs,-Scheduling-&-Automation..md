System Integration, Background Jobs, Scheduling & Automation

1. Purpose

The EUR/USD Distribution Forecaster is intended to operate as an integrated financial intelligence system.

Its components must work together in a controlled sequence, with each component receiving the information it needs and returning outputs that can be evaluated by the next component.

The purpose of system integration is to ensure that:

- Market data is retrieved reliably.
- Data quality is assessed before analysis.
- Analytical modules use consistent inputs.
- Forecasts are generated only when their requirements are satisfied.
- Evidence is evaluated before a directional conclusion is produced.
- Risk constraints remain independent of forecast direction.
- Historical outputs can be audited.
- Failures are detected rather than hidden.
- Automated processes do not create uncontrolled trading activity.

This page defines the proposed operational architecture. It does not claim that every background job, scheduler, or integration described here has already been implemented.

2. The End-to-End Processing Pipeline

The platform should follow a controlled processing sequence.

                    MARKET DATA PROVIDERS
                            |
                            v
                    DATA ACQUISITION
                            |
                            v
                    DATA NORMALIZATION
                            |
                            v
                    DATA QUALITY CHECKS
                            |
                            v
                    FEATURE GENERATION
                            |
              +-------------+-------------+
              |                           |
              v                           v
       TECHNICAL ANALYSIS          MACRO & NEWS DATA
              |                           |
              +-------------+-------------+
                            |
                            v
                    MARKET REGIME
                      ASSESSMENT
                            |
                            v
                    QUANTITATIVE
                    FORECASTING
                            |
                            v
                    EVIDENCE ENGINE
                            |
                            v
                    DECISION FRAMEWORK
                            |
                            v
                     RISK EVALUATION
                            |
                            v
                    API RESPONSE
                            |
                            v
                    FRONTEND DASHBOARD
                            |
                            v
                    HISTORICAL AUDIT

This is a conceptual architecture. Some modules may operate independently or in parallel, provided their inputs, timestamps, dependencies, and failure conditions are properly controlled.

Important principle

A downstream module must not assume that an upstream module succeeded merely because it received a response.

For example, the forecasting engine must not generate an ordinary forecast from market data that has failed critical quality checks.

3. Component Integration Responsibilities

Component| Responsibility| Output
Data acquisition| Retrieve external observations| Raw market data
Normalization| Standardize provider responses| Normalized datasets
Data quality| Evaluate integrity and freshness| Quality assessment
Feature generation| Calculate analytical variables| Feature dataset
Technical analysis| Evaluate price behaviour| Technical evidence
Macro and news| Interpret economic information| Fundamental evidence
Regime assessment| Classify market conditions| Regime information
Forecasting| Estimate future distributions| Forecast output
Evidence engine| Evaluate evidence quality and conflicts| Evidence assessment
Decision framework| Determine justified decision state| BUY, SELL, HOLD, WAIT, or ABSTAIN
Risk engine| Evaluate proposed exposure| Risk assessment
API| Coordinate and expose outputs| Structured responses
Frontend| Present results| User-facing intelligence
Audit system| Preserve historical outputs| Evaluation records

Every module should have a clearly documented input and output contract.

4. Dependency Management

Not every component needs to run at the same frequency.

Some data changes frequently, while other information changes only when an economic event occurs or a scheduled report is released.

The platform should therefore use dependency-aware scheduling.

4.1 High-frequency processes

Examples:

- Market-price retrieval.
- Candle updates.
- Data-freshness checks.
- Short-term technical features.
- Market-status updates.

These processes may operate more frequently during active market hours.

4.2 Medium-frequency processes

Examples:

- H1 and H4 analysis.
- Market-regime reassessment.
- Forecast recalculation.
- Evidence aggregation.

These should run when their required inputs have materially changed or at a defined schedule.

4.3 Low-frequency processes

Examples:

- D1 analysis.
- Long-horizon model evaluation.
- Historical performance reports.
- Model calibration.
- Data-quality trend analysis.

These should not be unnecessarily repeated after every short-term price update.

4.4 Event-driven processes

Some processes should run when an event occurs rather than according to a fixed timer.

Examples:

- New economic release becomes available.
- Primary data provider fails.
- Fallback provider is activated.
- A model validation test fails.
- A deployment changes the model version.
- A critical data-quality warning appears.

Event-driven execution can reduce unnecessary computation and improve responsiveness.

5. Background Job Architecture

Background jobs allow computationally intensive or time-consuming tasks to run independently of a user's immediate API request.

Potential background jobs include:

Job| Purpose| Proposed priority
Market-data refresh| Retrieve new observations| High
Data-quality assessment| Validate retrieved data| High
Feature calculation| Generate analytical inputs| Medium
Forecast generation| Calculate distributions| Medium
News processing| Process new economic information| Medium
Historical evaluation| Evaluate past forecasts| Low
Model monitoring| Detect deterioration| Medium
Reporting| Generate summaries| Low

The priority should reflect the consequence of failure, not simply how frequently the job runs.

5.1 Synchronous versus asynchronous work

Use synchronous API processing when the task is fast and directly required for the response.

Use background execution when the task is expensive, long-running, or independent of the immediate request.

For example:

- Retrieving a cached market snapshot may be synchronous.
- Running a large historical backtest should normally be asynchronous.
- Training a statistical model should not block a normal dashboard request.

5.2 Job lifecycle

Each background job should have a defined lifecycle:

1. Scheduled or triggered.
2. Queued.
3. Started.
4. Running.
5. Completed.
6. Failed.
7. Retried, if permitted.
8. Abandoned or escalated after retry limits.

The system should preserve job status and failure details.

A job that silently disappears should be treated as an operational defect.

6. Scheduling Strategy

Scheduling must reflect the behaviour of the EUR/USD market and the limitations of external providers.

6.1 Market-aware scheduling

EUR/USD trades across major global financial sessions, but liquidity, volatility, and spreads vary.

The system should account for:

- Asian trading hours.
- London trading hours.
- New York trading hours.
- London–New York overlap.
- Weekends.
- Public holidays.
- Provider maintenance.
- Major economic announcements.

The scheduler should not assume that every calendar hour contains a valid new candle.

6.2 Timezone standard

All internal scheduling should use an explicitly defined timezone convention.

Recommended:

- Store canonical timestamps in UTC.
- Use "Africa/Kampala" for user-facing schedules and event displays.
- Record the timezone of externally sourced economic events.
- Convert event times explicitly rather than relying on device-local assumptions.

Kampala operates at UTC+03:00.

6.3 Avoid unnecessary polling

Repeatedly requesting unchanged data wastes provider quota and may cause rate-limit problems.

Scheduling should consider:

- Expected candle completion.
- Cache expiration.
- Provider update frequency.
- Existing request activity.
- Rate-limit status.
- Market closures.

A refresh should not be triggered merely because a timer has elapsed if the provider cannot yet have new information.

7. Data Freshness and Dependency Propagation

Data freshness is not only a market-data issue.

A forecast can become stale even when the forecast endpoint itself continues responding successfully.

For example:

1. The provider stops updating prices.
2. The backend continues serving cached data.
3. The technical analysis remains unchanged.
4. The forecasting engine continues returning an old distribution.
5. The frontend displays a recent response time.

This can create the false impression that the forecast reflects current market conditions.

To prevent this, each analytical output should retain the timestamp of the data on which it depends.

Proposed metadata

{
  "generated_at": "2026-11-27T09:30:00Z",
  "input_data_latest_at": "2026-11-27T09:00:00Z",
  "data_quality_status": "ACCEPTABLE_WITH_WARNINGS",
  "model_version": "example-model-version",
  "is_stale": false
}

This is an illustrative structure.

The frontend should be able to distinguish:

- Time the result was generated.
- Time of the latest underlying observation.
- Time the source data was retrieved.
- Time the model last changed.

These are different timestamps and should not be confused.

8. Failure Handling and Recovery

A robust platform must expect failures.

External providers can become unavailable. Network requests can time out. Rate limits can be reached. Data may arrive incomplete or in an unexpected format.

The system should be designed to fail safely.

8.1 Primary provider failure

When the primary market-data provider fails:

1. Record the failure.
2. Determine whether a fallback provider is available.
3. Retrieve fallback data if permitted.
4. Validate the fallback response.
5. Identify the actual source used.
6. Mark the response as fallback-derived.
7. Inform downstream analytical modules of the source change.

Fallback data must pass the same critical quality checks as primary data.

8.2 Both providers unavailable

If no provider supplies usable data:

- Do not invent prices.
- Do not silently reuse stale data as fresh.
- Mark affected analysis as unavailable or degraded.
- Prevent dependent forecasts from being treated as current.
- Preserve the failure details for investigation.

8.3 Rate-limit handling

When a provider returns a rate-limit response:

- Respect its retry instructions where provided.
- Apply a cooldown.
- Avoid aggressive repeated requests.
- Use an eligible cached response when appropriate.
- Identify cached data as cached.
- Record the rate-limit event.

The previously documented v6 cooldown was 120 seconds. Its current implementation should be verified before relying on that value.

8.4 Retry strategy

Retries should be limited and controlled.

A proposed strategy is exponential backoff:

- First retry after a short delay.
- Subsequent retries after progressively longer delays.
- Stop after a defined maximum.
- Record the final failure.

Retries should include jitter where appropriate to prevent many jobs from retrying simultaneously.

Not every failure should be retried. Invalid input, authentication failures, and structurally invalid responses may require different handling.

9. Preventing Duplicate and Conflicting Jobs

Automated systems can accidentally run the same task multiple times.

For example, two scheduler instances may request the same hourly candle simultaneously.

This can produce:

- Duplicate database records.
- Unnecessary provider requests.
- Conflicting forecast outputs.
- Excessive API load.
- Incorrect historical evaluation.

9.1 Idempotency

A job should ideally produce the same final state when executed repeatedly with identical inputs.

Use stable identifiers for jobs and records.

A possible job identity could combine:

- Instrument.
- Timeframe.
- Data window.
- Model version.
- Job type.

9.2 Concurrency control

The system should prevent multiple instances from modifying the same resource in incompatible ways.

Possible controls include:

- Distributed locks.
- Database uniqueness constraints.
- Job queues.
- Atomic updates.
- Single-writer rules for selected processes.

The appropriate method depends on the final deployment architecture.

9.3 Duplicate detection

The system should identify repeated requests and avoid unnecessary recalculation where the inputs have not changed.

However, cached calculations should be invalidated when relevant inputs, model versions, or analytical configurations change.

10. Forecast and Model Scheduling

Forecast generation should be triggered by meaningful input changes and defined scheduling rules.

It should not automatically produce a new forecast simply because a user refreshes the dashboard.

10.1 Forecast triggers

Possible triggers include:

- A completed new candle.
- A material change in market regime.
- A significant new macroeconomic observation.
- A scheduled forecast interval.
- A model configuration change.

10.2 Model-version control

Every forecast should identify the model version that generated it.

When a model is updated:

- Preserve previous model versions.
- Record the reason for the update.
- Run validation before deployment.
- Compare new and previous performance.
- Preserve historical forecast records.
- Provide a rollback mechanism where feasible.

A new model should not automatically replace an existing model merely because it produces more confident outputs.

10.3 Calibration scheduling

Calibration should be performed using a documented historical process.

It must not use future observations that would not have been available at the original forecast time.

Calibration results should be versioned and linked to the relevant model.

11. News and Economic Event Automation

Macroeconomic information requires a different scheduling strategy from price candles.

The system should monitor relevant economic events and process new information when it becomes available.

Proposed workflow

1. Retrieve the economic calendar.
2. Normalize event names and timestamps.
3. Store scheduled event information.
4. Monitor for newly released actual values.
5. Compare actual values with expectations where available.
6. Evaluate the economic context.
7. Update the evidence engine.
8. Identify whether existing forecasts require reassessment.

Important safeguards

- Do not treat every headline as new economic evidence.
- Avoid processing duplicate news items as independent confirmation.
- Preserve the original publication time.
- Distinguish scheduled events from unscheduled breaking news.
- Identify the source.
- Record whether information is preliminary or revised.
- Avoid claiming a causal market impact without supporting evidence.

A scheduled economic release may be important even if the actual value is close to consensus. Market expectations and positioning can affect the response.

12. Automation Must Not Become Autonomous Trading

The platform's automation should focus on information retrieval, analysis, validation, monitoring, and user notification.

It must not silently evolve into an autonomous trading system.

Unless a separate, explicitly authorized and rigorously controlled execution system is developed, the application should not:

- Place trades.
- Modify open positions.
- Increase position sizes.
- Remove stop-loss orders.
- Override user risk limits.
- Execute trades based on a forecast alone.

The default architecture should remain decision-support oriented.

A user should retain control over any real-money trading activity.

13. Notifications and Alerts

Notifications should communicate meaningful developments rather than generate constant noise.

Proposed alert categories

Alert| Example
Data alert| Market data is stale
Provider alert| Primary provider unavailable
Quality alert| Data failed validation
Forecast alert| Forecast distribution materially changed
Model alert| Validation performance deteriorated
Event alert| Major economic announcement approaching
Risk alert| Proposed exposure exceeds configured limit
Service alert| A critical backend component is unavailable

Alert design principles

Every alert should include:

- What happened.
- When it happened.
- Which component is affected.
- Why it matters.
- Whether user action is required.
- Whether the issue has been resolved.

Avoid notifications that merely say "BUY NOW" or "SELL NOW" without meaningful context.

The purpose is to improve awareness, not to create urgency.

14. Monitoring and Operational Metrics

The system should monitor both technical reliability and analytical reliability.

14.1 Technical metrics

- API response time.
- API error rate.
- Provider success rate.
- Provider latency.
- Cache hit rate.
- Background job failure rate.
- Job execution time.
- Retry count.
- Queue length.
- Database availability.

14.2 Data metrics

- Data freshness.
- Missing observations.
- Duplicate candles.
- Invalid OHLC records.
- Provider disagreement.
- Fallback frequency.
- Quality-status distribution.

14.3 Model metrics

- Forecast generation failures.
- Forecast calibration.
- Prediction interval coverage.
- Forecast errors.
- Performance by horizon.
- Performance by market regime.
- Model drift indicators.

14.4 Operational dashboards

The operations dashboard should make it possible to identify whether a problem originates from:

- External providers.
- Network connectivity.
- Data normalization.
- Quality checks.
- Analytical modules.
- Model execution.
- API infrastructure.
- Frontend integration.

A system that only reports whether the API is online is insufficient.

15. Auditability and Reproducibility

Important analytical outputs should be reproducible where possible.

For each forecast or decision, preserve:

- Generation timestamp.
- Input data identifiers or snapshots.
- Input data timestamps.
- Provider provenance.
- Quality assessment.
- Feature-set version.
- Model version.
- Model configuration.
- Forecast output.
- Evidence assessment.
- Decision state.
- Risk assumptions, if evaluated.

This allows the project to investigate what the system knew at the time a conclusion was produced.

Historical records must not be silently overwritten when new data arrives.

If a previous candle is corrected by a provider, the system should preserve enough information to distinguish the original observation from the corrected one.

16. Security and Reliability of Automated Jobs

Background processes often have access to external services and internal data.

They must follow the same security principles as the API.

Requirements include:

- Provider credentials stored securely.
- Restricted job permissions.
- No secrets in logs.
- Validated external responses.
- Network timeouts.
- Maximum execution time.
- Controlled retry limits.
- Protection against duplicate execution.
- Monitoring of failed jobs.
- Safe shutdown behaviour.

A failed background job should not leave the system in a state that appears successful.

17. Proposed Implementation Roadmap

Stage 1 — Establish reliable integration

- Document module dependencies.
- Confirm existing API-to-module communication.
- Standardize data contracts.
- Add request and processing identifiers.
- Verify error propagation.

Stage 2 — Implement controlled scheduling

- Define market-data refresh intervals.
- Add market-aware scheduling.
- Respect provider limits.
- Prevent duplicate jobs.
- Record job execution history.

Stage 3 — Implement dependency-aware processing

- Run quality checks before analysis.
- Trigger feature updates when inputs change.
- Generate forecasts only when requirements are satisfied.
- Propagate data-quality warnings.
- Preserve model and input metadata.

Stage 4 — Add monitoring and recovery

- Track failed jobs.
- Implement controlled retries.
- Add provider-failure handling.
- Monitor stale data.
- Add operational alerts.

Stage 5 — Add historical intelligence

- Preserve forecast snapshots.
- Track model versions.
- Evaluate forecast outcomes.
- Monitor calibration.
- Detect deterioration.
- Support reproducible investigations.

Stage 6 — Production hardening

- Test concurrent execution.
- Test provider outages.
- Test rate-limit scenarios.
- Test recovery after service restart.
- Review security.
- Verify deployment behaviour.

18. Critical Questions Before Production

The project should be challenged with the following questions:

1. Can the system detect when a provider has stopped returning new information?
2. Can an old forecast accidentally appear to be newly generated?
3. Does fallback data undergo the same quality checks as primary data?
4. Can duplicate background jobs create inconsistent records?
5. Can a failed quality check prevent an unreliable forecast from reaching the dashboard?
6. Can the system recover after a provider outage without overwhelming that provider with requests?
7. Can every historical forecast be traced to the data and model that generated it?
8. Can model updates be rolled back?
9. Can the system distinguish a technical service failure from a genuine market condition?
10. Can automation remain useful without making unauthorized trading decisions?

These questions should be converted into automated tests wherever practical.

19. Definition of Operational Success

The integration architecture should be considered successful when:

- Components exchange data through documented contracts.
- Data-quality failures propagate correctly.
- Background jobs execute predictably.
- Duplicate work is controlled.
- Provider outages are handled safely.
- Stale information is clearly identified.
- Forecasts retain their model and input provenance.
- Automated alerts communicate meaningful changes.
- Historical outputs can be audited.
- The system never disguises a failed process as a successful analytical result.

20. Final Engineering Principle

A forecasting system is only as dependable as the chain of processes that produces its output.

A mathematically sophisticated model cannot compensate for unreliable data acquisition. A good data provider cannot compensate for poor normalization. A reliable API cannot compensate for an unvalidated model.

The platform must therefore treat integration, scheduling, monitoring, and failure recovery as core parts of its intelligence—not as secondary engineering details.

The objective is not simply to keep the system running. It is to ensure that when the system produces an answer, the entire process behind that answer can be examined, questioned, and trusted to the extent justified by the evidence.