# OHS FHIR Analytics - Workflow Design

**Status:** Draft v0.1
**Last updated:** May 2025

---

## 1. Purpose

This document describes how clinical and programmatic data from the OHS FHIR server flows into an analytics-ready layer. It covers pipeline architecture, the FHIR resource scope, flattening strategy via ViewDefinitions, reference indicators, and the implementation roadmap.

It is a living design document intended to align OHS Player consortium partners. Feedback and iteration are expected at this stage.

---

## 2. Architecture Overview

The analytics stack follows a three-layer model, designed to be simple to operate and easy for new teams to adopt.

- **Extract** - FHIR resources are pulled from the HAPI FHIR server via FHIR Bulk Export or direct FHIR API reads. The FHIR Data Pipes Controller Module manages scheduling.
- **Transform** - Resources are flattened from nested FHIR JSON into columnar tables using ViewDefinition resources (SQL-on-FHIR v2 spec). The pipeline applies these ViewDefinitions and materializes the output directly into PostgreSQL. No intermediate transformation layer is required.
- **Serve** - Apache Superset connects directly to the PostgreSQL analytics schema and serves dashboards and ad-hoc SQL queries. Parquet files are retained as the canonical archival store.

![OHS FHIR Analytics Architecture](./ohs-analytics-architecture.svg)

The architecture avoids additional transformation dependencies. The ViewDefinition layer within FHIR Data Pipes is sufficient to produce analytics-ready flat tables, keeping the deployment footprint minimal.

**Deployment target:** GCP, packaged as Docker Compose services alongside the existing OHS Player core infrastructure (HAPI FHIR, Keycloak, FHIR Info Gateway). ClickHouse is the documented serving layer upgrade path when data volumes outgrow PostgreSQL.

---

## 3. Key Components

| Component | Role |
|---|---|
| **OHS Player app** | Reference mobile app. Produces FHIR resources via the Android FHIR SDK. |
| **Web Admin** | FHIR Web Admin Portal. Produces and manages FHIR resources via the browser. |
| **HAPI FHIR server** | Source of truth. Stores all clinical resources produced by both data sources. |
| **FHIR Data Pipes** | Apache Beam-based ETL pipeline. Extracts FHIR resources, applies ViewDefinitions, and writes flat tables to PostgreSQL and Parquet. |
| **Controller Module** | Manages pipeline scheduling. Runs incremental syncs on a schedule or can be triggered manually via the Web Control Panel. |
| **ViewDefinitions** | SQL-on-FHIR v2 resources defining how each FHIR resource type is flattened into tabular columns. One ViewDefinition per resource type. |
| **PostgreSQL** | Analytics serving layer. Receives materialized flat tables from FHIR Data Pipes. Superset connects here. Shares the core OHS Player Postgres instance. |
| **Parquet store** | Canonical archival output of the pipeline. Retained for reprocessing and as a scaling path. |
| **Apache Superset** | BI and dashboarding layer. Connects to PostgreSQL. Provides SQL Lab for ad-hoc queries and a dashboard builder for reference indicators. |

---

## 4. Pipeline Modes

The FHIR Data Pipes Controller manages three pipeline modes:

- **Full pipeline** - Extracts all FHIR resources from scratch. Used for initial load or after ViewDefinition schema changes.
- **Incremental pipeline** - Extracts only resources modified since the last run. Default operational mode, run on a nightly schedule.
- **Merger pipeline** - Merges incremental Parquet outputs into the main store. Keeps the canonical Parquet store consistent without full reloads.

---

## 5. FHIR Resource Scope

The following 12 FHIR resources are in scope for the initial analytics implementation. Each resource will have a corresponding ViewDefinition producing a flat table in the PostgreSQL analytics schema (`analytics.*`).

| Resource | Analytics role |
|---|---|
| **Patient** | Demographic and identity data for registered individuals. |
| **Practitioner** | Health workers delivering care. Used for attribution, caseload, and performance indicators. |
| **Location** | Facility and geographic hierarchy. Enables all location-based breakdowns in dashboards. |
| **Group** | Household groupings. Members represent household members; the managing entity references the responsible health worker. |
| **RelatedPerson** | Caregivers and household relationships linked to a Patient. |
| **Encounter** | Individual service delivery events. Drives visit volume, frequency, and contact indicators. |
| **Condition** | Diagnoses and problem list entries. Supports case burden and disease distribution indicators. |
| **Observation** | Clinical measurements and screening results (vitals, MUAC, lab values, assessments). |
| **CarePlan** | Longitudinal care plans. Used as the enrollment anchor for tracking continuous care. |
| **Task** | Individual care actions within a CarePlan. Drives task completion and follow-up rate indicators. |
| **QuestionnaireResponse** | Structured form submissions. Supports data completeness and form compliance indicators. |
| **Immunization** | Vaccination events. Supports immunization coverage and defaulter indicators. |

---

## 6. ViewDefinition Design

### Approach

FHIR resources are deeply nested JSON. The SQL-on-FHIR v2 ViewDefinition spec provides a standard way to define how each resource type is flattened into tabular columns. FHIR Data Pipes applies these ViewDefinitions within the pipeline and materializes the output as flat tables in PostgreSQL.

