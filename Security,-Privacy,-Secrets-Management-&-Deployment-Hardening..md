15. Security, Privacy, Secrets Management & Deployment Hardening

15.1 Purpose

The EUR/USD Distribution Forecaster must protect its users, infrastructure, market data, model outputs, credentials, and historical records.

Security is not an optional feature added after development. It is part of the system architecture.

The application may eventually connect to external market-data providers, macroeconomic data sources, a database, user accounts, analytics services, and cloud deployment platforms. Each connection introduces potential security and privacy risks.

This page defines the security principles, controls, and deployment practices required to operate the platform responsibly.

Important: This document describes the intended security architecture. It does not establish that every control has already been implemented or independently verified.

---

15.2 Security Principles

The platform should follow these principles:

1. Least privilege: Every user, service, process, and database account should receive only the permissions it requires.
2. Defence in depth: No single security control should be treated as sufficient protection.
3. Secure defaults: New endpoints, services, and deployments should begin with restrictive settings.
4. Separation of environments: Development, staging, and production must not casually share credentials or sensitive data.
5. Data minimisation: Collect and retain only information required for legitimate application functions.
6. Fail safely: Security failures should not expose secrets, corrupt records, or silently produce misleading outputs.
7. Auditability: Important administrative and security-related actions should be traceable.
8. Explicit trust boundaries: External providers, user input, third-party packages, and deployment systems must be treated as potential sources of risk.

Security controls must not compromise the integrity of the forecasting system. For example, a failed authentication check must not be bypassed merely to allow a forecast request to complete.

---

15.3 Security Threat Model

The system should be assessed according to the assets being protected, possible attackers, attack surfaces, and potential consequences.

Asset| Potential threat| Possible consequence
API credentials| Theft or accidental exposure| Unauthorized provider usage
Database| Unauthorized access or modification| Loss or corruption of historical records
Forecast endpoints| Abuse or automated requests| Excessive resource consumption
User accounts| Credential theft| Unauthorized access to private information
Deployment environment| Compromised credentials| Unauthorized deployment or service modification
GitHub repository| Malicious code or exposed secrets| Supply-chain or infrastructure compromise
Application logs| Accidental recording of sensitive information| Privacy and credential exposure
Model records| Unauthorized alteration| Loss of research integrity
External data connections| Malicious or malformed responses| Incorrect processing or service failure

Main trust boundaries

The architecture should distinguish between:

- The user's device and the public API.
- The public API and internal application services.
- Internal services and the database.
- The backend and external data providers.
- GitHub and the deployment environment.
- Development, staging, and production systems.

Data crossing a trust boundary must be validated and handled according to its sensitivity.

---

15.4 Secrets Management

Secrets include:

- Twelve Data API keys.
- FRED API credentials, if required by the selected integration.
- Database connection strings.
- Authentication signing keys.
- Third-party service tokens.
- Deployment credentials.
- Any other private configuration values.

Required practices

Never commit secrets to GitHub.

Credentials should be supplied through environment variables or an appropriate secrets-management service.

Examples of configuration variable names include:

TWELVE_DATA_API_KEY
FRED_API_KEY
DATABASE_URL
SECRET_KEY
ENVIRONMENT

These are example variable names, not actual credentials.

The application should:

- Read secrets from its runtime environment.
- Avoid hardcoding credentials in Python files.
- Avoid placing private credentials in frontend code.
- Avoid printing secret values during startup.
- Avoid returning credentials in API responses.
- Avoid exposing secrets in exception messages.
- Restrict access to deployment configuration.
- Use separate credentials for staging and production.
- Rotate credentials when exposure is suspected or confirmed.

Frontend security

A private provider API key must never be embedded in:

- JavaScript bundles.
- FlutterFlow client-side configuration.
- Mobile application source code.
- Public configuration files.
- Browser-visible network requests.

The frontend should communicate with the backend. The backend should make authenticated requests to private data providers.

If a secret is exposed

The response should be immediate:

1. Revoke or rotate the exposed credential.
2. Replace it in the relevant deployment environment.
3. Investigate how it became exposed.
4. Check logs and provider usage for suspicious activity.
5. Remove the secret from active source files.
6. Review repository history and access permissions.
7. Document the incident and corrective action.

