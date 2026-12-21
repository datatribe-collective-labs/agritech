### Relate: Regenerating Soil for the Future
Authors:
Matthew Utti,
Jana Lumi,
Kwabena Owusu Asante
### The problem: 
The soil we depend on to grow our food is running out.Every second, the world loses roughly four football fields of healthy soil. By 2050, an estimated 95% of Earth's land could be degraded (Save Soil / UNEP, 2024).
The primary driver is decades of intensive monoculture farming, planting the same crop on the same land season after season. Each harvest takes nutrients out, and a single crop puts little back. Over the years, the soil loses the organic matter and the living diversity of microbes, fungi and worms that keep it productive. Commercial farmers then lean harder on synthetic fertilisers to maintain yields, which can be expensive and doesn't rebuild what was lost.
Smallholder farmers with thin margins rarely send soil to a lab nor does an agronomist nearby choose what to plant  This is where Relate can work with farmers to provide relational planting information that is timely, relevant and localised.
Relate is a relational planting system technology, rooted in long-held land-based knowledge that scientists have only recently begun to study through the Western popularization of permaculture. This relational knowledge coupled with today’s digital technologies combines generational experience-based evidence with research-based evidence and live data. We apply this experience and data to farmers to offer:

- Suitable plants for a given location and soil conditions
- Plants that grow well together

The platform tracks footprints of plants that exercise mutual relationships with each other in terms of shared nutrient interdependence, pest repulsion, and shade provision for the soil.
The platform makes it practical by:

- Collecting open data on plants, soil, climate,weather and water for as many cities of farming settlement, from public sources,
- Scoring every crop in every city with a machine-learning model, and shows the reasons behind each score in human-readable language,
- Letting a farmer ask follow-up questions to a governed AI assistant that only explains what the data and model already spelt-out,

### System Design (Version 1)
<div align="center">
  <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/sys-design.png?raw=true" />
  <br>
   <sub><b>Airflow Orchestration</b></sub>
</div>
  <br>
  <br>

The archetectural design took a left-to-right story covering plant, soil, water, weather, and NASA data sources. It also includes Airflow in the orchestration layer which coordinates ingestion, scheduling, and movement of data into a PostgreSQL database. PostgreSQL provides the underlying data platform for subsequent transformation and analytical workflows. dbt(data build tool) manages the transformation layer, where ingested data undergoes crop compatibility modelling, data quality checks, and feature engineering. The resulting datasets are organised into feature tables that provide the inputs for the machine-learning pipeline. The machine learning model evaluates crop suitability and potential relationships between plants, producing scores along with associated insights to support planting decisions. The model outputs are exposed through an API layer, which acts as the communication interface between the machine-learning component and the user Interface. Upcloud ultimately provides the infrastructure for delivering the platform to potential farmers in the field through the user interface, where they could explore crop suitability assessments, understand the factors influencing model scores, and interact with the platform's governed conversational AI assistant for follow-through insights and accompanying explanations based on available data and model outputs.

<div align="center">
  <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/data-pipeline.png?raw=true" />
  <br>
   <sub><b>Data Pipeline</b></sub>
</div>
  <br>
  <br>
<div align="center">
  <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/nasa-pipeliune.png?raw=true" />
  <br>
   <sub><b>Nasa Data Ingestion</b></sub>
</div>
  <br>
  <br>

### Data Model

The model serves three kinds of readers from one lineage: 
1.  a REST API that interacts with the front-end such as plant profiles and companion crops requests,
2.  a machine-learning job that needs a flat, labelled table with a crop-by-city grain,
3.  and analysts who need a clean star schema for routine data querying and planting intelligence

<div align="center">
  <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/data_model.png?raw=true" />
  <br>
   <sub><b>Model Design</b></sub>
