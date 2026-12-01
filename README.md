DEPTHIVE — Organizational Intelligence Platform

DEPTHIVE is a Streamlit-based organizational intelligence prototype designed to support data management, departmental insights, and data-driven decision-making.

Project Overview

DEPTHIVE aims to provide a centralized platform where organizational data can be managed, explored, and transformed into meaningful insights.

The project currently includes an authentication foundation, dashboard navigation, and a Data Hub for uploading and previewing datasets.

Key Features

- Premium dark-themed user interface
- Login and signup functionality
- Password recovery interface (prototype)
- SQLite-based user storage with salted scrypt password hashes
- CSV and Excel upload preview in Data Hub
- Authenticated navigation structure
- Custom and consistent UI styling
- Foundation for future organizational analytics

Technology Stack

- Language: Python 3.10+
- Framework: Streamlit
- Database: SQLite
- Data Processing: Pandas
- File Formats: CSV and Excel

Installation and Setup

1. Clone the Repository

git clone https://github.com/SrutySingh/Depthive.git
cd Depthive

2. Create a Virtual Environment

python -m venv .venv

3. Activate the Environment

Windows PowerShell:

.venv\Scripts\Activate.ps1

4. Install Dependencies

pip install -r requirements.txt

5. Run the Application

streamlit run app.py

If PowerShell blocks environment activation:

.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m streamlit run app.py

Project Structure

DEPTHIVE/
├── app.py
├── auth.py
├── data_processor.py
├── intelligence_engine.py
├── requirements.txt
├── README.md
└── .gitignore

Current Development Status

DEPTHIVE is currently a prototype foundation.

Planned development includes:

- Organization and department management
- Dataset persistence and column mapping
- KPI configuration and metric calculation
- Executive dashboards and department-level insights
- Risk analysis and recommendations
- Reports and audit trails
- Role-based authorization

Prototype Limitations

- Email verification and admin approval are not implemented.
- Password recovery does not currently send emails.
- Role-based authorization is not yet enforced.
- Analytics modules are navigation scaffolds until connected to validated data.
- Production deployment requires additional authentication, authorization, session security, rate limiting, secrets management, and other security controls.

Note: Use synthetic or explicitly authorized data for demonstrations.

Future Scope

DEPTHIVE aims to evolve into an organizational intelligence platform that transforms raw organizational data into actionable insights.

Developer

Shruti Singh

GitHub: "@SrutySingh" (https://github.com/SrutySingh)

---

If you find this project interesting, feel free to explore the repository and follow its development.