Deleting a visible secret from the latest commit does not necessarily remove it from Git history. Rotation is therefore essential.

---

15.5 API Security

The FastAPI backend is a major security boundary.

Every endpoint should be designed with the assumption that requests may be malformed, excessive, automated, or malicious.

Input validation

Use Pydantic models and explicit validation rules for incoming data.

Validation should cover:

- Data types.
- Permitted values.
- Numeric ranges.
- Date and timestamp formats.
- Maximum list lengths.
- Maximum request sizes.
- Required fields.
- Invalid or unexpected parameters.

For example, a forecast horizon should have an explicitly defined permitted range. A client should not be able to submit an arbitrarily large horizon that causes excessive computation.

Rate limiting

Public endpoints may be abused through repeated requests.

Rate limiting should be considered for:

- Forecast generation.
- Historical data requests.
- News retrieval.
- Expensive quantitative calculations.
- Authentication endpoints, if introduced.

Rate limits should be appropriate to the endpoint and user type.

A rate-limited request should receive a clear response, such as HTTP 429, rather than silently failing.

Request timeouts

External requests and computational operations should have reasonable timeouts.

Without timeouts, a slow provider or unresponsive service could consume resources and reduce availability.

Error handling

Errors should be informative without exposing internal implementation details.

Public responses should not reveal:

- Secret values.
- Internal file paths.
- Database credentials.
- Stack traces.
- Private infrastructure details.
- Unnecessary implementation information.

Detailed diagnostic information may be retained in appropriately protected internal logs.

Cross-Origin Resource Sharing (CORS)

CORS should be configured deliberately.

During development, temporary permissive settings may be convenient. Production should use an explicit allowlist of trusted frontend origins.

Avoid unrestricted wildcard origins when credentials or private user data are involved.

Server-Side Request Forgery (SSRF)

If the backend ever accepts URLs from users or dynamically retrieves external resources, it must prevent requests to internal services, private network addresses, cloud metadata endpoints, and other restricted destinations.

External destinations should be restricted to known trusted providers wherever possible.

---

15.6 Authentication and Authorization

Authentication determines who is accessing the system.

Authorization determines what that person is permitted to do.

The platform may initially operate as a public, read-only forecasting service. If so, complex user-account infrastructure should not be introduced without a clear requirement.

However, authentication and authorization become important when the platform introduces:

- Personal portfolios.
- Private watchlists.
- Saved user configurations.
- Private trading journals.
- Subscription features.
- Administrative dashboards.
- User-specific historical records.

If user accounts are introduced

The system should support:

- Secure password handling using established password-hashing algorithms.
- Secure session or token management.
- Token expiration.
- Appropriate access control.
- Account recovery protections.
- Administrative role separation.
- Protection against brute-force login attempts.

Passwords must never be stored as plain text.

Administrative privileges should be limited to authorized operators.

A normal user must not be able to modify another user's private records simply by changing an identifier in an API request.

---

15.7 Database Security

The database contains information that may become essential to research integrity and system reliability.

Its security must therefore protect both confidentiality and data correctness.

Access control

- Use dedicated database accounts for the application.
- Avoid using database superuser credentials for normal application operations.
- Grant only the permissions required by each service.
- Restrict database network access.
- Keep database credentials outside source code.
- Separate staging and production database access.

Data protection

Where supported and appropriate:

- Use encrypted connections between the application and database.
- Use encrypted storage and backups.
- Protect database credentials.
- Restrict access to database administration tools.
- Monitor unusual database activity.

Data integrity

The application should protect important records against unauthorized or accidental modification.

Particularly important records include:

- Historical market candles.
- Provider-source records.
- Forecast outputs.
- Model versions.
- Validation results.
- Evidence assessments.
- Decision records.
- Risk calculations.
- Forecast outcome evaluations.

Historical forecast records should not be silently overwritten merely because a new model produces a different result.

---

15.8 GitHub Repository Security

GitHub is part of the software supply chain and must be treated as a security-sensitive environment.

Repository practices

