<h1>Master Roadmap, Project Status &amp; Future Development Priorities</h1>
<h2>1. Purpose of This Page</h2>
<p>This page is the central development roadmap for the EUR/USD Distribution Forecaster.</p>
<p>It consolidates the project's vision, architecture, technical foundations, quantitative research, evidence framework, risk-management philosophy, and future development priorities.</p>
<p>The purpose is to answer five important questions:</p>
<ol>
<li>What are we building?</li>
<li>What has already been established?</li>
<li>What still needs to be implemented or verified?</li>
<li>In what order should development proceed?</li>
<li>What standards must the platform satisfy before its forecasts can be trusted?</li>
</ol>
<p>This roadmap is intended to guide development decisions and prevent the project from becoming a collection of disconnected indicators, models, endpoints, and visualizations.</p>
<p><strong>Important status rule:</strong> A feature described in this Wiki is not automatically implemented. Every capability must be classified according to its actual state in the repository and deployment.</p>
<hr />
<h2>2. Project Vision</h2>
<p>The EUR/USD Distribution Forecaster aims to become a quantitative research and decision-support platform that studies the EUR/USD exchange rate using market data, macroeconomic information, statistical modelling, probability distributions, and disciplined risk analysis.</p>
<p>The platform should help users understand:</p>
<ul>
<li>What the market is doing.</li>
<li>Which forces may be influencing EUR/USD.</li>
<li>What the available evidence suggests.</li>
<li>How uncertain a forecast is.</li>
<li>What different future price paths could look like.</li>
<li>Which assumptions support a forecast.</li>
<li>When evidence is insufficient to justify a directional conclusion.</li>
<li>How much risk a hypothetical trade could involve.</li>
</ul>
<p>The objective is not to create another application that displays BUY and SELL signals.</p>
<p>The objective is to develop a system that can explain its reasoning, measure its own historical performance, recognize uncertainty, and decline to make a prediction when the evidence is inadequate.</p>
<h3>Core philosophy</h3>
<p><strong>Evidence before confidence. Probability before certainty. Risk management before opportunity. Validation before deployment.</strong></p>
<hr />
<h2>3. What the Platform Is — and Is Not</h2>
<h3>3.1 What it is</h3>
<p>The platform is intended to be:</p>
<ul>
<li>A quantitative EUR/USD research environment.</li>
<li>A market-data analysis system.</li>
<li>A probabilistic forecasting engine.</li>
<li>A macroeconomic and fundamental research assistant.</li>
<li>A market-regime analysis system.</li>
<li>An evidence evaluation framework.</li>
<li>A risk-management and educational decision-support tool.</li>
<li>A historical forecast evaluation environment.</li>
</ul>
<h3>3.2 What it is not</h3>
<p>The platform must not be presented as:</p>
<ul>
<li>A guaranteed-profit system.</li>
<li>A machine that knows the future exchange rate.</li>
<li>A collection of indicators whose agreement automatically creates a reliable signal.</li>
<li>A substitute for independent financial judgment.</li>
<li>A broker execution system unless that capability is separately designed, authorized, secured, and tested.</li>
<li>A system whose confidence score is automatically equivalent to the probability of being correct.</li>
</ul>
<p>The distinction matters because a forecast can be mathematically sophisticated and still be wrong.</p>
<p>A model can also be statistically accurate on average but unsuitable for a particular trading decision because of uncertainty, transaction costs, timing, or excessive risk.</p>
<hr />
<h2>4. Consolidated System Architecture</h2>
<p>The platform should operate as a connected pipeline.</p>
<pre><code class="language-text">MARKET DATA PROVIDERS
        |
        v
DATA ACQUISITION
        |
        v
DATA NORMALIZATION
        |
        v
DATA QUALITY AND INTEGRITY
        |
        v
FEATURE ENGINEERING
        |
        +----------------------+
        |                      |
        v                      v
TECHNICAL ANALYSIS       MACROECONOMIC ANALYSIS
        |                      |
        +----------+-----------+
                   |
                   v
             QUANTITATIVE MODELS
                   |
                   v
          PROBABILISTIC FORECASTS
                   |
                   v
             EVIDENCE ENGINE
                   |
                   v
          DECISION-SUPPORT ENGINE
                   |
                   v
             RISK MANAGEMENT
                   |
                   v
             API AND DATABASE
                   |
                   v
          USER DASHBOARD
                   |
                   v
       HISTORICAL VALIDATION AND
          PERFORMANCE MONITORING
</code></pre>
<p>The architecture must preserve the distinction between the different stages.</p>
<p>For example, the market-data layer should not make trading decisions. The forecasting layer should not independently determine position size. The evidence engine should not treat correlated indicators as independent confirmation.</p>
<p>Each component should have a defined responsibility and a documented input and output.</p>
<hr />
<h2>5. Project Status Classification</h2>
<p>Every major feature must have an explicit implementation status.</p>

Status | Meaning
-- | --
IMPLEMENTED AND VERIFIED | The feature exists and has passed relevant tests.
IMPLEMENTED BUT NOT FULLY VALIDATED | Code exists, but reliability, performance, or correctness remains insufficiently established.
PROPOSED | The design has been documented, but implementation has not been confirmed.
NOT IMPLEMENTED | The capability has not yet been developed.
UNVERIFIED | Historical documentation or previous discussions mention it, but the current repository or deployment has not been inspected.


