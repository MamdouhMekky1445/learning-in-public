# Analytics Engineering for Beginners: Learning Notes

My notes from **Analytics Engineering for Beginners**, a Udemy course by [Maven Analytics](https://mavenanalytics.io), taught by **Alice Zhao**.

- **Status:** Completed on January 2, 2027
- **Certificate:** [Verify on Udemy](https://ude.my/UC-5009086a-4f5c-49cc-805a-571035890e63) · [PDF](certificate/Analytics_Engineering_for_Beginners_Certificate.pdf)

![Certificate of completion](certificate/Analytics_Engineering_for_Beginners_Certificate.jpg)
- **Format:** 1.5 hours, conceptual (no coding)

## The main idea

An analytics engineer turns raw transactional data (OLTP) into data that is ready for analysis (OLAP), usually with an ELT approach.

```mermaid
flowchart LR
    A[Source systems<br/>OLTP] -->|Extract and load| B[Warehouse<br/>raw data]
    B -->|Transform| C[Warehouse<br/>analytics-ready data, OLAP]
    C --> D[Dashboards<br/>and analysis]
```

## What I learned

### 1. The analytics engineering role

| Role | Main focus |
|---|---|
| Data engineer | Brings raw data into the warehouse |
| Analytics engineer | Cleans, models, tests and documents that data |
| Data analyst / data scientist | Uses the prepared data to answer questions |

### 2. The modern data stack

| Step | Example tools |
|---|---|
| Ingestion | Fivetran |
| Warehouse | Snowflake, BigQuery, Redshift |
| Transformation | dbt |
| Orchestration | Airflow |
| Analysis and BI | Tableau, Power BI, Looker |

An **architecture** is the overall design. A **pipeline** is one path that data takes through it.

### 3. Problems an analytics engineer solves

- **Teams report different numbers for the same metric:** define the metric once, in the transformation layer.
- **Raw event data is too detailed to use:** model it into clean tables that analysts can query.
- **A metric definition changes without notice:** keep the logic versioned, tested and documented.

### 4. Where data is stored

| Term | In short |
|---|---|
| Database | An organized place to store data |
| Data lake | Raw data of any kind, kept in one place |
| Data warehouse | Central storage for analytics-ready data |
| Data mart | A part of the warehouse built for one team or purpose |
| Lakehouse | A lake and a warehouse combined in one system |

### 5. OLTP vs OLAP

| | OLTP | OLAP |
|---|---|---|
| Purpose | Record daily transactions | Analyze and report |
| Optimized for | Writes and updates | Reads and aggregations |
| Example | One row per sale | Monthly sales by product |

### 6. ETL vs ELT

| | ETL | ELT |
|---|---|---|
| Where data is transformed | Before it reaches the warehouse | Inside the warehouse |
| Typical setup | On-premises warehouse | Cloud warehouse |
| Why | Storage and compute were expensive | Cloud storage and compute are cheaper |

## Learning path

- [x] Analytics Engineering for Beginners
- [ ] Data Modeling for Analytics Engineering
- [ ] Snowflake for Beginners
- [ ] dbt for Beginners

## Credits

The course was created by Maven Analytics and Alice Zhao. These notes are my own summary. The original course slides are not included here.

## Author

**Mamdouh Ibrahim Youssef**