- Keep private credentials out of tracked files.
- Review changes before merging them into important branches.
- Use pull requests where practical.
- Protect important branches from accidental direct modification.
- Require automated checks before merging where supported.
- Limit repository write access to trusted contributors.
- Review unexpected workflow changes.
- Avoid running untrusted code with access to deployment secrets.

GitHub Actions and CI/CD

Automated workflows should receive only the permissions they need.

Deployment secrets should not be exposed to untrusted pull requests or external contributions.

CI should be used to detect:

- Syntax errors.
- Failed tests.
- Dependency problems.
- Configuration mistakes.
- Known security vulnerabilities, where scanning is configured.

A successful CI run demonstrates that configured checks passed. It does not independently prove that the application is secure.

Dependency security

Third-party packages can introduce vulnerabilities.

The project should:

- Keep dependencies documented.
- Review dependency updates.
- Remove unused packages.
- Monitor known vulnerabilities.
- Prefer maintained packages.
- Avoid installing packages from untrusted sources.
- Test upgrades before production deployment.

---

15.9 Deployment Security: Development, Staging and Production

The application should distinguish three deployment environments.

Environment| Purpose| Security expectations
Development| Local coding and experimentation| Test credentials and controlled access
Staging| Testing deployment behaviour| Separate credentials and isolated configuration
Production| Actual user-facing service| Strongest access restrictions and monitoring

Render deployment considerations

If Render is used to host the FastAPI service:

- Store credentials in Render's protected environment configuration.
- Do not include secrets in deployment commands or committed files.
- Use HTTPS for public service communication.
- Restrict access to service administration.
- Verify environment variables after configuration changes.
- Monitor deployment logs for unexpected errors.
- Test the deployed service after each important release.

The historical v6 staging service and legacy v4.4 service must remain clearly distinguished.

A change intended for v6 staging must not accidentally alter the legacy v4.4 service.

Deployment targets should be checked before executing any release operation.

Deployment verification

After deployment, verify:

1. The expected commit or version is running.
2. The health endpoint responds correctly.
3. Required environment variables are available without exposing their values.
4. Provider connections behave as expected.
5. Data-quality checks still operate.
6. Forecast endpoints return structurally valid responses.
7. Logs do not expose sensitive information.

A successful deployment message alone is not sufficient proof that the correct application version is running.

---

15.10 Logging, Monitoring and Privacy

Logs are necessary for troubleshooting, but they can become a security risk if they contain sensitive information.

Safe logging

Logs may record:

- Request timestamps.
- Endpoint names.
- Response status codes.
- Request duration.
- Provider availability.
- Data-quality failures.
- Model execution status.
- Deployment version.
- Error categories.

Logs should generally avoid recording:

- API keys.
- Passwords.
- Authentication tokens.
- Full database connection strings.
- Sensitive personal information.
- Unnecessary user-identifying details.

Monitoring

Security and operational monitoring should detect:

- Unusual request volume.
- Repeated authentication failures.
- Unexpected endpoint usage.
- Provider abuse or rate-limit events.
- Repeated server errors.
- Unusual database activity.
- Unexpected configuration changes.
- Failed or suspicious deployment activity.

Monitoring should distinguish normal market-data provider failures from possible security incidents.

For example, a provider rate-limit response is an operational event. A sudden pattern of unauthorized requests may require security investigation.

---

15.11 Privacy and Data Minimisation

The application should not collect personal information merely because it may be useful later.

If user accounts are introduced, the platform should define:

- What personal information is collected.
- Why each item is required.
- Where it is stored.
- Who can access it.
- How long it is retained.
- How a user can request deletion.
- Whether information is shared with external services.

Personal trading journals and account-related information should receive stronger protection than public market data.

The platform should not request broker passwords or unrestricted access to a user's trading account.

If broker integration is eventually introduced, permissions should be narrowly scoped and the application should not obtain trading authority unless a separately designed and explicitly authorized feature requires it.

---

15.12 Backups and Disaster Recovery

A secure system must be recoverable.

Backups should protect:

- Historical market data where retained.
- Forecast records.
- Model metadata.
- Validation results.
- Important configuration records.
- User data, if accounts are introduced.

Backup requirements

