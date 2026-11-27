<h1>17. Model Governance, Versioning, Drift Detection &amp; Research Reproducibility</h1>
<h2>17.1 Purpose</h2>
<p>The EUR/USD Distribution Forecaster may evolve through changes to its mathematical models, input features, training data, parameters, forecasting methods, and validation procedures.</p>
<p>Without proper governance, it becomes difficult to determine:</p>
<ul>
<li>Which model generated a particular forecast.</li>
<li>Why a model was changed.</li>
<li>Whether a new version genuinely performs better.</li>
<li>Whether performance has deteriorated.</li>
<li>Whether historical results can be reproduced.</li>
<li>Whether a model should remain in production.</li>
</ul>
<p>This page establishes the framework for controlling model changes and maintaining research integrity.</p>
<p>The central principle is:</p>
<p><strong>Every important forecast must be traceable to the exact model version, data, parameters, and assumptions that generated it.</strong></p>
<p>This is a governance design document. The existence of these requirements does not mean that all governance mechanisms are already implemented.</p>
<hr />
<h2>17.2 What Is Model Governance?</h2>
<p>Model governance is the process of controlling how models are developed, evaluated, approved, deployed, monitored, modified, and retired.</p>
<p>It prevents the forecasting system from becoming a collection of experimental algorithms whose results cannot be reliably compared.</p>
<p>Governance should answer five questions:</p>
<ol>
<li>What model is currently being used?</li>
<li>Why was that model selected?</li>
<li>What evidence supports its use?</li>
<li>Is it still performing as expected?</li>
<li>What conditions would justify replacing or retiring it?</li>
</ol>
<p>Model governance applies to every important forecasting component, including:</p>
<ul>
<li>Ornstein-Uhlenbeck mean-reversion model.</li>
<li>Long-term equilibrium estimation.</li>
<li>Volatility-regime model.</li>
<li>Technical feature calculations.</li>
<li>Directional probability models.</li>
<li>Evidence aggregation.</li>
<li>Decision thresholds.</li>
<li>Forecast calibration methods.</li>
</ul>
<p>Not every component is necessarily a machine-learning model. Mathematical models, statistical estimators, and decision rules also require version control and validation.</p>
<hr />
<h2>17.3 Model Registry</h2>
<p>The platform should maintain a central model registry.</p>
<p>A model registry is a structured record of the models developed and used by the application.</p>
<p>It should make it possible to distinguish experimental models from validated and deployed models.</p>
<h3>Suggested registry fields</h3>

Field | Description
-- | --
Model ID | Unique model identifier
Model name | Human-readable name
Version | Specific version number
Model family | OU, Gaussian mixture, regression, etc.
Development date | Date the version was created
Developer | Responsible contributor
Input features | Variables used by the model
Training period | Historical period used for fitting
Parameter configuration | Relevant model settings
Validation method | Evaluation procedure
Validation results | Recorded performance
Baseline comparison | Reference model results
Status | Experimental, validated, staging, production, retired
Release reference | Associated code release or commit
Known limitations | Documented weaknesses


