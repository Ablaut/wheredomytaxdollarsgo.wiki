# Technical Design Document

## 1. Overview
**Project name:** Where do my tax dollars go?
**Description:**  
A website that provides transparency by showing visuals of how much money is spent per person on government and government-funded services in a given location, along with estimated tax contributions and recipients.

## 2. Goals
- Provide clear, accessible summaries of government spending by location and service category.  
- Allow users to see approximate taxes paid per person and to whom for what.  
- Create a responsive frontend for data exploration and visualization.
- Transparent with data sources and methods.

### Non-goals
- Real-time updates (initially).  
- Detailed individual tax records or personal financial data.
- No Login Required.
- Just go to for information, this isn't a platform for communicating about whats on the platform.
- Simple models, no ML, LLM, ect...

## 3. Architecture / High-Level Design
https://drive.google.com/file/d/1wBQ_x3Ktj_9bMwmQsxOv-Y5tr-hf6-wr/view?usp=sharing

**Components:**  
- **Data Sources:** Government open data portals (CSV, APIs) with spending and tax data.  
- **ETL Pipeline:** Python scripts to clean, transform, and load data into the database.  
- **Database:** PostgreSQL storing normalized tables for locations, spending, taxes, and services. Could be in MongoDB
- **Web Framework:** Django
- **Backend API:** FastAPI serving REST endpoints for aggregated data queries.  
- **Frontend:** React app displaying data visualizations, filters, and summaries.

## 4. Data Model / APIs

### Data model (example tables):  
| Table       | Description                           |
|-------------|------------------------------------|
| locations   | Geographic regions (cities, states) |
| services    | Government service categories       |
| spending    | Spending records by location/service |
| taxes       | Tax contribution estimates by location |

### API endpoints (examples):  
- `GET /api/spending?location=xyz` — spending summary for a location  
- `GET /api/taxes?location=xyz` — estimated taxes paid by residents  
- `GET /api/services` — list of service categories  

## 5. Key Modules & Responsibilities

| Module          | Purpose                                 | Notes                        |
|-----------------|-----------------------------------------|------------------------------|
| etl/            | ETL scripts for data ingestion          | Handle cleaning and loading   |
| api/            | FastAPI backend                         | REST API endpoints            |
| db/             | Database models & schema                | SQLAlchemy or raw SQL         |
| frontend/       | React app                              | Data visualization and UI     |

## 6. Tech Choices
- **Python**: familiarity, ecosystem for ETL and backend APIs.   
- **GitHub**: repo hosting, issue tracking, and CI/CD with Actions.

## 7. Open Questions / Risks
- Data quality and consistency across sources.  
- Data access across geographies
- Estimating tax contributions accurately.

## 8. Future / Stretch Ideas
- Add user accounts for personalized reports.  
- Interactive map visualizations.  
- Build a maintainable, extensible backend API to serve this data.  