- Define backup frequency.
- Restrict backup access.
- Encrypt backups where supported.
- Keep backup credentials separate from normal application credentials.
- Define retention periods.
- Test restoration periodically.
- Document recovery procedures.

A backup that has never been tested may not be recoverable.

The system should define recovery objectives:

- Recovery Point Objective (RPO): How much recent data can be lost without unacceptable consequences.
- Recovery Time Objective (RTO): How long the service can remain unavailable before recovery becomes unacceptable.

These values should be selected according to actual operational requirements rather than invented for documentation.

---

15.13 Incident Response

A security incident may involve leaked credentials, unauthorized access, malicious code, database compromise, or suspicious deployment activity.

The response should follow a controlled process.

Incident response sequence

1. Identify: Determine what happened and which systems may be affected.
2. Contain: Restrict access, revoke exposed credentials, or isolate affected services.
3. Investigate: Review logs, repository history, deployment activity, and provider usage.
4. Recover: Restore trusted configuration and services.
5. Verify: Confirm that the vulnerability has been addressed.
6. Document: Record the incident, impact, timeline, and corrective action.
7. Improve: Add controls or tests to reduce the likelihood of recurrence.

Do not conceal security incidents by simply deleting logs or rewriting the latest source files.

---

15.14 Security Testing Strategy

Security should be tested throughout development.

Potential testing activities include:

- Input-validation testing.
- Authentication and authorization testing, if implemented.
- Rate-limit testing.
- CORS configuration checks.
- Dependency vulnerability scanning.
- Secret scanning.
- API error-response inspection.
- Database permission review.
- Deployment configuration review.
- Backup restoration testing.
- Tests for unauthorized access to user-specific records.

The project should also consider the OWASP API Security Top 10 as a reference for common API risks.

Security testing must be performed in authorized development or staging environments. Testing should not disrupt third-party providers or services.

---

15.15 Security Status Classification

Security documentation must distinguish planned controls from verified controls.

Use the following labels:

Status| Meaning
IMPLEMENTED AND VERIFIED| The control exists and has passed a documented test
IMPLEMENTED, NOT FULLY VERIFIED| The control exists, but its effectiveness has not been adequately tested
PROPOSED| The control is part of the intended architecture
NOT IMPLEMENTED| The control has not yet been built
UNVERIFIED| Available evidence is insufficient to establish its current state

Do not label a security control as implemented merely because a configuration option or code example has been documented.

---

15.16 Security Development Roadmap

Phase 1: Essential protection

- [ ] Confirm that no API keys or passwords are committed to the repository.
- [ ] Move private credentials into protected environment configuration.
- [ ] Confirm that private provider keys are not exposed to the frontend.
- [ ] Review production CORS settings.
- [ ] Add appropriate request validation.
- [ ] Review error responses for accidental information disclosure.
- [ ] Confirm HTTPS for public deployment.

Phase 2: API and infrastructure hardening

- [ ] Introduce appropriate rate limiting.
- [ ] Set request and external-provider timeouts.
- [ ] Review database permissions.
- [ ] Separate staging and production credentials.
- [ ] Configure secret scanning and dependency checks.
- [ ] Review GitHub Actions permissions.
- [ ] Restrict deployment access.

Phase 3: Operational security

- [ ] Establish a security monitoring baseline.
- [ ] Define backup and recovery procedures.
- [ ] Test backup restoration.
- [ ] Document incident response.
- [ ] Review log retention and privacy.
- [ ] Perform periodic security reviews.

Phase 4: User-account security

Only when user accounts or private user features are introduced:

- [ ] Implement authentication.
- [ ] Implement authorization and role separation.
- [ ] Secure password and session management.
- [ ] Protect private user records.
- [ ] Define privacy and deletion procedures.

---

15.17 Final Security Principle

The EUR/USD Distribution Forecaster is a research and decision-support platform. It must protect the integrity of its data, models, and users.

A forecast that is mathematically sophisticated but produced by a compromised or poorly protected system cannot be trusted.

Security must therefore be treated as a condition for reliability, not as a separate cosmetic feature.

The system should never claim to be secure merely because it uses HTTPS, stores keys in environment variables, or passes automated tests. Security is an ongoing process of implementation, verification, monitoring, and improvement.