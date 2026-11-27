<h1>API Design, Endpoints &amp; Data Contracts</h1>
<h2>1. Purpose of the API</h2>
<p>The API is the communication layer between the EUR/USD Distribution Forecaster's backend and its frontend or other authorized clients.</p>
<p>It exposes market information, data-quality assessments, analytical results, forecasts, evidence summaries, and risk-related information through predictable interfaces.</p>
<p>The API must not become a place where all calculations are mixed together. Its responsibility is to receive requests, validate inputs, coordinate the appropriate backend services, and return structured responses.</p>
<p>The analytical calculations should remain in their respective modules.</p>
<p>For example:</p>
<ul>
<li>The market-data module retrieves and normalizes price data.</li>
<li>The data-quality module evaluates whether that data is suitable for analysis.</li>
<li>The technical-analysis module evaluates market structure and technical conditions.</li>
<li>The macroeconomic module evaluates relevant economic information.</li>
<li>The forecasting module estimates possible future distributions.</li>
<li>The evidence engine evaluates the strength and limitations of the available evidence.</li>
<li>The risk module evaluates exposure and capital-preservation constraints.</li>
<li>The API coordinates these services and communicates their outputs.</li>
</ul>
<p>The frontend should display the results. It should not independently recreate important backend calculations.</p>
<h2>2. API Design Principles</h2>
<p>The API should follow these principles.</p>
<h3>2.1 Predictability</h3>
<p>The same endpoint should return the same response structure, even when the underlying market conditions change.</p>
<p>For example, a forecast response should not sometimes return a numerical probability and sometimes return an unrelated text message in the same field.</p>
<p>When a value is unavailable, the API should represent that explicitly.</p>
<h3>2.2 Separation of responsibilities</h3>
<p>Each endpoint should have a clearly defined purpose.</p>
<p>A market-data endpoint should not silently generate a trading recommendation. A risk endpoint should not pretend that a forecast is reliable simply because the market-data request succeeded.</p>
<h3>2.3 Typed request and response models</h3>
<p>Use Pydantic models in FastAPI to validate incoming requests and structure outgoing responses.</p>
<p>Every important field should have a defined:</p>
<ul>
<li>Name</li>
<li>Data type</li>
<li>Meaning</li>
<li>Unit, where applicable</li>
<li>Allowed range or values</li>
<li>Nullability</li>
<li>Validation rule</li>
</ul>
<h3>2.4 Versioning</h3>
<p>Use versioned API routes to protect existing clients from unexpected changes.</p>
<p>For example:</p>
<p><code>/v6/market-snapshot-lite</code></p>
<p>A future major version should not silently change the meaning of an existing field.</p>
<h3>2.5 Honest implementation status</h3>
<p>Documentation must distinguish between:</p>
<ul>
<li><strong>Implemented and verified:</strong> tested successfully in the current deployment.</li>
<li><strong>Implemented but not fully validated:</strong> code exists, but its analytical reliability or operational behaviour is not yet established.</li>
<li><strong>Proposed:</strong> design agreed upon, but implementation is not confirmed.</li>
<li><strong>Not implemented:</strong> functionality does not yet exist.</li>
<li><strong>Unverified:</strong> information or behaviour has not been independently confirmed.</li>
</ul>
<p>An endpoint returning HTTP 200 does not prove that its analytical output is correct.</p>
<h2>3. Historical Backend Structure and Deployment Reference</h2>
<p>The following information records the previously documented v6 backend structure. It should be treated as a historical project reference, not as proof that every item remains deployed or operational today.</p>
<h3>Repository and deployment references</h3>
<ul>
<li>Repository: <code>Antoniodecaprio/eurusd-backend</code></li>
<li>Development branch: <code>v6-development</code></li>
<li>v6 staging URL: <code>https://eurusd-v6-staging.onrender.com</code></li>
<li>Legacy v4.4 service: <code>https://eurusd-api-ok33.onrender.com</code></li>
</ul>
<p>The legacy v4.4 service should not be modified as part of v6 development without explicit authorization.</p>
<h3>Previously documented files</h3>

File | Responsibility
-- | --
v6_app.py | FastAPI application entry point
v6/market_data.py | Market-data coordination
v6/data_quality.py | Data-quality assessment
v6/twelvedata.py | Twelve Data integration
requirements-v6.txt | v6 Python dependencies
.github/workflows/backend-checks.yml | Backend CI checks