</div>
<br>
The ingestion phase pulls from 5 public data sources for information on plants, soil, water, and weather. NASA climate data covers a city's dominant climatic conditions over a 10-year period. This phase also collects information about the time of ingestion so any downstream
row can be traced to the load that produced it. The model also incorporates the dbt's Type 2 snapshots, which adds history and tracks how a city's soil values changed over time.
For the orchestration of data, Two Airflow DAGs handle data loading, separated by how frequently the underlying data changes as follows:

1. **Planting Intelligence Pipeline:** Runs daily at 06:00. It fetches plant, soil, weather, and water data in parallel, then logs a summary. Each task retries twice, with a five-minute delay between attempts. 

2. **NASA Climate History Pipeline:** Runs every Sunday at 03:00. It refreshes ten years of NASA POWER climate history, with a two-hour execution timeout. Since historical climate data changes slowly, weekly updates are sufficient. This also ensures that the model retraining scheduled for 09:00 on Sundays uses a refreshed climate dataset that had completed several hours earlier.

### Data Warehouse & Data Mart
 
The warehouse is a classic STAR schema with one fact table and six dimensions.
<br>
The fact table has a grain of one row per plant, while the dimension tables define entities like locations, plant species, dates, soil condition, water condition, and weather condition. 
The data mart which supports machine learning consists of 4 tables covering dominant annual features, seasonal features, planting features, and city suitability. It also supports the API with plant profiles as well as city companions derived from the haversine distance, which ranks cities per plant occurrence and keeps the nearest plant within 500 kilometers.
The model makes use of a defensive approach backed by 80 test cases across staging, intermediate, marts, warehouse, and seeds, and ensures that a failing test stops the build before bad data reaches the marts. The weekly model retrain begins with its own data
quality check for the right amount of cities, crops, no duplicates, and a fingerprint check that skips the run if the data remained the same as featured in the last training.
  <br>
  <br>
  
### MACHINE LEARNING: CROP SUITABILITY

Machine learning becomes crucial in making the system intelligent as the model learns from the crop-city compatibility established in the data mart.The following models were compared: RandomForestClassifier, LogisticRegression, KNeighborsClassifier and XGBClassifier. In all, RandomForestClassifier had the best accuracy at 64.8%, but couldn't handle the missing values. XGBClassifier became the preferred choice since it ticked all the boxes for handling missing values and sufficed for explainability, even though it emerged as the second-best accurate model. It scores every crop in every city based on distance proximity, ranks each one, and learns from the table using a leave-one-out strategy. The latest run used 1,886 rows, which equates to 46 cities that met the distance requirement multiplied by 41 total crops featured for the current phase.


  <div align="center">
  <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/ml%20system%20design.png?raw=true" />
  <br>
   <sub><b>Machine Learning Workflow</b></sub>
</div>
<br>
The model uses a leave-one-out strategy such that it trains on all cities except one that is being tested. This approach is viewed as stricter and more reliable unlike a random split, which would have let the model learn a city's climate from its neighbouring rows and deceptively look better than it truly is. Here, the scores are dependent on two simple baselines:

- **Popularity**: which measures how often the crop is recorded in other cities and 
- **trait fit**: representing the share of plain fit checks that the crop passes such as Ph values and growth degree days.
<br>
<div align="center">
  <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/ml%20leave%20one%20out.png?raw=true" />
  <br>
   <sub><b>Model's Leave One Out Strategy</b></sub>
</div>
<br>

### Model Explainability With SHAP (Shapely Adaptive Explanations)

The system does not only produce crop suitability scores; it also provides explanations for why a crop receives a score using SHAP. SHAP features as a tool which identifies  how individual input features influence the model's prediction.
Each feature contributes either positively or negatively to the final score as follows:
Positive contribution: pushes the predicted score higher.
Negative contribution: pulls the predicted score lower.
Base value: represents the model's starting prediction before individual feature contributions are applied.
Together, the base value and feature contributions explain the relevant model output to a potential farmer.


### Retraining & Serving Model Through MLOPS (Machine Learning Operations)