<p>The system must not automatically increase confidence merely because recent market conditions appear favourable.</p>
<hr />
<h2>17.12 Reproducible Forecasts</h2>
<p>A forecast should be reproducible wherever the necessary historical inputs and software environment are available.</p>
<p>To reproduce a forecast, retain:</p>
<ul>
<li>Forecast generation timestamp.</li>
<li>Instrument.</li>
<li>Forecast horizon.</li>
<li>Input-data references.</li>
<li>Data-source information.</li>
<li>Data-quality status.</li>
<li>Model identifier.</li>
<li>Model version.</li>
<li>Model parameters.</li>
<li>Feature values or their traceable references.</li>
<li>Relevant configuration.</li>
<li>Software release or Git commit.</li>
<li>Output distribution.</li>
<li>Decision and evidence records, where applicable.</li>
</ul>
<h3>Why this matters</h3>
<p>Suppose the system generated a EUR/USD forecast on a particular date.</p>
<p>Several weeks later, the model has been updated.</p>
<p>If the old forecast is regenerated using the new model, the result may be different.</p>
<p>Without versioned records, it becomes difficult to establish what the original system actually predicted.</p>
<p>Historical forecasts should therefore remain linked to their original model and input conditions.</p>
<hr />
<h2>17.13 Reproducible Research Environment</h2>
<p>The same code can sometimes produce different results if its environment or dependencies change.</p>
<p>The project should record important computational dependencies.</p>
<p>Potential records include:</p>
<ul>
<li>Python version.</li>
<li>Package versions.</li>
<li>NumPy version.</li>
<li>Pandas version.</li>
<li>Scikit-learn version, if used.</li>
<li>Statistical-library versions.</li>
<li>Operating environment.</li>
<li>Model configuration.</li>
<li>Random seeds where applicable.</li>
</ul>
<h3>Randomness</h3>
<p>Some algorithms involve random initialization or stochastic sampling.</p>
<p>Where relevant, record random seeds to improve reproducibility.</p>
<p>A fixed random seed does not guarantee identical results across every library version, hardware environment, or numerical implementation.</p>
<p>Reproducibility requirements should therefore be defined realistically.</p>
<h3>Dependency control</h3>
<p>The project should use documented dependency versions and test changes before promoting them.</p>
<p>A dependency update can alter numerical behaviour even when application source code remains unchanged.</p>
<hr />
<h2>17.14 Forecast Lineage and Auditability</h2>
<p>Forecast lineage describes the chain of information that produced a forecast.</p>
<p>A typical lineage is:</p>
<p><escape>MARKET DATA → DATA QUALITY → FEATURES → MODEL → FORECAST DISTRIBUTION → EVIDENCE → DECISION → OUTCOME EVALUATION</escape></p>
<p>Each stage should be traceable.</p>
<p>For example:</p>
<ul>
<li>Which provider supplied the observations?</li>
<li>Were fallback prices used?</li>
<li>Was the data considered fresh?</li>
<li>Which technical features were calculated?</li>
<li>Which model version generated the distribution?</li>
<li>What assumptions were used?</li>
<li>What evidence supported the resulting interpretation?</li>
<li>What decision state was produced?</li>
<li>How did the market subsequently behave?</li>
</ul>
<p>This creates a record that can support research, debugging, and model improvement.</p>
<p>It also helps identify where an incorrect output originated.</p>
<hr />
<h2>17.15 Model Governance and Evidence Quality</h2>
<p>Model governance must be connected to the evidence engine.</p>
<p>A model's confidence should not be accepted merely because its internal calculations produce a high probability.</p>
<p>The platform should distinguish between:</p>
<ul>
<li>Mathematical confidence in a calculation.</li>
<li>Statistical confidence supported by historical validation.</li>
<li>Reliability of the input data.</li>
<li>Stability of the model across regimes.</li>
<li>Agreement between independent evidence sources.</li>
<li>Practical usefulness of the resulting forecast.</li>
</ul>
<p>A model with poor historical calibration should not be allowed to communicate unjustified certainty.</p>
<p>A model whose input data is compromised should not receive a high reliability assessment simply because its equations execute correctly.</p>
<h3>Evidence requirements for model promotion</h3>
<p>A proposed model should have:</p>
<ul>
<li>Reproducible results.</li>
<li>Appropriate baseline comparisons.</li>
<li>Chronological validation.</li>
<li>Leakage checks.</li>
<li>Calibration assessment.</li>
<li>Regime analysis.</li>
<li>Known limitations.</li>
<li>Documented acceptance criteria.</li>
</ul>
<p>Where evidence is insufficient, the model should remain experimental or unapproved.</p>
<hr />
<h2>17.16 Model Retirement</h2>
<p>A model may need to be retired when:</p>
<ul>
<li>Its performance deteriorates persistently.</li>
<li>Its assumptions become inappropriate.</li>
<li>A better validated alternative becomes available.</li>
<li>Its implementation contains unresolved critical defects.</li>
<li>Its data requirements can no longer be satisfied.</li>
<li>Its operational cost becomes unjustifiable.</li>
</ul>
<p>Retirement should not mean deleting all historical records.</p>
<p>Historical forecasts should remain identifiable by their original model versions.</p>
<p>The application should avoid presenting retired models as current production models.</p>
<hr />
<h2>17.17 Governance Roadmap</h2>
<h3>Phase 1: Basic model traceability</h3>
<ul>
<li>[ ] Assign unique model identifiers.</li>
<li>[ ] Record model versions.</li>
<li>[ ] Record relevant model parameters.</li>
<li>[ ] Link forecasts to model versions.</li>
<li>[ ] Record associated software releases.</li>
<li>[ ] Document model assumptions.</li>
</ul>
<h3>Phase 2: Validation governance</h3>
<ul>
<li>[ ] Define model promotion criteria.</li>
<li>[ ] Establish champion-challenger evaluation.</li>
<li>[ ] Record baseline comparisons.</li>
<li>[ ] Maintain historical validation reports.</li>
<li>[ ] Separate experimental and production models.</li>
</ul>
<h3>Phase 3: Drift monitoring</h3>
<ul>
<li>[ ] Monitor input distributions.</li>
<li>[ ] Monitor forecast distributions.</li>
<li>[ ] Track rolling forecast performance.</li>
<li>[ ] Assess calibration deterioration.</li>
<li>[ ] Establish investigation thresholds.</li>
<li>[ ] Document drift responses.</li>
</ul>
<h3>Phase 4: Reproducible research</h3>
<ul>
<li>[ ] Record computational dependencies.</li>
<li>[ ] Preserve relevant model configurations.</li>
<li>[ ] Retain forecast input references.</li>
<li>[ ] Maintain model lineage.</li>
<li>[ ] Test forecast reproduction.</li>
<li>[ ] Document model retirement.</li>
</ul>
<hr />
<h2>17.18 Final Governance Principle</h2>
<p>The purpose of model governance is not to prevent experimentation.</p>
<p>Experimentation is essential to improving the EUR/USD Distribution Forecaster.</p>
<p>The purpose is to make experimentation controlled, measurable, reversible, and scientifically defensible.</p>
<p>A model should not become trusted because it is new, complex, or impressive.</p>
<p>It should earn its position through repeatable validation and continued monitoring.</p>
<p><strong>Every model must be able to explain what it is, what information it used, how it was evaluated, and why it deserves to remain in use.</strong></p>