<p>A previously documented rate-limit cooldown was 120 seconds.</p>
<p>These values should be confirmed against the current implementation before being treated as active configuration.</p>
<p>Caching must not make stale data appear current.</p>
<p>Responses should identify the latest candle time and, where appropriate, the time the data was retrieved.</p>
<p>The API should distinguish:</p>
<ul>
<li>A valid cached response.</li>
<li>A stale cached response.</li>
<li>A fresh provider response.</li>
<li>A response retrieved through fallback.</li>
</ul>
<h2>13. Security Requirements</h2>
<p>The API must protect both the service and the integrity of its outputs.</p>
<p>Minimum requirements:</p>
<ol>
<li>Store provider API keys in environment variables or a suitable secret manager.</li>
<li>Never commit API keys, passwords, tokens, or private credentials to GitHub.</li>
<li>Validate all incoming request parameters.</li>
<li>Restrict CORS to authorized frontend origins in production.</li>
<li>Apply request-size and rate limits where appropriate.</li>
<li>Avoid exposing internal stack traces to public clients.</li>
<li>Protect administrative and model-management endpoints.</li>
<li>Use HTTPS in deployed environments.</li>
<li>Avoid returning private account information unless authentication and authorization are implemented.</li>
<li>Keep logs free of secrets and unnecessary personal information.</li>
</ol>
<p>Public market-data endpoints and private account-related endpoints may require different access controls.</p>
<h2>14. Monitoring and Observability</h2>
<p>A reliable API needs more than a successful health check.</p>
<p>Monitoring should distinguish:</p>
<h3>Liveness</h3>
<p>Is the application process running?</p>
<h3>Readiness</h3>
<p>Can the application currently serve its intended requests?</p>
<p>A service may be alive but not ready because a required dependency is unavailable.</p>
<h3>Provider monitoring</h3>
<p>Track:</p>
<ul>
<li>Provider request success rate.</li>
<li>Provider response time.</li>
<li>Rate-limit errors.</li>
<li>Fallback frequency.</li>
<li>Missing data.</li>
<li>Data freshness.</li>
<li>Repeated provider failures.</li>
</ul>
<h3>Analytical monitoring</h3>
<p>Track:</p>
<ul>
<li>Forecast generation failures.</li>
<li>Model version.</li>
<li>Forecast calibration.</li>
<li>Prediction errors.</li>
<li>Decision-state distribution.</li>
<li>Frequency of <code>HOLD</code> and <code>ABSTAIN</code>.</li>
<li>Model drift indicators.</li>
</ul>
<p>A large increase in directional decisions is not automatically an improvement. It may indicate a change in thresholds, data quality, or model behaviour.</p>
<h3>Request tracing</h3>
<p>Where practical, use a request ID across:</p>
<ol>
<li>Frontend request.</li>
<li>API route.</li>
<li>Market-data retrieval.</li>
<li>Quality assessment.</li>
<li>Analytical modules.</li>
<li>Response generation.</li>
</ol>
<p>This makes failures easier to investigate.</p>
<h2>15. Testing Requirements</h2>
<p>Every endpoint should have tests for both normal and abnormal conditions.</p>
<h3>Contract tests</h3>
<p>Verify:</p>
<ul>
<li>Required fields are present.</li>
<li>Field types are correct.</li>
<li>Null values are handled consistently.</li>
<li>Enumerated states are valid.</li>
<li>Timestamps are timezone-aware.</li>
<li>Error responses follow the documented structure.</li>
</ul>
<h3>Validation tests</h3>
<p>Test:</p>
<ul>
<li>Missing parameters.</li>
<li>Invalid timeframes.</li>
<li>Negative limits.</li>
<li>Excessively large limits.</li>
<li>Invalid prices.</li>
<li>Unsupported instruments.</li>
<li>Invalid forecast horizons.</li>
</ul>
<h3>Integration tests</h3>
<p>Verify that:</p>
<ul>
<li>The API communicates correctly with its backend modules.</li>
<li>Provider failures are handled safely.</li>
<li>Fallback behaviour is disclosed.</li>
<li>Data-quality warnings reach the frontend.</li>
<li>A failed upstream dependency does not create a fabricated successful forecast.</li>
</ul>
<h3>Regression tests</h3>
<p>Existing endpoints should continue to behave as documented when new features are added.</p>
<h3>Deployment tests</h3>
<p>A green GitHub Actions workflow is useful evidence that configured checks passed. It does not, by itself, prove that Render has deployed the latest commit or that the live service is healthy.</p>
<p>Deployment verification should check the deployed service and, where possible, the commit or version it is running.</p>
<h2>16. Proposed API Development Roadmap</h2>
<p>The following roadmap describes intended work. It should not be interpreted as a list of already implemented endpoints.</p>
<h3>Stage 1 — Stabilize the existing API</h3>
<ul>
<li>Confirm the current <code>/health</code> behaviour.</li>
<li>Confirm <code>/v6/status</code>.</li>
<li>Confirm <code>/v6/market-quality</code>.</li>
<li>Confirm <code>/v6/market-snapshot-lite</code>.</li>
<li>Document exact response schemas.</li>
<li>Verify provider provenance.</li>
<li>Confirm cache and cooldown settings.</li>
<li>Test error behaviour.</li>
</ul>
<h3>Stage 2 — Standardize contracts</h3>
<ul>
<li>Create reusable Pydantic response models.</li>
<li>Standardize timestamps.</li>
<li>Standardize error responses.</li>
<li>Add request IDs.</li>
<li>Document endpoint parameters and units.</li>
</ul>
<h3>Stage 3 — Add analytical endpoints</h3>
<ul>
<li>Forecast endpoint.</li>
<li>Evidence endpoint.</li>
<li>Decision endpoint.</li>
<li>Model-status endpoint.</li>
</ul>
<p>Only expose outputs when the corresponding analytical modules are implemented and sufficiently tested.</p>
<h3>Stage 4 — Add risk and validation endpoints</h3>
<ul>
<li>Risk evaluation.</li>
<li>Position-sizing support.</li>
<li>Backtesting.</li>
<li>Walk-forward validation reports.</li>
<li>Model-performance history.</li>
</ul>
<h3>Stage 5 — Production hardening</h3>
<ul>
<li>Authentication and authorization where required.</li>
<li>Rate limiting.</li>
<li>Monitoring and alerting.</li>
<li>Deployment verification.</li>
<li>API documentation.</li>
<li>Regression and integration testing.</li>
</ul>
<h2>17. Final Design Rule</h2>
<p>The API must communicate not only what the system has concluded, but also what it knows, what it does not know, and what it could not verify.</p>
<p>A successful response is not necessarily a reliable forecast.</p>
<p>A valid forecast is not necessarily a trading opportunity.</p>
<p>A trading opportunity is not necessarily an acceptable risk.</p>
<p>The API must preserve these distinctions all the way from the backend to the user interface.</p>
