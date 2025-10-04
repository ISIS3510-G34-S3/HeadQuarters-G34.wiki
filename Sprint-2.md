# 1. Business Questions to Implement

| Code| Business Question | Type | Rationale | By Whom? | Implemented in |
|-----|-------------------|------|-----------|----------|----------------|
|Q3|Which local hosts are available in the region a traveler plans to visit during specific dates?|Type 2|The feature is a quality of life improver for the users, allowing them to filter experiences within a specific time frame. This makes the searching of experiences much easier and convenient, which makes the app more appealing to use as a whole.|Tomás Bedoya C.| The app as a feature |
|Q7|Which app features (e.g., messaging hosts, filtering by sustainability, calendar booking) are used least often and may need redesign or removal?|Type 3|This question is about evaluating feature usage to help decide if something should be improved or removed, directly relating to feature analysis.|Andrés Felipe Gómez García| The Analytics Pipeline |
|Q9|How does the host verification feature affect the number of bookings compared to unverified hosts?|Type 3||||
|Q11|Which regions in Colombia show the highest concentration of authentic experience bookings and how could this aggregated data be shared with regional tourism boards?|Type 4||||
|Q12|Which regions in Colombia have the greatest concentrations of experience offers, what are most of these offers typically like, and how could this information be useful to public entities?|Type 4||||

# 2. Analytics Pipeline
## 2.1. Data Source Layer
The data source layer will be the database of the app directly. In this case, we are using a documental Firestore Database with the following top level collections:
* users
* experiences
* bookings
* feature_usage_monthly

In particular, feature_usage_monthly exists specifically to support Q7.

## 2.2. Data Ingestion and Integration Layer
These layer is implemented in Python. It pulls the required data from firestore, normalizes it, and creates join-ready tables. It is run in Python scripts and supported by the Firestore Admin SDK and batch readers for the top-level collections.

## 2.3. Data Storage Layer
This layer uses a  Postgres database to store integrated aggregates received by the previous layer that the computation layer can access.

## 2.4. Data Computation Layer
This layer loads and refreshes dimensions and runs compact SQL aggregations targeted at serving the dashboards in which the BQs will be answered. It uses SQL views/materialized views that Streamlit can query directly.

(Es necesario profundizar en estas operaciones una vez se implementen los procesos para cada BQ)

## 2.5. Presentation Dashboard
Information will be displayed in dashboards done with Streamlit.

# 3. Architecture Design
## 3.1. Components Diagram
## 3.2. Deployment Diagram
## 3.3. Flutter
## 3.4. Kotlin

# 4. Implemented Features

# 5. Ethics Video