<hr />
<h2>15. Definition of Done</h2>
<p>A feature is not complete simply because it appears in the application.</p>
<p>A feature should be considered complete only when:</p>
<ol>
<li>Its purpose is documented.</li>
<li>Its inputs and outputs are defined.</li>
<li>Its implementation exists in the repository.</li>
<li>Relevant tests pass.</li>
<li>Failure conditions are handled.</li>
<li>Its limitations are documented.</li>
<li>Its outputs can be inspected.</li>
<li>Its behaviour is reproducible where applicable.</li>
<li>Security and data-quality requirements are satisfied.</li>
<li>Its deployment state is verified where deployment is required.</li>
</ol>
<p>For quantitative features, additional requirements apply:</p>
<ul>
<li>Mathematical assumptions must be explicit.</li>
<li>Data leakage must be ruled out.</li>
<li>Baselines must be included.</li>
<li>Out-of-sample performance must be measured.</li>
<li>Forecast uncertainty must be evaluated.</li>
<li>Confidence must be calibrated.</li>
<li>Weak performance must be reported honestly.</li>
</ul>
<hr />
<h2>16. Non-Goals and Restrictions</h2>
<p>The following are not project objectives unless separately approved and designed:</p>
<ul>
<li>Guaranteed trading profits.</li>
<li>Autonomous live trading.</li>
<li>Automatic deposits or withdrawals.</li>
<li>Unverified broker execution.</li>
<li>Increasing risk to recover previous losses.</li>
<li>Presenting long-term projections as precise short-term targets.</li>
<li>Adding indicators solely to increase the number of bullish or bearish signals.</li>
<li>Promoting models without independent validation.</li>
</ul>
<p>The platform should remain a research and decision-support system unless a separate, carefully reviewed execution architecture is explicitly approved.</p>
<hr />
<h2>17. Wiki Maintenance Policy</h2>
<p>This Wiki should remain a living technical reference.</p>
<p>When implementation changes:</p>
<ol>
<li>Update the relevant page.</li>
<li>Identify whether the change is implemented, tested, or merely proposed.</li>
<li>Record important assumptions.</li>
<li>Document limitations.</li>
<li>Update the roadmap if priorities change.</li>
<li>Avoid removing historical validation failures.</li>
<li>Keep deployment references current.</li>
<li>Link related pages where useful.</li>
</ol>
<p>The Wiki should describe the actual project, not only the project we hope to build.</p>
<h3>Recommended status discipline</h3>
<p>Use the following labels consistently:</p>
<ul>
<li><code>[IMPLEMENTED AND VERIFIED]</code></li>
<li><code>[IMPLEMENTED BUT NOT FULLY VALIDATED]</code></li>
<li><code>[PROPOSED]</code></li>
<li><code>[NOT IMPLEMENTED]</code></li>
<li><code>[UNVERIFIED]</code></li>
</ul>
<p>A change in status should be supported by repository evidence, test results, or deployment verification.</p>
<hr />
<h2>18. Final Project Principles</h2>
<p>The EUR/USD Distribution Forecaster should be developed around these principles:</p>
<ol>
<li><strong>Data integrity:</strong> No forecast is more reliable than the information used to generate it.</li>
<li><strong>Mathematical transparency:</strong> Models must have understandable assumptions and limitations.</li>
<li><strong>Statistical honesty:</strong> Historical performance must be reported, including poor results.</li>
<li><strong>Independent evidence:</strong> Several correlated indicators must not be mistaken for several independent confirmations.</li>
<li><strong>Calibrated uncertainty:</strong> Confidence must reflect demonstrated reliability.</li>
<li><strong>Abstention:</strong> The system must be able to say that the evidence is insufficient.</li>
<li><strong>Risk independence:</strong> Forecast confidence must not override risk limits.</li>
<li><strong>Reproducibility:</strong> Important forecasts and decisions should be traceable to their inputs and model versions.</li>
<li><strong>Security:</strong> Credentials, user data, and deployment infrastructure must be protected.</li>
<li><strong>Responsible communication:</strong> Probabilities are not guarantees.</li>
<li><strong>Incremental development:</strong> Every milestone must be verified before the next layer depends on it.</li>
<li><strong>Research before complexity:</strong> New models must demonstrate value rather than merely make the system appear sophisticated.</li>
</ol>
<hr />
<h2>19. Closing Statement</h2>
<p>The long-term ambition of this project is to create a system that does not merely tell users where EUR/USD might go, but helps them understand why a particular outcome is considered possible, how uncertain that outcome is, what evidence supports it, and what could invalidate the forecast.</p>
<p>A sophisticated model is not necessarily a reliable model.</p>
<p>A large number of indicators does not automatically create strong evidence.</p>
<p>A high confidence score does not eliminate uncertainty.</p>
<p>The quality of the system will ultimately be judged by the reliability of its data, the validity of its mathematics, the honesty of its validation, the transparency of its decisions, and its ability to protect users from unjustified risk.</p>
<p><strong>The objective is not to predict every market movement. The objective is to build a system that knows the difference between what it can support with evidence and what it cannot yet know.</strong></p>
<hr />
<p><strong>End of Core Wiki — Page 20 of 20</strong></p>
<p>Future supplementary appendices may be added when necessary, but the planned twenty-page core documentation structure is now complete.</p>
