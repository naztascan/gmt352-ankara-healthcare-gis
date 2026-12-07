# Spatial Accessibility and District-Level Comparison of Healthcare Facilities in Ankara (GMT 352)

## 1. UN SDG Alignment & Indicator Contribution
This project aligns with **UN Sustainable Development Goal 3 (Good Health and Well-being)**—specifically focusing on equitable access to primary and secondary healthcare services and reducing regional disparities—and is supported by **SDG 11 (Sustainable Cities and Communities)** in terms of urban service accessibility.

**How our system contributes to measuring SDG indicators:**
* Quantifies the spatial distribution and density of healthcare facilities (hospitals, family health centers / primary clinics) across all 25 districts and neighborhoods of Ankara.
* Evaluates spatial coverage within defined distance/accessibility thresholds and identifies underserved districts and neighborhoods.
* Enables comparative district-level benchmarking between central urban districts and peripheral/rural districts using standardized spatial metrics.

## 2. Problem Definition
Across Ankara's 25 districts, population distribution, urban density, and geographical conditions vary significantly. Without an integrated geospatial database and analytical system to evaluate the spatial alignment between healthcare facility locations and neighborhood-level service demand, identifying underserved areas and supporting evidence-based healthcare infrastructure planning remain challenging.

## 3. Legal and Ethical Aspects
* **Data Privacy and Protection (KVKK / GDPR):** No personally identifiable or sensitive individual health records will be collected or stored. Demographic and healthcare utilization data will be strictly anonymized and aggregated at the neighborhood or district level.
* **Open Data Licensing & Attribution:** All external spatial and statistical datasets (e.g., OpenStreetMap, municipal/public open data, official demographic statistics) will be used in compliance with their respective open licenses with proper attribution.
* **Spatial & Algorithmic Bias Mitigation:** Potential data completeness gaps in open datasets—particularly in rural or peripheral districts—will be explicitly documented so that missing data is not misinterpreted as an absence of infrastructure.

## 4. Requirements – I (Initial Requirements)
### Functional Requirements
* Store and manage administrative boundary geometries (districts and neighborhoods of Ankara).
* Store geospatial and attribute data for healthcare facilities (facility type, name, coordinates, capacity/service attributes) and accessibility reference layers.
* Compute district- and neighborhood-level facility density, proximity/buffer coverage, and inter-district comparative indicators.
* Execute spatial and relational queries to support healthcare accessibility use-cases.

### Non-Functional Requirements
* Maintain a consistent Coordinate Reference System (CRS) and valid topological geometries across all spatial tables.
* Enforce relational and spatial data integrity constraints (primary/foreign keys, domain checks, non-null rules).
* Ensure privacy compliance by exposing only aggregated spatial statistics and maintaining reproducible query workflows.

## 5. Project Schedule
* **W1 (8 December):** GitHub repository active, UN SDGs investigated, problem definition with legal/ethical aspects, and Requirements – I.
* **W2 (15 December):** Requirements – II, mini-world and stakeholder definitions, Entity-Relationship diagram (min. 5 entities), and 3 UML diagrams.
* **W3 (22 December):** Real-life dataset integration, sample database realization (min. 200 records per table), and at least 5 queries.
* **Final (27 December 23:59):** Final report (max 10 pages) uploaded to `hadi`.
