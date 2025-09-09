# MoMo SMS XML Visualizer

## Team Information

**Project Description:** 
Enterprise-level fullstack application for processing Mobile Money (MoMo) SMS data in XML format. The system cleans and categorizes transaction data, stores it in a relational database, and provides a frontend interface for data analysis and visualization.

**Team Members:**
- [Tito] - [Tito-21] - [Role/Responsibilities]
- [Member 2 Name] - [GitHub Username] - [Role/Responsibilities]
- [Member 3 Name] - [GitHub Username] - [Role/Responsibilities]

## Project Overview

This application processes MoMo SMS data through a complete ETL (Extract, Transform, Load) pipeline:

1. **Extract**: Parse XML files containing SMS transaction data
2. **Transform**: Clean, normalize, and categorize transaction data
3. **Load**: Store processed data in SQLite database
4. **Visualize**: Present analytics through a web dashboard

## System Architecture

📊 **Architecture Diagram:** [View System Architecture](./docs/architecture-diagram.png)

The system follows a modular architecture with clear separation of concerns:
- **ETL Pipeline**: Python-based data processing modules
- **Database Layer**: SQLite for data persistence
- **API Layer**: FastAPI for backend services (optional)
- **Frontend**: Static web interface with JavaScript for visualization
- **Deployment**: Containerized using Docker (future enhancement)

## Project Structure

```
.
├── README.md                         # This file - setup, run, overview
├── .env.example                      # Environment configuration template
├── requirements.txt                  # Python dependencies
├── index.html                        # Main dashboard entry point
├── web/
│   ├── styles.css                    # Dashboard styling
│   ├── chart_handler.js              # Chart rendering and data fetching
│   └── assets/                       # Images and icons
├── data/
│   ├── raw/                          # Input XML files (git-ignored)
│   │   └── momo.xml
│   ├── processed/                    # Cleaned outputs for frontend
│   │   └── dashboard.json
│   ├── db.sqlite3                    # SQLite database
│   └── logs/
│       ├── etl.log                   # ETL process logs
│       └── dead_letter/              # Unparsed XML snippets
├── etl/
│   ├── config.py                     # Configuration and thresholds
│   ├── parse_xml.py                  # XML parsing logic
│   ├── clean_normalize.py            # Data cleaning and normalization
│   ├── categorize.py                 # Transaction categorization
│   ├── load_db.py                    # Database operations
│   └── run.py                        # Main ETL orchestrator
├── api/                              # Optional FastAPI backend
│   ├── app.py                        # API endpoints
│   ├── db.py                         # Database connections
│   └── schemas.py                    # Data models
├── scripts/
│   ├── run_etl.sh                    # ETL execution script
│   ├── export_json.sh                # Data export script
│   └── serve_frontend.sh             # Frontend server script
└── tests/
    ├── test_parse_xml.py             # XML parsing tests
    ├── test_clean_normalize.py       # Data cleaning tests
    └── test_categorize.py            # Categorization tests
```

## Development Workflow

### Scrum Board
🔗 **Project Management:** [Access our Scrum Board](https://github.com/users/[username]/projects/[project-number])

Our development process follows Agile methodologies with:
- **Sprint Duration**: 1 week
- **Board Columns**: To Do | In Progress | In Review | Done
- **Daily Standups**: [Meeting time/frequency]
- **Sprint Reviews**: [Schedule]

### Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/[username]/sms-xml-visualizer.git
   cd sms-xml-visualizer
   ```

2. **Set up environment:**
   ```bash
   cp .env.example .env
   pip install -r requirements.txt
   ```

3. **Run ETL Pipeline:**
   ```bash
   chmod +x scripts/run_etl.sh
   ./scripts/run_etl.sh
   ```

4. **Start Frontend:**
   ```bash
   chmod +x scripts/serve_frontend.sh
   ./scripts/serve_frontend.sh
   ```

## Features

### Current Sprint (Week 1)
- [x] Repository setup and team collaboration
- [x] System architecture design
- [x] Project structure organization
- [ ] ETL pipeline foundation
- [ ] Database schema design

### Planned Features
- **Data Processing**: XML parsing, data cleaning, transaction categorization
- **Analytics Dashboard**: Interactive charts and transaction summaries
- **Search & Filter**: Advanced transaction filtering capabilities
- **Export Functionality**: CSV/JSON data export options
- **API Integration**: RESTful API for data access
- **Real-time Updates**: Live data processing capabilities

## Technology Stack

- **Backend**: Python 3.8+, FastAPI, SQLite
- **Frontend**: HTML5, CSS3, JavaScript (ES6+), Chart.js
- **Data Processing**: lxml/ElementTree, pandas, python-dateutil
- **Development**: pytest, pre-commit hooks
- **Deployment**: Docker, GitHub Actions (planned)

## Contributing

1. Create a feature branch: `git checkout -b feature/your-feature-name`
2. Make your changes and commit: `git commit -m "Add your feature"`
3. Push to the branch: `git push origin feature/your-feature-name`
4. Submit a Pull Request for team review

## License

This project is licensed under the MIT License - see the LICENSE file for details.

---

**Last Updated:** $(date +"%Y-%m-%d")  
**Project Status:** 🚧 In Development (Week 1 - Foundation Setup)