The system is designed to periodically update its machine learning model as new environmental data become available. Model retraining is automated through Apache Airflow and takes place every Sunday at 09:00, in the aftermath of the daily data pipeline runs at 06:00. It allows the retraining process to use the latest available soil, climate and other relevant data already loaded into the database. Here, the system is automated to build the model’s input table to ensure that the training data reflects the latest available information; then it checks if the data meets the minimum quality requirements such as:

- Sufficient numbers of cities and crops.
- No duplicate city-crop combinations.
- No mostly empty features.
- 
  <br>
<div align="center">
  <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/mlops%20workflow.png?raw=true" />
  <br>
   <sub><b>MLOPS Workflow</b></sub>
</div>
  <br>
Then, the system calculates a fingerprint of the training dataset and compares it with the fingerprint associated with the most recently deployed model. If the fingerprints match, then it means the data had not changed, so retraining is skipped to avoid resource wastage erupting from unnecessary retraining. But if the data passes the validation test and had changed, the system trains a model, evaluates it and applys two performance requirements checks:

- The new model must perform better than the strongest baseline.
- Its AUC must not be more than 0.03 below the currently deployed model's Area Under the Curve.
If either requirement fails, then the new model is automatically rejected and recorded. The Airflow task is then marked as failed, while the previously deployed model remains available.
Also, as a statistical safeguard, if the 95% confidence interval for the performance improvement includes zero, the system issues a warning and does not automatically reject the model, but indicates that the observed improvement may be due to chance.
The accepted model is published, and the system updates the crop suitability scores table and the explanations table.
<br>

### AI Layer

The AI layer incorporates transparency, security, a human in the loop, and governance in drilling into the explainable intelligence of the system's own result.


<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/ui-1.png?raw=true" width="100%" alt="Planting Intelligence landing page">
      <br>
      <strong>Landing Page</strong>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/ui-2.png?raw=true" width="100%" alt="Planting Intelligence explainability interface">
      <br>
      <strong>Explainability UI</strong>
    </td>
  </tr>
</table>

AI Governance is implemented to guide what the agent is allowed to touch, given the strict least privilege. It can only read the model's explanations and the data mart behind them, through read-only tools. It is not allowed to write data, run its own queries, or reach raw sources.
AI Security controls who gets in and how much they can use. It also has a gateway layer which checks who is asking and applies rate limits of 10 questions a minute and 50 a day. A daily budget of 200,000 tokens controls costs, and a kill switch turns the assistant off immediately once the budget is used up, though the app's results still work.
Guardrails work at four points, so a problem has to get past all of them:
- Input: the question is screened before the model sees it, for off-topic requests and attempts to hijack the assistant.
- Retrieval: the model only sees data returned by the approved tools.
- Action: every tool call is checked before it runs.
- Output: the final answer is verified against the data such that every number it quotes must match the app's facts. If one doesn't, the farmer sees the app's own result instead
<br>

### UpCloud Migration & Deployment

Relate platform was initially developed and tested locally using Docker Compose, with Airflow, dbt, and PostgreSQL running in separate containers. As the project progressed, the infrastructure had to be migrated to UpCloud to provide a more reliable deployment environment.
The system design had to be updated to cover for security, monitoring, alerts and AI governance.

### System Design (Version 2)
<div align="center">
  <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/system%20design%202.png?raw=true" />
  <br>
   <sub><b>System design (Enhanced)</b></sub>
</div>
  <br>


UpCloud was selected primarily for its EU data residency, predictable operating costs, and the flexibility to combine a managed database with a self-managed Linux server. The deployment was established in the Helsinki zone (FI-HEL2), using one cloud server (2 CPU, 8 GB RAM) and one managed PostgreSQL instance (2 CPU, 8 GB RAM, 10 GB storage).
The migration began with provisioning the managed PostgreSQL database and cloud server, followed by configuring their private network connection. SSH access and database connectivity were verified before installing the project’s dependencies. Since the default Ubuntu image came with Python 3.14, which was incompatible with Airflow 2.9.1, Python 3.11 was installed separately.
At this point, an architectural decision on the containerization, which comes with a trade-off but a manageable side-effect for the MVP, had to be made: Rather than retaining Docker on the server, the deployment adopted individual Python virtual environments for Airflow and dbt to reduce resource overhead given the limited budget and avoid dependency conflicts. Airflow was configured with its own metadata database for auditing, LocalExecutor for parallel task execution, and systemd services to ensure that applications restart after server reboots or failures.

