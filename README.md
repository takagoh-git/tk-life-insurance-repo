# tk-life-insurance-repo

_Overview_

This personal project demonstrates how modern Databricks capabilities, including the Databricks AI assistant Genie, can be combined to build and deliver a compact end-to-end data warehouse solution.

Using insurance industry data as an example, the project follows the Medallion Architecture, illustrating how data progresses through the Bronze, Silver, and Gold layers to support analytics and reporting. Having worked extensively in the life insurance domain, I chose a familiar business model to showcase realistic data structures, relationships, and reporting requirements.

**Bronze Layer (Raw Data)**

Source data is generated and ingested using Databricks notebooks. This layer preserves data in its raw form and serves as the foundation for downstream processing. Much of the data generation and dataset creation was assisted by Genie, helping to simulate realistic source systems and business events.

**Silver Layer (Refined Data)**

Raw data is cleansed, transformed, and enriched into structured, business-ready datasets. This layer applies data quality checks, standardisation, and business rules to prepare data for analytical consumption while maintaining traceability back to the source.

**Gold Layer (Business Data)**

Curated dimensional and analytical models are delivered for reporting, dashboarding, and self-service analytics. This layer represents the final business view of the data and is designed to support common data warehousing and BI use cases. The Gold model is based on a publicly available Databricks reference model, which has been adapted and extended to suit the requirements of this project.

This project demonstrates how Databricks can support the complete data lifecycle, from data generation and ingestion through transformation, modelling, and data delivery, within a single integrated platform.

Although the example focuses on the insurance sector, the architecture, engineering patterns, and core data engineering concepts are applicable across a wide range of industries and business domains.