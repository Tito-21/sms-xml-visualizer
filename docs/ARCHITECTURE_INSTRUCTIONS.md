# System Architecture Diagram Instructions

## Overview
Create a high-level system architecture diagram that illustrates the MoMo SMS XML Visualizer application components and their interactions.

## Required Components to Include

### 1. Data Input Layer
- **XML Files (MoMo SMS Data)**
  - Input source: `data/raw/momo.xml`
  - Show as external data source

### 2. ETL Pipeline (Core Processing)
- **Parse XML Module** (`etl/parse_xml.py`)
- **Clean & Normalize Module** (`etl/clean_normalize.py`) 
- **Categorization Module** (`etl/categorize.py`)
- **Database Loader** (`etl/load_db.py`)
- **ETL Orchestrator** (`etl/run.py`)

### 3. Data Storage Layer
- **SQLite Database** (`data/db.sqlite3`)
- **Processed JSON** (`data/processed/dashboard.json`)
- **Logs** (`data/logs/etl.log`)
- **Dead Letter Queue** (`data/logs/dead_letter/`)

### 4. API Layer (Optional)
- **FastAPI Backend** (`api/app.py`)
- **Database Connections** (`api/db.py`)
- **Data Models** (`api/schemas.py`)

### 5. Frontend Layer
- **Web Dashboard** (`index.html`)
- **JavaScript Charts** (`web/chart_handler.js`)
- **Styling** (`web/styles.css`)
- **Static Assets** (`web/assets/`)

### 6. Deployment & Scripts
- **Shell Scripts** (`scripts/`)
- **Testing Suite** (`tests/`)

## Data Flow Arrows
Show the following data flow:

1. **XML Input** → **Parse XML** → **Clean & Normalize** → **Categorize** → **Load to DB**
2. **SQLite DB** → **Export JSON** → **Frontend Dashboard**
3. **SQLite DB** ↔ **FastAPI** ↔ **Frontend** (if using API)
4. **All ETL Steps** → **Logging System**
5. **Failed Records** → **Dead Letter Queue**

## Recommended Tools

### Option 1: Draw.io (Recommended)
1. Go to [draw.io](https://app.diagrams.net/)
2. Create new diagram
3. Use the following shapes:
   - **Rectangles**: For modules/components
   - **Cylinders**: For databases
   - **Documents**: For files
   - **Arrows**: For data flow
   - **Clouds**: For external data sources

### Option 2: Miro
1. Go to [miro.com](https://miro.com)
2. Create new board
3. Use flowchart templates

### Option 3: Lucidchart
1. Go to [lucidchart.com](https://www.lucidchart.com)
2. Use system architecture templates

## Color Coding Suggestion
- **Blue**: Input/Output components
- **Green**: ETL Processing modules
- **Orange**: Database/Storage
- **Purple**: API/Backend services
- **Red**: Frontend/UI components
- **Gray**: Infrastructure/Scripts

## Export Requirements
1. Save as PNG format: `architecture-diagram.png`
2. Place in `docs/` directory
3. Ensure high resolution (at least 1920x1080)
4. Include title: "MoMo SMS XML Visualizer - System Architecture"

## Architecture Principles to Show
- **Separation of Concerns**: Clear module boundaries
- **Data Flow**: Unidirectional where possible
- **Error Handling**: Dead letter queue for failed records
- **Scalability**: Modular design for future enhancements
- **Maintainability**: Clear interfaces between components

## Example Architecture Elements

```
[XML Files] → [ETL Pipeline] → [SQLite DB] → [Dashboard]
     ↓              ↓              ↓           ↑
[Raw Data]    [Processing]   [Clean Data]  [Visualization]
     ↓              ↓              ↓           ↑
[Validation]   [Logs/Errors]  [JSON Export] [Analytics]
```

## Deliverable
Once completed, ensure the diagram is accessible via the link in README.md:
`[View System Architecture](./docs/architecture-diagram.png)`