<br>
<div align="center">
  <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/upcloud.png?raw=true" />
  <br>
   <sub><b>Upcloud Architecture</b></sub>
</div>
  <br>
Given that the infrastructural setup had reached an optimal level, the data pipelines and dbt transformations were migrated. Thereafter, the database schemas and seed tables were established, the different data layers built and tested, and historical NASA climate data loaded. The subsequent layers, including API, Machine Learning Model, AI assistant, and monitoring services, were subsequently deployed on the same server.

#### Challenges Encountered During Migration to Upcloud

During the migration, several configuration issues were encountered, including delayed private network availability, outdated container paths, missing database tables, and connection settings that could allow jobs to fall back to a local database. These were addressed through configuration adjustments and improved deployment checks. The soil data pipeline also exceeded its original 30-minute timeout, taking approximately 35 minutes to process 55 cities. Its timeout was consequently increased to 90 minutes due to the characteristic scalabilty that Upcloud supports.

  
#### Upcloud Support for Multi-User API Load Testing & Cost
A load test was conducted to assess the capacity of the deployment. At 20 and 100 simulated users, the API recorded no failures, with 95% of responses taking less than 80 milliseconds. At 500 simulated users, approximately 7% of requests failed because the database connection pool became exhausted. This led to the introduction of a 60-second cache for read-only responses, two API workers, an expanded connection pool, and a fast busy response when capacity is reached. 
The deployment demonstrates that Upcloud infrastructural can support for the platform's data engineering, machine learning, API, Machine Learning and AI assistant services at a fair price of 3.36 Euros daily.
  <br>
  
### Upcloud Supports Monitoring & Alerts
Prometheus and Grafana run on the UpCloud server to show the platform's performance status up to the minute. Prometheus checks the server, the API and the AI assistant every 15 seconds and keeps the numbers for 15 days to keep the server's main disk from filling up. 
  <br>
<div align="center">
  <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/grafana%20system.png?raw=true" />
  <br>
   <sub><b>Monitoring & Alert Workflow</b></sub>
</div>
  <br>
Grafana reads those stored numbers and draws them as live charts. A separate alert script checks the same numbers every minute and emails the configured recipients if something goes wrong.
  <br>
  <br>
<div align="center">
  <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/grafana_dashboard.png?raw=true" />
  <br>
   <sub><b>GRAFANA DASHBOARD MONITORING</b></sub>
</div>
  <br>
  <br>
<div align="center">
  <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/grafana_server_monitoring.png?raw=true" />
  <br>
   <sub><b>GRAFANA SERVER MONITORING</b></sub>
</div>
  <br>
  <br>
<div align="center">
  <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/grafana_api_monitoring.png?raw=true" />
  <br>
   <sub><b>GRAFANA API REQUEST MONITORING</b></sub>
</div>
  <br>
  <br>

<div align="center">
  <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/grafana_ai_monitoring.png?raw=true" />
  <br>
   <sub><b>GRAFANA AI & HUMAN IN THE LOOP MONITORING</b></sub>
</div>
  <br>
  <br>
  
### Cost and lessons learned

For the size of RELATE's infrastructure, UpCloud has been relatively cheap at about €3.36 a day for the whole workspace, including the managed database.

The latest Ubuntu LTS image ships Python 3.14, so some package versions needed adjusting. Since this is Linux, other Python versions can be installed alongside it, and Airflow runs in its own virtual environment for this reason.

UpCloud's managed PostgreSQL lets one you create several databases on one instance. We used this to keep Airflow's run history in a separate database, apart from the platform data in in production. This is to ensure that the orchestration layer can be tracked continuously.
