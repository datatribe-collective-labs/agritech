# RELATE | Relational Planting Technologies

[![CI](https://github.com/datatribe-collective-labs/agritech/actions/workflows/ci.yml/badge.svg)](https://github.com/datatribe-collective-labs/agritech/actions/workflows/ci.yml)

> **RELATE in one sentence:** a data and AI platform that helps farmers choose which plants to grow *together*. It gathers public information on plants, soil, weather and water, scores how suitable crops are for a place, and shows the reasons behind each score.

---

## How to read this README

This page is built in layers, so you can stop at whatever depth suits you. Nothing is hidden to keep it from you. It is folded away so the page stays easy to move through.

| Marker | Level | What you get |
|---|---|---|
| 🌱 **Level 1** | The idea | Plain language, no jargon. Always visible. |
| 🌿 **Level 2** | How it fits together | Pictures, analogies and diagrams. A few tool names appear, each explained. |
| 🌳 **Level 3** | Under the hood | Technical detail, numbers and settings. Folded inside click-to-open sections. |

**How the folding works:** a line with a small triangle (▸) is a click-to-open section. Click it to open, click again to close. Open as many as you like.

**Choose your path**

| If you are... | Start here, then go as deep as you like |
|---|---|
| Curious, or a farmer or community member | [The idea in one minute](#the-idea-in-one-minute) → [The platform at a glance](#the-platform-at-a-glance) → [Check your understanding](#check-your-understanding) |
| A designer or researcher | [Follow the data](#follow-the-data-system-design) → [The data model](#the-data-model) → [Explaining the scores with SHAP](#explaining-the-scores-with-shap) |
| A developer or data person | Open the 🌳 sections everywhere, then [Retraining and serving the model](#retraining-and-serving-the-model) and [Moving to UpCloud](#moving-to-upcloud-deployment) |
| A funder or partner | [Values and governance](#values-and-governance) → [Business plan](#business-plan) → the cost and load test in [Moving to UpCloud](#moving-to-upcloud-deployment) |

> [!TIP]
> **Stuck on a word?** Every technical term is explained in the [Glossary](#glossary) at the end. You don't need to memorise tool names. What each one *does* matters more than what it's called.

> [!NOTE]
> **Learn by doing:** look for **Try it** and **Pause and predict** boxes. They ask you to sketch, guess or click before you read the answer.

---

## Values and governance

🌱 **In plain words:** before the technology, there are agreements about how the project should behave: who carries financial risk, who controls the data, and why the platform is built for human-sized, local contexts rather than for extraction.

This project operates from a place that couples localised market trade with human and ecological stewardship:

* **[VALUES_AND_GOVERNANCE](./docs/values_and_governance.md)** — Our shared understanding of financial risk, data sovereignty, and designing for human-scale context over extractive scale.

<details>
<summary>🌿 <b>What does "data sovereignty" mean here?</b></summary>

<br>

In plain words: who gets to decide how data about people and land is stored, used and shared. You will see one practical sign of this later: the platform is hosted in the EU (Helsinki), chosen partly for *EU data residency*, meaning the data stays in EU jurisdiction. The full thinking is in the values document linked above.

</details>

## Business plan

* **[BUSINESS PLAN](./docs/business_plan.md)**

---

## The idea in one minute

🌱 **Level 1**

- **The problem:** healthy soil is disappearing, largely because the same crop is grown on the same land season after season.
- **The approach:** look at how plants *relate to each other and to their place*, and use that to support better pairing choices.
- **What this platform does:** it brings together public data on plants, soil, weather and water, uses machine learning to score how suitable crops are for a city, and explains the score in terms a farmer can follow.
- **Who it is for:** farmers in the field, reached through a simple screen and a chat assistant.

### Agricultural Planting Intelligence Platform

<details>
<summary>🌿 <b>The original technical summary (open when you're ready for the jargon)</b></summary>

<br>

A Data & AI intelligence pipeline that focuses on relational planting to help farmers with paired-planting choices for soil preservation. It collects plant, soil, weather, and water data from public APIs, orchestrated by Apache Airflow and stores data in a dockerized PostgreSQL database environment. The solution integrates data engineering, analytics, feature engineering, ML/AI infrastructures, delivered through a backend feature and a user-friendly frontend interface.

*Every term in that paragraph is explained step by step further down, and in the [Glossary](#glossary).*

</details>

---

## Why this exists

🌱 **Level 1**

> Every second, the world loses roughly four football fields of healthy soil. By 2050, an estimated 95% of Earth's land could be degraded (Save Soil / UNEP, 2024).

The main driver is decades of intensive **monoculture** farming: growing the same crop on the same land, season after season. That strips the soil of the organic matter and biological diversity that keep it productive.

## What relational planting means

🌱 **Level 1**

Plants affect each other and the ground they share: through shade, water, soil nutrients, pests and more. **Relational planting** puts those *relationships* first. The question is not only "what is this plant?" but "what does this plant give to, and ask of, its neighbours and its place?"

You may also hear it called **companion planting** or **mixed planting** (growing several crops together on the same land). The words differ between places and farming traditions. The attention to relationships is the same.

---

## The platform at a glance

🌿 **Level 2**

The platform is a chain. Information enters on the left, is prepared and learned from in the middle, and reaches a farmer's screen on the right.

```mermaid
flowchart LR
  A["Public data sources: plants, soil, water, weather, NASA climate"] --> B["Scheduler: Apache Airflow"]
  B --> C[("Database: PostgreSQL")]
  C --> D["Cleaning and checking: dbt"]
  D --> E["Feature tables"]
  E --> F["Machine learning model: crop suitability scores"]
  F --> G["API"]
  G --> H["Screen for farmers plus chat assistant"]
```

**The same chain, as a kitchen.** Analogies are a memory aid, not a technical definition.

| Stage | What it does, in plain words | Tool you'll see named | Think of it as... |
|---|---|---|---|
| Sources | Public datasets on plants, soil, water, weather and NASA climate | Public APIs | The farms and markets the ingredients come from |
| Scheduling | Runs each task at the right time and tries again if something fails | Apache Airflow | The kitchen timetable, and the person who keeps to it |
| Storage | Keeps all collected data in organised tables | PostgreSQL | The pantry |
| Preparing | Cleans, checks and reshapes raw data | dbt | The prep station |
| Learning | Finds patterns in past records and scores crop suitability | Machine learning (XGBoost) | A cook who has seen many past meals |
| Explaining | Shows which inputs pushed a score up or down | SHAP | The cook explaining why the dish works |
| Serving | Passes results to the screen | API | The serving hatch |
| The screen | What a farmer sees and chats with | User interface, AI assistant | The table and the menu |
| Housing | The computers everything runs on, in Helsinki | UpCloud | The building and its utilities |
| Watching | Live dashboards and email alerts | Prometheus, Grafana | The gauges and the smoke alarm |

---

## Follow the data: system design

🌿 **Level 2**

> [!TIP]
> **Try it, before you open anything.** Take a piece of paper and draw a left-to-right line. On the far left write *"a satellite and weather station record the climate"*. On the far right write *"a farmer sees a score and the reasons for it"*. Now sketch the boxes you think need to sit in between. Then open the eight steps below and compare. Where did your sketch differ? That gap is where the learning is.

The original design was a left-to-right story. Open each step in turn.

<details>
<summary><b>Step 1 · Gather the data</b> — where the information comes from</summary>

<br>

**In plain words:** the platform collects public information about plants, soil, water and weather, plus long-run NASA climate data.

<details>
<summary>🌳 Under the hood</summary>

<br>

Data comes from public APIs. The ingestion phase pulls from 5 public sources:

| Source | What it provides |
|---|---|
| GBIF | Plant sightings |
| ISRIC WoSIS | Soil near each city |
| NASA POWER | 10-year climate |
| Open-Meteo | Water balance |
| OpenWeatherMap | Current weather |

Each load also records the time of ingestion, so any later row can be traced back to the load that produced it.

</details>

</details>

<details>
<summary><b>Step 2 · Schedule the work</b> — who decides what runs when</summary>

<br>

**In plain words:** a scheduler runs the collecting tasks automatically, at set times, and moves the data into the database. Like a timetable that also retries if something goes wrong.

<details>
<summary>🌳 Under the hood</summary>

<br>

Apache Airflow sits in the *orchestration layer*. It coordinates ingestion, scheduling, and movement of data into the PostgreSQL database. The exact schedules, with screenshots of Airflow itself, are in [The data model](#the-data-model).

</details>

</details>

<details>
<summary><b>Step 3 · Store it</b> — the pantry</summary>

<br>

**In plain words:** everything collected goes into one organised database, which every later step reads from.

<details>
<summary>🌳 Under the hood</summary>

<br>

PostgreSQL provides the underlying data foundation for the transformation and analytical workflows that follow.

</details>

</details>

<details>
<summary><b>Step 4 · Clean, check and prepare</b> — the prep station</summary>

<br>

**In plain words:** raw data is messy. This step tidies it, checks it for problems, and works out the useful measurements the model will learn from.

<details>
<summary>🌳 Under the hood</summary>

<br>

dbt (data build tool) manages the transformation layer. Ingested data goes through crop compatibility modelling, data quality checks, and *feature engineering* (turning raw data into measurements that help a model learn).

</details>

</details>

<details>
<summary><b>Step 5 · Package it for learning</b> — prepared ingredients</summary>

<br>

**In plain words:** the cleaned data is arranged into ready-to-use tables, one per kind of question the model needs to answer.

<details>
<summary>🌳 Under the hood</summary>

<br>

The resulting datasets are organised into *feature tables*, which provide the inputs for the machine-learning pipeline.

</details>

</details>

<details>
<summary><b>Step 6 · Learn and score</b> — the taste-tester</summary>

<br>

**In plain words:** the model looks at what it has learned from past records and gives each crop a suitability score for each place, together with insights into why.

<details>
<summary>🌳 Under the hood</summary>

<br>

The model evaluates crop suitability and potential relationships between plants, producing scores and associated insights to support planting decisions. See [Machine learning: crop suitability](#machine-learning-crop-suitability).

</details>

</details>

<details>
<summary><b>Step 7 · Pass the results along</b> — the serving hatch</summary>

<br>

**In plain words:** the model can't talk to a screen directly. A go-between takes the results and hands them over in a form the screen understands.

<details>
<summary>🌳 Under the hood</summary>

<br>

The model outputs are exposed through an API layer, which acts as the communication interface between the machine-learning component and the UI (User Interface).

</details>

</details>

<details>
<summary><b>Step 8 · Reach the farmer</b> — the table and the menu</summary>

<br>

**In plain words:** farmers can explore crop suitability assessments, see which factors shaped a score, and ask follow-up questions of a chat assistant. Its answers come with explanations based on available data and model outputs.

<details>
<summary>🌳 Under the hood</summary>

<br>

UpCloud provides the infrastructure that delivers the platform to potential farmers in the field through the UI. The platform's *governed* conversational AI assistant handles follow-through insights. "Governed" signals that it works within rules set by the project. See [Values and governance](#values-and-governance), and the AI and human-in-the-loop dashboard under [Monitoring and alerts](#monitoring-and-alerts).

</details>

</details>

<details>
<summary>🌿 <b>See the original system design diagram</b></summary>

<br>

<div align="center">
  <a href="images/sys-design.png"><img alt="Initial system design: weather, plant and soil data sources feed Airflow, PostgreSQL and dbt inside a Docker boundary, then feature tables, plant compatibility modelling, an API, UpCloud hosting and a user interface, with an ML deployment and monitoring loop below." src="images/sys-design.png" /></a>
  <br>
   <sub><b>SYSTEM DESIGN (initial design)</b> · <a href="images/sys-design.png">open full size</a></sub>
</div>
<br>

**What you're looking at:** the *initial* design, read left to right. Data sources (weather, plants, soil) flow into a box labelled Docker containerisation. Inside it, Airflow organises the flow, PostgreSQL stores the data, and dbt transforms and checks it. Feature tables feed the plant compatibility model, which is served through an API, hosted on UpCloud, and reached through the user interface. A loop labelled ML deployment and monitoring sits underneath.

> [!NOTE]
> **Two things to know when reading it.** Docker appears here because the platform was first built locally with Docker Compose. The UpCloud server later dropped it (see [Moving to UpCloud](#moving-to-upcloud-deployment)). And this diagram groups the sources as weather, plants and soil. The five named public sources are in [Step 1](#follow-the-data-system-design) and in the [data model diagram](#the-data-model).

**Compare it with your sketch** from the *Try it* box above. What did you put in the middle that the diagram has, or doesn't?

<details>
<summary>🌳 <b>Read the diagram as text</b></summary>

<br>

1. **Data sources:** Weather, Plants, Soil.
2. **Data flow orchestration:** Airflow.
3. **Data storage:** PostgreSQL.
4. **Data transformation, quality checks, feature engineering:** dbt.
5. **Feature tables.**
6. **Plant compatibility modelling:** machine learning.
7. **Model serving:** API.
8. **App hosting:** UpCloud.
9. **UI interactivity:** the user interface.
10. **Machine Learning (ML) deployment and monitoring:** a cycle of ML and Ops, linked to the API.

Everything from Airflow onward sits inside the box labelled Docker containerisation.

</details>

</details>

---

## The data model

🌱 **Level 1:** the same information is needed in three different shapes, the way one harvest might be prepared differently for a market stall, a kitchen and an archive. The data model is how that is done *without* losing track of where anything came from.

🌿 **Level 2**

| Who uses the data | What they need | How it is shaped for them |
|---|---|---|
| A **REST API** (the go-between for the screen) | Fast, simple lookups, such as plant profiles and companion crops | Lookup tables of plant profiles and city companions |
| A **machine-learning job** | One flat, labelled table with a *crop-by-city grain* | A single flat table |
| **Analysts** | A clean structure for routine querying and planting intelligence | A **star schema** |

All three are built from one lineage: every table can be traced back to the load that produced it.

> [!TIP]
> **Pause and predict.** The *grain* of a table is what one row stands for. If the machine-learning table has a crop-by-city grain, and the latest run covered 46 cities and 41 crops, how many rows would it have?
>
> <details>
> <summary>Check your answer</summary>
>
> 46 × 41 = **1,886 rows**, one for every crop in every city. That is exactly the figure in the latest run, described in the machine learning section below.
>
> </details>

**From raw to ready: four layers.** dbt runs these four layers, with tests at each step.

| Layer | In the diagram | In plain words |
|---|---|---|
| 1 Staging | Copy and rename | A first tidy copy of the raw data |
| 2 Intermediate | Clean and join | Cleaning it and bringing the sources together |
| 3 Marts | Shaped for one purpose | Ready-made tables, one for each job (the model, the API) |
| 4 Warehouse | The star schema for analysts | Organised for people who ask their own questions |

<details>
<summary>🌿 <b>Open the data model diagram</b></summary>

<br>

<div align="center">
  <a href="images/data_model.png"><img alt="Data model: five public sources load into PostgreSQL raw tables, dbt builds four layers (staging, intermediate, marts, warehouse), the marts feed the API and the model table, and the warehouse star schema of one fact table and six dimensions serves analysts." src="images/data_model.png" /></a>
  <br>
   <sub><b>Model Design</b> · <a href="images/data_model.png">open full size</a></sub>
</div>
<br>

**What you're looking at:** a top-to-bottom map from raw data to the three kinds of reader. Five public sources are loaded by Airflow into PostgreSQL as raw tables. dbt builds the four layers. From the marts layer come the tables for the API and the table the model learns from. The warehouse is the star schema, with one fact table in the middle and six dimension tables around it, and analysts use it at the bottom.

> [!TIP]
> **Try it.** Find the numbers **500** and **100** in the diagram. One is how far a plant sighting can be from a city and still be linked to it (500 km). The other is how close a record must be to label a crop-and-city row as 1 (100 km). Which is which?
>
> <details>
> <summary>Check your answer</summary>
>
> **500 km** appears on the fact table: each plant sighting is linked to the nearest city within 500 km. **100 km** appears on the model table, `mart_species_city_suitability`: the label is 1 when the crop was seen within 100 km.
>
> </details>

<details>
<summary>🌳 <b>Read the diagram as text</b></summary>

<br>

1. **Five sources:** GBIF (plant sightings), ISRIC WoSIS (soil near each city), NASA POWER (10-year climate), Open-Meteo (water balance), OpenWeatherMap (current weather).
2. **Airflow loads each source into PostgreSQL** as raw tables.
3. **dbt runs four layers, with tests at each step:** 1 Staging (copy and rename), 2 Intermediate (clean and join), 3 Marts (shaped for one purpose), 4 Warehouse (the star schema for analysts).
4. **From the marts layer** (built from staging, intermediate and the trait seeds):
   - **API marts:** plant profiles and companion pairs, read by the Planting API.
   - **Model table** `mart_species_city_suitability`: one row per crop and city. Label: crop seen within 100 km.
5. **Warehouse star schema, one fact table and six dimensions.** The fact table `fact_planting_observations` holds one row per plant sighting, linked to the nearest city within 500 km. The dimensions are `dim_location` (city, climate zone), `dim_species` (crop traits), `dim_date` (day, month, season), `dim_soil_condition` (pH band, fertility), `dim_weather_condition` (heat stress, frost risk) and `dim_water_condition` (irrigation urgency).
6. **Analysts and BI:** ad-hoc SQL on the star schema, for questions like "which crops are seen in cities with this soil?", plus the history of soil and species changes from the Type 2 snapshots. A BI tool or semantic layer can sit here.

</details>

</details>

<details>
<summary>🌳 <b>Where the data comes from, and how changes are remembered</b></summary>

<br>

The ingestion phase pulls from 5 public sources for information on plants, soil, water, and weather (listed in [Step 1](#follow-the-data-system-design)). Airflow loads each one into PostgreSQL as raw tables. NASA climate data covers a city's main climatic conditions over a 10-year period. This phase also records the time of ingestion, so any downstream row can be traced to the load that produced it.

The model also incorporates **Type 2 snapshots**. In plain words: instead of overwriting an old value, a new dated record is added, so there is a history of how a city's soil values changed over time.

</details>

<details>
<summary>🌳 <b>The two schedules (two Airflow DAGs), with screenshots</b></summary>

<br>

A **DAG** is a workflow: a set of tasks with a fixed order that never loops back. Two Airflow DAGs handle data loading, separated by how often the underlying data changes.

| When | What runs | Name in Airflow | Notes |
|---|---|---|---|
| Every day, 06:00 | **Planting Intelligence Pipeline** | `planting_intelligence_pipeline` | Fetches plant, soil, weather and water data in parallel, then logs a summary. |
| Every Sunday, 03:00 | **NASA Climate History Pipeline** | `planting_nasa_historical` | Refreshes ten years of NASA POWER climate history. |
| Every Sunday, 09:00 | **Model retraining** | | Described in [Retraining and serving the model](#retraining-and-serving-the-model). |

**1. Planting Intelligence Pipeline.** Each task *retries* twice, with a five-minute delay between attempts. *Catchup* is disabled, which prevents a restart from triggering a flood of historical runs.

**2. NASA Climate History Pipeline.** It has a two-hour execution *timeout*. Since historical climate data changes slowly, weekly updates are sufficient. This also ensures that the model retraining scheduled for 09:00 on Sundays uses a refreshed climate dataset that completed several hours earlier.

**Reading the schedule column.** Airflow writes schedules in *cron* format: five fields for minute, hour, day of the month, month and day of the week. So `0 6 * * *` means "minute 0 of hour 6, every day" (06:00 daily), and `0 3 * * 0` means "03:00 every Sunday" (day 0 is Sunday).

**See it in Airflow itself**

<div align="center">
  <a href="images/airflow.png"><img alt="Airflow home screen listing two DAGs, planting_intelligence_pipeline on schedule 0 6 * * * and planting_nasa_historical on schedule 0 3 * * 0, with owner, tags, run counts, last run and next run." src="images/airflow.png" /></a>
  <br>
   <sub><b>Airflow Orchestration</b> · <a href="images/airflow.png">open full size</a></sub>
</div>
<br>

**What you're looking at:** Airflow's home screen, listing the platform's two DAGs. For each you can see the owner (`planting_team`), its tags, the schedule, when it last ran and when it is next due. The coloured circles count runs by status: dark green for succeeded, light green for running, red for failed. The blue banner at the top confirms the NASA DAG was triggered by hand.

> [!TIP]
> **Try it.** In the Schedule column, find `0 6 * * *` and `0 3 * * 0`. Which DAG runs every day, and which only on Sundays?
>
> <details>
> <summary>Check your answer</summary>
>
> `planting_intelligence_pipeline` runs every day at 06:00. `planting_nasa_historical` runs every Sunday at 03:00.
>
> </details>

<div align="center">
  <a href="images/data-pipeline.png"><img alt="Airflow grid and graph views of planting_intelligence_pipeline: a start task fans out to four parallel fetch tasks (weather, plants, soil, water), which all join at log_summary." src="images/data-pipeline.png" /></a>
  <br>
   <sub><b>Data Pipeline</b> · <a href="images/data-pipeline.png">open full size</a></sub>
</div>
<br>

**What you're looking at:** the daily pipeline for the 9 August run. On the right (the *graph view*), a `start` task fans out into four fetch tasks (`fetch_weather`, `fetch_plants`, `fetch_soil`, `fetch_water`) that run side by side, then all join at `log_summary`. On the left (the *grid view*), each column is one run and each row is one task. Green means succeeded and red means failed. One unusually tall bar marks a single run that took far longer than the others.

> [!TIP]
> **Try it.** In the graph, trace the lines out from `start`. How many tasks run at the same time, and which task has to wait for all of them?
>
> <details>
> <summary>Check your answer</summary>
>
> **Four** fetch tasks run in parallel (plants, soil, weather, water). **`log_summary`** waits for all four before it runs.
>
> </details>

<div align="center">
  <a href="images/nasa-pipeliune.png"><img alt="Airflow grid and graph views of planting_nasa_historical: a single task, fetch_nasa_power, shown as successful." src="images/nasa-pipeliune.png" /></a>
  <br>
   <sub><b>Nasa Data Ingestion</b> · <a href="images/nasa-pipeliune.png">open full size</a></sub>
</div>
<br>

**What you're looking at:** the weekly NASA pipeline for the 26 July run. It has just one task, `fetch_nasa_power`, which is a *PythonOperator* (a task that runs a piece of Python code) and shows as successful. The three bars on the left show how long recent runs took, the longest about 6 minutes 29 seconds.

</details>

<details>
<summary>🌳 <b>The warehouse: a star schema</b></summary>

<br>

The warehouse is a classic **star schema** with one fact table and six dimensions. Picture a hub with six spokes. The hub (the **fact table**) holds the measurements. The spokes (the **dimension tables**) describe what, where and when.

The fact table, named `fact_planting_observations` in the diagram, has a grain of one row per plant sighting, linked to the nearest city within 500 km. The dimension tables define entities like locations, plant species, dates, soil condition, water condition, and weather condition:

| Dimension | What it holds |
|---|---|
| `dim_location` | City, climate zone |
| `dim_species` | Crop traits |
| `dim_date` | Day, month, season |
| `dim_soil_condition` | pH band, fertility |
| `dim_weather_condition` | Heat stress, frost risk |
| `dim_water_condition` | Irrigation urgency |

Analysts use the star schema for ad-hoc SQL, such as "which crops are seen in cities with this soil?", and for the history of soil and species changes from the Type 2 snapshots. The diagram notes that a BI tool or semantic layer can sit on top.

</details>

<details>
<summary>🌳 <b>The data mart: ready-made tables for the model and the API</b></summary>

<br>

A **data mart** is a smaller set of tables built for one particular purpose.

- **The mart that supports machine learning** has 4 tables: main annual features, seasonal features, planting features, and city suitability. The table the model learns from is `mart_species_city_suitability`: one row per crop and city, labelled by whether the crop was seen within 100 km.
- **It also supports the API** with plant profiles as well as city companions (the diagram calls these plant profiles and companion pairs, read by the Planting API). City companions are derived from the **haversine distance** (the straight-line distance between two points on the Earth's surface), which ranks cities per plant occurrence and keeps the nearest plant within 500 kilometres.

Marts are built from the staging and intermediate layers and the *trait seeds*.

</details>

<details>
<summary>🌳 <b>The safety net: tests that stop bad data</b></summary>

<br>

The model makes use of a defensive approach: more than 80 generic tests across staging, intermediate, marts, warehouse, and seeds. Tests run at each step of the four layers. A failing test stops the build before bad data reaches the marts.

The weekly model retrain begins with its own data health check for the right number of cities and crops and for duplicates, plus a *fingerprint* check that skips the run if nothing changed.

*(Staging, intermediate, marts and seeds are the stages data passes through, from raw to ready-to-use. See the [Glossary](#glossary).)*

</details>

---

## Machine learning: crop suitability

🌱 **Level 1:** the model learns from past plant records. It scores every crop in every city, then ranks the crops inside each city.

> [!IMPORTANT]
> **Read this before the numbers.** A label of `0` means *no record was found*. It does **not** mean the crop can't grow there. The model learns where records exist, which is not the same as where something could thrive.

🌿 **Level 2: how it learns, in five steps**

1. **Build one table.** One row for every crop in every city. The latest run used **1,886 rows**, which equates to **46 cities multiplied by 41 crops**.
2. **Label each row.** A row gets a `1` when a **GBIF** plant record (a public biodiversity record) shows the crop within **100 km** of the city, and a `0` otherwise. About **16.6%** of rows are labelled 1, signalling areas where a record was taken as represented in the source data.
3. **Compare four methods.** RandomForestClassifier, LogisticRegression, KNeighborsClassifier and XGBClassifier.
4. **Choose one.** XGBClassifier.
5. **Test it fairly.** Using a leave-one-out approach (below).

<details>
<summary>🌳 <b>Why was the second-most-accurate model chosen?</b></summary>

<br>

RandomForestClassifier had the best accuracy, at **64.8%**, but couldn't handle missing values. XGBClassifier became the preferred choice since it ticked all the boxes for handling missing values and explainability, even though it emerged as the second-best accurate model.

In plain words: the project needed a model that copes with gaps in the data and can explain its scores, not only one that scores slightly higher on a single measure.

</details>

<details>
<summary>🌿 <b>Open the machine learning workflow diagram</b></summary>

<br>

<div align="center">
  <a href="images/ml%20system%20design.png"><img alt="Machine learning workflow diagram" src="images/ml%20system%20design.png" /></a>
  <br>
   <sub><b>Machine Learning Workflow</b> · <a href="images/ml%20system%20design.png">open full size</a></sub>
</div>
<br>

</details>

### Testing fairly: leave one city out

🌿 **Level 2:** imagine learning about every city except one, then being asked to predict that one. That is the idea. The model trains on all other cities and never sees the data from the city being tested.

<details>
<summary>🌳 <b>Why this is stricter, and what "baseline" means</b></summary>

<br>

This approach is viewed as stricter than a random split, which would let the model learn a city's climate from its neighbouring rows and look better than it truly is.

A **baseline** is a simple benchmark the model has to beat. The model's scores are compared against two:

- **Popularity:** how often the crop is recorded in other cities.
- **Trait fit:** the share of plain fit checks that the crop passes.

</details>

<details>
<summary>🌿 <b>Open the leave-one-out diagram</b></summary>

<br>

<div align="center">
  <a href="images/ml%20leave%20one%20out.png"><img alt="Leave-one-out diagram: 46 rounds, each holding out one city, highlighted, and scoring it while the other cities are used for training. The first 10 of 46 cities are shown." src="images/ml%20leave%20one%20out.png" /></a>
  <br>
   <sub><b>Model's Leave One Out Strategy</b> · <a href="images/ml%20leave%20one%20out.png">open full size</a></sub>
</div>
<br>

**What you're looking at:** each row is one round of testing. In round 1, the first city (shaded blue) is held out and scored, and the other cities are used for training. In round 2, the second city is held out, and so on through round 46. Only the first 10 of the 46 cities are drawn.

> [!TIP]
> **Try it.** Trace the blue box down the rows with your finger. It moves one place each round. After round 46, how many times has each city been the unseen one?
>
> <details>
> <summary>Check your answer</summary>
>
> Exactly **once** each. Every city gets a turn as the one the model has never seen.
>
> </details>

</details>

---

## Explaining the scores with SHAP

🌱 **Level 1:** the system does not only produce crop suitability scores. It also shows *why* a crop received a particular score.

🌿 **Level 2:** picture a tug of war. The score starts at a baseline, then each input tugs it up or down.

| Piece | What it means |
|---|---|
| **Base value** | The model's starting prediction, before individual inputs are applied |
| **Positive contribution** | An input that pushes the predicted score higher |
| **Negative contribution** | An input that pulls the predicted score lower |

Together, the base value and the contributions explain the model's output to a potential farmer.

<details>
<summary>🌳 <b>What SHAP stands for</b></summary>

<br>

SHAP stands for **SHapley Additive exPlanations**. It identifies how individual input features influence the model's prediction.

</details>

> [!IMPORTANT]
> **An important limitation of SHAP.** SHAP only highlights *how the model arrived at a prediction*. It does not establish the actual biological reasons why a crop grows well in a particular environment. A reason shown by SHAP is a pattern in the data, not a proven cause in the soil.

---

## Retraining and serving the model

🌱 **Level 1:** the model is refreshed every week as new data arrives, but a new model only replaces the one in use if it clears several checks. If it doesn't, the previous model stays in place.

🌿 **Level 2:** this is the weekly decision path. Follow it with your finger.

```mermaid
flowchart TD
  A["Sunday 09:00: build the training table"] --> B{"Data health check passed?"}
  B -->|No| X["Stop: nothing changes"]
  B -->|Yes| C{"Has the data changed since the deployed model was trained?"}
  C -->|No| S["Stop quietly: no new data"]
  C -->|Yes| D["Train and evaluate a new model"]
  D --> E{"Beats the strongest baseline, and AUC no more than 0.03 below the deployed model?"}
  E -->|No| R["Reject and record it, mark the task failed, keep the previous model"]
  E -->|Yes| F{"Does the 95% confidence interval for the improvement include zero?"}
  F -->|Yes| W["Warn that the improvement may be chance, but do not reject"]
  F -->|No| P["Publish the model"]
  W --> P
  P --> U["Update the crop suitability scores table and the explanations table"]
```

> [!TIP]
> **Pause and predict.** Suppose a new model finishes training but performs *worse* than the one currently in use. What do you think the system does?
>
> <details>
> <summary>Check your answer</summary>
>
> The new model is automatically **rejected and recorded**, the Airflow task is marked as **failed**, and the previously deployed model **remains available**.
>
> </details>

<details>
<summary>🌳 <b>The details: schedule, health check, fingerprint, and the two requirements</b></summary>

<br>

**Schedule.** *MLOps* (Machine Learning Operations) means running a model reliably over time. The system is designed to periodically update its machine learning model as new environmental and other data become available. Retraining is automated through Apache Airflow and takes place every Sunday at 09:00, in the aftermath of the daily data pipeline runs at 06:00. That lets it use the latest soil, climate and other data already loaded into the database. The system builds the model's input table so that the training data reflects the latest available information.

**Health check.** Then it checks that the data meets minimum requirements:

- Sufficient numbers of cities and crops.
- No duplicate city-crop combinations.
- No mostly empty features.
- Both outcome classes are represented in the training labels.

**Fingerprint.** The system calculates a *fingerprint* of the training dataset and compares it with the fingerprint of the most recently deployed model. If they match, the data hasn't changed, so retraining is skipped instead of unnecessarily rebuilding the model.

**Two requirements.** If the data passes validation and has changed, the system trains and evaluates a new model, applying two performance requirements:

- The new model must perform better than the strongest baseline.
- Its **AUC** (Area Under the Curve) must not be more than 0.03 below the currently deployed model's AUC.

If either requirement fails, the new model is automatically rejected and recorded, and the Airflow task is marked as failed, while the previously deployed model remains available.

**A statistical safeguard.** If the **95% confidence interval** for the performance improvement includes zero, the system issues a warning and does not automatically reject the model, but indicates that the observed improvement may be due to chance.

**Publishing.** The accepted model is published, and the system updates the crop suitability scores table and the explanations table.

</details>

<details>
<summary>🌿 <b>Open the MLOps workflow diagram</b></summary>

<br>

<div align="center">
  <a href="images/mlops%20workflow.png"><img alt="Flowchart titled 'A bad retrain never reaches farmers': Sunday 09:00 rebuild the input table, check the data is healthy, check it changed, train and test with one city held out at a time, then a gate that either publishes new scores or rejects the model and keeps the old one." src="images/mlops%20workflow.png" /></a>
  <br>
   <sub><b>MLOPS Workflow</b> · <a href="images/mlops%20workflow.png">open full size</a></sub>
</div>
<br>

**What you're looking at:** the weekly retrain as a flowchart titled *A bad retrain never reaches farmers*. Follow the arrows from Sunday 09:00. At each diamond, **no** leads to a stop: if the data isn't healthy, nothing changes, and if it hasn't changed, it stops quietly. If both checks pass, the model is trained and tested, one city held out at a time. The **gate** at the end is the two performance requirements described above. Pass, and the new scores go live. Fail, and the model is rejected, the old model stays live, and the Airflow task turns red.

</details>

---

## Moving to UpCloud: deployment

🌱 **Level 1:** the platform was first built and tested on a local setup, then moved to a hosted environment in Helsinki to make it more reliable. It runs on modest infrastructure at a cost of **€3.36 per day**.

🌿 **Level 2**

| | Where it started | Where it runs now |
|---|---|---|
| Setup | Docker Compose, with Airflow, dbt and PostgreSQL in separate containers | UpCloud, Helsinki zone (FI-HEL2) |
| Computers | A local machine | One cloud server (2 CPU, 8 GB RAM) and one managed PostgreSQL instance (2 CPU, 8 GB RAM, 10 GB storage) |

**Why UpCloud?** Primarily for its EU data residency, predictable operating costs, and the flexibility to combine a managed database with a self-managed Linux server.

<details>
<summary>🌳 <b>The migration, step by step</b></summary>

<br>

1. Provision the managed PostgreSQL database and the cloud server.
2. Configure their private network connection.
3. Verify SSH access and database connectivity.
4. Install the project's dependencies. The default Ubuntu image came with Python 3.14, which was incompatible with Airflow 2.9.1 (it supports Python 3.8 to 3.11), so Python 3.11 was installed separately.
5. Migrate the data pipelines and dbt transformations.
6. Establish the database schemas and seed tables, build and test the different data layers, and load the historical NASA climate data.
7. Deploy the remaining layers on the same server: the API, the machine-learning model, the AI assistant, and monitoring services.

</details>

<details>
<summary>🌳 <b>A decision with a trade-off: no Docker on the server</b></summary>

<br>

At this point an architectural decision had to be made, one that comes with a trade-off but a manageable side-effect for the MVP. Rather than keeping Docker on the server, the deployment adopted individual Python *virtual environments* for Airflow and dbt. This reduces resource overhead given the limited budget, and avoids dependency conflicts. Airflow and dbt need conflicting package versions, so each tool gets its own environment, run as a systemd service.

Airflow was configured with:

- its own **metadata database** (`airflow_meta` in the architecture diagram), for auditing,
- **LocalExecutor**, for parallel task execution,
- **systemd** services, to ensure that applications restart after server reboots or failures.

</details>

<details>
<summary>🌿 <b>Open the UpCloud architecture diagram</b></summary>

<br>

<div align="center">
  <a href="images/upcloud.png"><img alt="UpCloud architecture: visitors reach Caddy and the API on a cloud server over HTTPS. Airflow, dbt and retraining run as pipeline services, pulling from five public data sources. A managed database with two databases, defaultdb and airflow_meta, connects over a private network." src="images/upcloud.png" /></a>
  <br>
   <sub><b>Upcloud Architecture</b> · <a href="images/upcloud.png">open full size</a></sub>
</div>
<br>

**What you're looking at:** everything inside the dashed line sits in one UpCloud zone. Visitors from the public internet come in over HTTPS to **Caddy**, which handles HTTPS, and then to the **API**, which serves them. Along the other edge, public data (GBIF, ISRIC WoSIS, OpenWeatherMap, Open-Meteo, NASA POWER) is pulled in on a schedule. On the cloud server, the *pipeline services* are Airflow (schedules the data pulls), dbt (builds the data models) and retraining (refreshes the model weekly). A private network links the cloud server to the managed database, which holds two databases: `defaultdb` (project data) and `airflow_meta` (Airflow's own state, the metadata database mentioned above).

> [!TIP]
> **Try it.** Find the two parts that deal with the outside world. Which one meets visitors, and which one meets public data?
>
> <details>
> <summary>Check your answer</summary>
>
> **Caddy** (with the API behind it) meets visitors, over HTTPS. **Airflow** meets public data, through scheduled pulls.
>
> </details>

</details>

### What went wrong, and what was changed

🌿 **Level 2:** moving house turns up problems. These were found and fixed.

<details>
<summary>🌳 <b>The migration challenges</b></summary>

<br>

Several configuration issues were encountered:

- delayed private network availability,
- outdated container paths,
- missing database tables,
- connection settings that could allow jobs to fall back to a local database.

These were addressed through configuration adjustments and improved deployment checks.

The soil data pipeline also exceeded its original 30-minute timeout, taking approximately 35 minutes to process 55 cities. Its timeout was consequently increased to 90 minutes.

<div align="center">
  <a href="images/challenges%20and%20cost.png"><img alt="Table of three migration issues, what was met and the lesson for each (private route to the database, Python version, tool dependency clashes), above a banner showing a running cost of about 3.36 euros." src="images/challenges%20and%20cost.png" /></a>
  <br>
   <sub><b>Migration Challenges and Cost</b> · <a href="images/challenges%20and%20cost.png">open full size</a></sub>
</div>
<br>

**What you're looking at:** a three-row table of issues, what the team met, and the lesson learned, with the running cost underneath.

| Issue | What we met | Lesson |
|---|---|---|
| Private route to the database | The server and database were in the same zone, but the private connection was not ready straight away, and nothing said to expect that. | Wait a few minutes before assuming a misconfiguration. A note in the interface would remove the worry. |
| Python version | The Ubuntu LTS image ships Python 3.14, while Airflow 2.9.1 supports 3.8 to 3.11. An older interpreter was installed separately for Airflow's environment. | Check tool and Python compatibility before choosing an image. |
| Tool dependency clashes | Airflow and dbt need conflicting package versions. | Separate virtual environments for each tool, run as systemd services. |

The banner underneath reads *Running cost is small and visible*: about €3.36, from the team's check of the billing page. The cost section below gives it as a daily figure.

> [!TIP]
> **Try it.** Which of the three issues was solved by waiting, rather than by changing anything?
>
> <details>
> <summary>Check your answer</summary>
>
> The **private route to the database**. The connection simply wasn't ready straight away.
>
> </details>

</details>

### Can it handle many people at once? Load testing and cost

🌿 **Level 2:** a load test simulates many people using the platform at the same moment, to find where it starts to struggle.

| Simulated users | What happened |
|---|---|
| 20 | No failures. 95% of responses took less than 80 milliseconds. |
| 100 | No failures. 95% of responses took less than 80 milliseconds. |
| 500 | About 7% of requests failed, because the database *connection pool* became exhausted. |

<details>
<summary>🌳 <b>What changed after the 500-user test, and what it costs</b></summary>

<br>

The 500-user result led to four changes:

- a 60-second **cache** for read-only responses,
- two API workers,
- an expanded connection pool,
- a fast "busy" response when capacity is reached.

The deployment demonstrates that relatively modest cloud infrastructure on UpCloud can support the platform's data engineering, machine learning, API and AI assistant services at a fair price of **€3.36 daily**.

</details>

---

## Monitoring and alerts

🌱 **Level 1:** live dashboards show whether the platform is healthy, and an alert is emailed if something goes wrong.

🌿 **Level 2:** three tools, three jobs.

| Tool | Job | Think of it as... |
|---|---|---|
| **Prometheus** | Takes regular readings of the server, the API and the AI assistant, and stores them | The gauges |
| **Grafana** | Draws the stored readings as live charts | The dials you read |
| **Alert script** | Checks the same readings and emails people if something is wrong | The smoke alarm |

<details>
<summary>🌳 <b>The timings</b></summary>

<br>

Prometheus and Grafana run on the UpCloud server to show the platform's health up to the minute. Prometheus checks the server, the API and the AI assistant every 15 seconds and keeps the numbers for 15 days. Grafana reads those stored numbers and draws them as live charts. A separate alert script checks the same numbers every minute and emails the configured recipients if something goes wrong.

The monitoring diagram adds some detail. Everything listens only on the server's own address (`127.0.0.1`), so these services aren't directly reachable from outside. Grafana has 3 dashboards (API traffic, Assistant and Server), and to view them you connect through an SSH tunnel.

</details>

<details>
<summary>🌿 <b>Open the monitoring diagrams and dashboards</b></summary>

<br>

<div align="center">
  <a href="images/grafana%20system.png"><img alt="Monitoring workflow on the UpCloud server: Prometheus asks the server (port 9100), the API (port 8000) and the assistant (port 8001) every 15 seconds and keeps 15 days of numbers. Grafana, with three dashboards, reads from Prometheus. An alert script runs every minute and emails an inbox. A person views Grafana in a browser through an SSH tunnel." src="images/grafana%20system.png" /></a>
  <br>
   <sub><b>Monitoring & Alert Workflow</b> · <a href="images/grafana%20system.png">open full size</a></sub>
</div>
<br>

**What you're looking at:** the grey box is the UpCloud server, where everything listens on `127.0.0.1`, an address that means "this computer only". Three things are measured: the server (through `node_exporter`, port 9100), the API (`/metrics`, port 8000) and the assistant (`/assistant/metrics`, port 8001). **Prometheus** (port 9090) asks each of them every 15 seconds and keeps 15 days of readings. **Grafana** (port 3030) has 3 dashboards and asks Prometheus for the numbers. The **alert script** runs every minute and emails your inbox when something is wrong. To look at the dashboards, you open Grafana in a browser through an SSH tunnel.

> [!TIP]
> **Try it.** Follow the arrows. Which tool asks the server, the API and the assistant for their numbers, and which one sends the email?
>
> <details>
> <summary>Check your answer</summary>
>
> **Prometheus** asks all three, every 15 seconds. Grafana and the alert script both ask Prometheus. The **alert script** sends the email.
>
> </details>

<div align="center">
  <a href="images/grafana_dashboard.png"><img alt="Grafana folder called Planting Intelligence listing three dashboards, API traffic, Assistant and Server, each with tags. The Alert rules tab shows 0." src="images/grafana_dashboard.png" /></a>
  <br>
   <sub><b>GRAFANA DASHBOARD MONITORING</b> · <a href="images/grafana_dashboard.png">open full size</a></sub>
</div>
<br>

**What you're looking at:** the *Planting Intelligence* folder in Grafana, which holds the three dashboards: *API traffic*, *Assistant* and *Server*. Tags help you filter them. The Alert rules tab shows 0, which fits the design above: alerts come from the separate alert script.

<div align="center">
  <a href="images/grafana_server_monitoring.png"><img alt="Grafana Server dashboard for the last 6 hours: assistant reachable (UP), CPU busy 7.77%, memory used 28.8%, disk used 27.1%, with charts of CPU busy over time, load average, memory used over time and network traffic." src="images/grafana_server_monitoring.png" /></a>
  <br>
   <sub><b>GRAFANA SERVER MONITORING</b> · <a href="images/grafana_server_monitoring.png">open full size</a></sub>
</div>
<br>

**What you're looking at:** the Server dashboard, showing the health of the computer itself over the last 6 hours and refreshing every 30 seconds. The big tiles at the top are the "right now" readings: the assistant is reachable (UP), CPU busy is 7.77%, memory used is 28.8% and disk used is 27.1%. Below are charts over time: CPU busy, load average (lines for 1, 5 and 15 minutes), memory used and network traffic.

<div align="center">
  <a href="images/grafana_api_monitoring.png"><img alt="Grafana API traffic dashboard: 68 requests in the last hour, 0 server errors, 0 busy replies and 24.6 milliseconds for the slowest 5 percent, with charts of requests per second by page and replies by status code." src="images/grafana_api_monitoring.png" /></a>
  <br>
   <sub><b>GRAFANA API REQUEST MONITORING</b> · <a href="images/grafana_api_monitoring.png">open full size</a></sub>
</div>
<br>

**What you're looking at:** the API traffic dashboard, showing how the platform's API is being used. The tiles show requests in the last hour (68), server errors in the last hour (0), busy replies (0), and a response-time tile for the slowest 5% of requests (24.6 ms; its title is cut off in the screenshot). The charts show requests per second for each page of the API, such as `/cities`, `/cities/{city}/companions` and `/cities/{city}/plants`, and replies by *status code* (200, 404, 405, 422, 500 and 503). Further down are response times and the share of requests that failed.

> [!TIP]
> **Try it.** Which status code is the fast "busy" reply described in the load test?
>
> <details>
> <summary>Check your answer</summary>
>
> **503**. The "Busy replies" tile counts these.
>
> </details>

<div align="center">
  <a href="images/grafana_ai_monitoring.png"><img alt="Grafana Assistant dashboard for the last 6 hours: tiles for questions, sent for review, two feedback counts and tokens used today against a budget, with charts of questions per minute, cached or fresh answers, questions stopped or sent for review per hour, and model tokens per hour." src="images/grafana_ai_monitoring.png" /></a>
  <br>
   <sub><b>GRAFANA AI & HUMAN IN THE LOOP MONITORING</b> · <a href="images/grafana_ai_monitoring.png">open full size</a></sub>
</div>
<br>

**What you're looking at:** the Assistant dashboard, where the *human in the loop* shows up. The top tiles count questions (5), a "Sent t…" count (0), two counts whose titles start "Thum…" (2 and 1, probably thumbs-up and thumbs-down feedback), and a gauge of tokens used today against a daily budget (12.7K so far; the budget figure is cut off). The charts show questions per minute, cached or fresh answers (*answered from cache*, or *needed the model*), questions stopped or sent for review per hour, and model tokens per hour.

A **token** is a small chunk of text that an AI model reads or writes. Counting tokens shows how much the model has been used.

</details>

---

## Check your understanding

Try answering each question in your head (or out loud) before you open it.

<details>
<summary><b>1.</b> A data test fails during a build. What happens, and why does it matter?</summary>

<br>

The build stops before bad data reaches the marts, the tables that the model and the API read from. That protects everything downstream from being built on faulty data.

</details>

<details>
<summary><b>2.</b> The weekly retraining finds the data is identical to last week's. What does it do?</summary>

<br>

It skips retraining. The fingerprint of the training dataset matches the fingerprint of the deployed model's data, so rebuilding the model would be unnecessary.

</details>

<details>
<summary><b>3.</b> Why is the model tested by leaving out one whole city?</summary>

<br>

A random split would let the model learn a city's climate from that city's neighbouring rows, making it look better than it truly is. Leaving a city out entirely is a stricter test.

</details>

<details>
<summary><b>4.</b> A crop has a label of 0 for a city. Does that mean it can't grow there?</summary>

<br>

No. It means no record was found. The model learns where records exist, not where growing is impossible.

</details>

<details>
<summary><b>5.</b> SHAP says a certain input pushed a score up. Does that prove why the crop grows well there?</summary>

<br>

No. SHAP shows how the model arrived at its prediction. It does not establish the actual biological reasons why a crop grows well in a particular environment.

</details>

<details>
<summary><b>6.</b> Why was Docker left off the UpCloud server?</summary>

<br>

To reduce resource overhead given the limited budget, and to avoid dependency conflicts. It was a trade-off, with a side-effect judged manageable for the MVP. Airflow and dbt run in their own Python virtual environments instead.

</details>

<details>
<summary><b>7.</b> What went wrong at 500 simulated users, and what was changed?</summary>

<br>

About 7% of requests failed because the database connection pool became exhausted. The changes were a 60-second cache for read-only responses, two API workers, an expanded connection pool, and a fast busy response when capacity is reached.

</details>

---

## Glossary

Alphabetical. Plain words first.

<details open>
<summary><b>Open or close the glossary</b></summary>

<br>

| Term | In plain words |
|---|---|
| **Accuracy** | The share of predictions that were correct. |
| **AI assistant (governed)** | A chat helper that works within rules set by the project, and bases its answers on available data and model outputs. |
| **Airflow (Apache Airflow)** | A tool that runs automated tasks on a schedule, in the right order, and tracks whether they worked. |
| **API** | A doorway that lets one piece of software ask another for information. A **REST API** is a common style that uses simple web requests, good for quick lookups. |
| **AUC (Area Under the Curve)** | A score from 0 to 1 for how well a model separates "yes" cases from "no" cases. About 0.5 is no better than guessing. Higher is better. |
| **Baseline** | A simple benchmark. A complicated model should beat it, otherwise the complication isn't earning its place. |
| **BI (business intelligence) tool** | Software for exploring data through charts and dashboards. |
| **Cache** | Answers kept for a short time so repeat requests are served fast. |
| **Caddy** | A web server that handles HTTPS (secure web connections) and passes visitors on to the API. |
| **Catchup** | An Airflow setting that runs missed past schedules. Here it is turned off, so a restart doesn't trigger a flood of old runs. |
| **Cloud server** | A rented computer in a data centre. |
| **Companion planting, mixed planting, relational planting** | Growing different plants together on purpose. "Relational planting" puts the relationships between plants first. |
| **Confidence interval (95%)** | A range likely to contain the true value. If the range for an improvement includes zero, the improvement could be chance. |
| **Connection pool** | A limited set of open lines to the database that requests share. When all are in use, new requests wait or fail. |
| **Container, Docker, Docker Compose** | A container is a packaged, self-contained environment for an application. Docker makes containers. Docker Compose runs several together. |
| **CPU and RAM** | A computer's processing power and its working memory. |
| **Cron** | A compact way to write a repeating schedule. `0 6 * * *` means every day at 06:00, and `0 3 * * 0` means every Sunday at 03:00. |
| **DAG** | A workflow in Airflow: tasks with a fixed order that never loops back. |
| **Data mart** | A smaller set of tables built for one particular purpose. |
| **Data pipeline** | An automated series of steps that moves data from where it starts to where it is used. |
| **Data sovereignty** | Who decides how data about people and land is stored, used and shared. |
| **dbt (data build tool)** | A tool that cleans, checks and reshapes data inside the database. |
| **Dimension table** | A table describing the *what, where and when* around the measurements in a fact table. |
| **EU data residency** | Data is stored within the European Union. |
| **Fact table** | The central table of a star schema, holding the measurements. |
| **Feature, feature engineering, feature table** | A feature is one measurable input to a model. Feature engineering turns raw data into useful features. A feature table holds them. |
| **Fingerprint** | A short code computed from a dataset. If the data changes, the code changes. |
| **GBIF** | Global Biodiversity Information Facility, a public network of biodiversity records. |
| **Grafana** | A tool that draws stored readings as live charts. |
| **Grain** | What one row of a table stands for. |
| **Haversine distance** | The straight-line distance between two points on the Earth's surface. |
| **HTTP status code** | A three-digit number in an API's reply. 200 means OK, 404 not found, 405 method not allowed, 422 the request's contents were invalid, 500 a server error, and 503 service unavailable (here, the fast "busy" reply). |
| **HTTPS** | The secure version of the web connection that browsers use. |
| **Human in the loop** | A person oversees or can step in on what an AI system does. |
| **Ingestion** | Bringing data in from outside sources. |
| **ISRIC WoSIS** | A public soil database from ISRIC (World Soil Information). |
| **Leave-one-out** | A test where the model trains on everything except one item (here, one city), then is tested on that item. |
| **LocalExecutor** | An Airflow setting that lets it run several tasks at once on the same server. |
| **localhost (127.0.0.1)** | An address that means "this computer only". A service listening here can't be reached directly from outside. |
| **Machine learning (ML)** | Software that learns patterns from past examples instead of following hand-written rules. |
| **Managed database** | A database whose day-to-day running is looked after by the hosting provider. |
| **Metadata database** | Airflow's own record of what ran, when, and whether it worked. |
| **MLOps** | Running machine-learning models reliably over time: retraining, checking and publishing. |
| **Monoculture** | Growing one crop on the same land season after season. |
| **MVP** | Minimum viable product: the first working version, built to prove the idea. |
| **NASA POWER** | NASA's *Prediction Of Worldwide Energy Resources* service, which supplies climate and weather data. |
| **node_exporter** | A small program that reports a server's health numbers (CPU, memory, disk) so Prometheus can collect them. |
| **Open-Meteo, OpenWeatherMap** | Public weather data services. |
| **Operator (PythonOperator)** | An Airflow task type. A PythonOperator runs a piece of Python code. |
| **Orchestration** | Coordinating many automated tasks so they run in the right order at the right time. |
| **Port** | A numbered door on a computer. Each service listens at its own number, such as 9090 for Prometheus. |
| **PostgreSQL** | The database that stores the platform's data. |
| **Prometheus** | A tool that takes regular readings of system health and stores them. |
| **Retry** | Automatically trying a failed task again. |
| **Seeds, staging, intermediate, marts, warehouse** | The layers data passes through, from raw to ready. Staging is a first tidy copy (copy and rename). Intermediate cleans and joins. Marts are tables shaped for one purpose. The warehouse is the star schema for analysts. Seeds are small reference tables loaded from files, such as the trait seeds that feed the marts. |
| **Semantic layer** | A layer that gives data everyday names, so people can ask questions without knowing the table details. |
| **SHAP (SHapley Additive exPlanations)** | A method that shows how much each input pushed a prediction up or down. |
| **SQL** | The standard language for asking questions of a database. "Ad-hoc" means a one-off question rather than a prepared report. |
| **SSH** | A secure way to log in to and control a remote computer. |
| **SSH tunnel** | A secure private route that lets you open a service running on a remote server in your own browser. |
| **Star schema** | A table design with one central fact table and several dimension tables around it, like a hub and spokes. |
| **systemd** | The part of Linux that starts programs at boot and restarts them if they fail. |
| **Timeout** | The longest a task may run before it is stopped. |
| **Token (AI)** | A small chunk of text that an AI model reads or writes. Model use is counted in tokens. |
| **Type 2 snapshot** | Keeping dated records of changes instead of overwriting old values, so history is preserved. |
| **UI (user interface)** | The screen a person uses. |
| **Virtual environment** | A separate, self-contained set of Python tools for one application, so different applications don't clash. |
| **XGBoost and the other three methods** | Four different "learning recipes" for predicting yes or no. XGBoost builds many small decision trees, each correcting the last. RandomForest has many trees vote. LogisticRegression weighs each input in a simple formula. KNeighbors looks at the most similar past examples. |

</details>

---

[Back to top](#relate--relational-planting-technologies)
