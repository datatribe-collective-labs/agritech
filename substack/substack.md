### System Design
<div align="center">
  <img src="https://github.com/datatribe-collective-labs/agritech/blob/main/images/sys-design.png?raw=true" />
  <br>
   <sub><b>Airflow Orchestration</b></sub>
</div>
  <br>
  <br>

System design (version 1): 

The initial design was a left-to-right story covering plant, soil, water, weather, and NASA data sources. It also includes Airflow in the orchestration layer, which coordinates ingestion, scheduling, and movement of data into a PostgreSQL database. PostgreSQL provides the underlying data foundation for subsequent transformation and analytical workflows. dbt(data build tool) manages the transformation layer, where ingested data undergoes crop compatibility modelling, data quality checks, and feature engineering. The resulting datasets are organised into feature tables that provide the inputs for the machine-learning pipeline. The model evaluates crop suitability and potential relationships between plants, producing scores and associated insights to support planting decisions. The model outputs are exposed through an API layer, which acts as the communication interface between the machine-learning component and the UI (User Interface). Upcloud ultimately provides the infrastructure for delivering the platform to potential farmers in the field through the UI, where they could explore crop suitability assessments, understand the factors influencing model scores, and interact with the platform's governed conversational AI assistant for follow-through insights with accompanying explanations based on available data and model outputs.