A ViewDefinition specifies the table name, column names, and FHIRPath expressions for extracting values from the source resource. The predefined ViewDefinition library provided by FHIR Data Pipes covers common resources and will be extended for OHS Player-specific fields.

### Conventions

- One ViewDefinition per FHIR resource type.
- Table naming: `flat_{resource_type}` (e.g. `flat_patient`, `flat_encounter`).
- All tables written to a dedicated analytics schema: `analytics.*`.
- ViewDefinitions versioned in the OHS analytics repository alongside pipeline configuration.
- Predefined ViewDefinitions from [ohs-foundation/fhir-data-pipes](https://github.com/ohs-foundation/fhir-data-pipes) used as the base and extended as needed.

---

## 7. Reference Indicators

The following indicators demonstrate the analytics capability of the OHS Player stack. They are intentionally generic and not tied to a specific program or disease area. Concrete program indicators are expected to be defined by adopting teams based on their specific workflows.

| Indicator | Definition |
|---|---|
| **Patient registrations over time** | Count of new Patient resources by registration date, aggregated by week and month. Breakdowns by Location and Practitioner. |
| **Active patients by location** | Count of Patients with at least one Encounter in the last 30/90 days, grouped by Location. |
| **Health worker caseload** | Count of Patients attributed to each Practitioner. Derived from Encounter and CarePlan references. |
| **Household registration coverage** | Count of Groups (households) registered, with member counts. Supports population coverage estimates. |
| **Encounter volume by type and location** | Count of Encounters grouped by type code and Location, over time. |
| **CarePlan enrollment rate** | Count of Patients with an active CarePlan as a proportion of registered Patients in scope. |
| **Task completion rate** | Proportion of Tasks in CarePlans with status `completed` vs total Tasks, over a given period. |
| **Overdue tasks** | Count of Tasks with a due date in the past and status not `completed`. Breakdowns by Practitioner and Location. |
| **Questionnaire response completeness** | Proportion of QuestionnaireResponses submitted vs expected, by form type and period. |
| **Observation recording rate** | Count of Observations recorded per Encounter type, identifying gaps in clinical data capture. |
| **Condition distribution** | Count of Patients by Condition code, showing diagnosis distribution across the program. |
| **Immunization coverage** | Count of Patients who have received each Immunization type as a proportion of the eligible population. |

---

## 8. Implementation Roadmap

The analytics workstream is organized into five sequential epics. Ownership sits with NawiTech.

### Epic 1: Infrastructure Setup

Extend the [ohs-player-reference-infrastructure](https://github.com/ohs-foundation/ohs-player-reference-infrastructure) Docker Compose to include FHIR Data Pipes (Controller + pipeline runner), an analytics schema in the existing PostgreSQL instance, and Apache Superset. Validate the end-to-end pipeline against the HAPI FHIR server using synthetic test data.

### Epic 2: ViewDefinition Design

Design and implement ViewDefinitions for all 12 resources in scope. Each ViewDefinition produces a flat table in the PostgreSQL analytics schema. ViewDefinitions are reviewed against actual data produced by the OHS Player reference app and Web Admin to confirm field coverage.

### Epic 3: Indicator Definition

Translate the 12 reference indicators into SQL queries against the flat ViewDefinition tables. Agree on time dimension conventions, null handling, and filter patterns. Produce an indicator SQL library alongside documentation.

### Epic 4: Reference Dashboard

Build the reference Superset dashboard using the defined indicators. The dashboard is the primary showcase artifact: a working end-to-end demonstration that any adopting team can spin up against their own FHIR data.

### Epic 5: Documentation and Packaging

Write the ViewDefinition authoring guide, indicator extension guide, and operational runbook (pipeline scheduling, Superset setup, PostgreSQL schema management). Package everything as part of the OHS Player reference infrastructure so adoption requires minimal configuration.

---

## 9. Repository

Analytics workstream artifacts - ViewDefinitions, pipeline configuration, Superset dashboard exports, indicator SQL, and documentation - will live in a dedicated repository:

**`ohs-foundation/ohs-player-analytics`** _(to be created)_

This is separate from `ohs-foundation/fhir-data-pipes`, which is the upstream FHIR Data Pipes library. The OHS Player analytics repo depends on fhir-data-pipes as infrastructure but remains independently versioned and scoped to OHS Player-specific content. Generic ViewDefinition improvements may be contributed back upstream where appropriate.

---

## References

- [ohs-foundation/fhir-data-pipes](https://github.com/ohs-foundation/fhir-data-pipes)
- [ohs-foundation/ohs-player-reference-infrastructure](https://github.com/ohs-foundation/ohs-player-reference-infrastructure)
- [OHS FHIR Analytics documentation](https://developers.google.com/open-health-stack/fhir-analytics)
- [SQL-on-FHIR v2 ViewDefinition spec](https://build.fhir.org/ig/FHIR/sql-on-fhir-v2/StructureDefinition-ViewDefinition.html)
