# 🚀 NEP 2020 – Multidisciplinary AI Timetable Solver

### 🧠 Intelligent Academic Scheduling Powered by AI & Constraint Optimization


  **Reimagining University Timetable Management Through Artificial Intelligence**

  An intelligent academic scheduling platform designed to automate complex university timetables, optimize institutional resources, and support multidisciplinary education.

---

## 🌟 Project Overview

The **NEP 2020 – Multidisciplinary AI Timetable Solver** is an intelligent academic scheduling platform developed to simplify and automate the complex process of university timetable generation.

Traditional timetable preparation involves several challenges, including faculty availability, classroom allocation, subject requirements, laboratory scheduling, and overlapping academic sessions.

This project addresses these challenges through an AI-powered scheduling agent integrated with the **Google OR-Tools CP-SAT optimization engine**.

The system analyzes academic requirements, processes natural-language scheduling instructions, validates constraints, and generates optimized academic timetables.

Designed with the multidisciplinary vision of the National Education Policy (NEP) 2020 in mind, the platform provides a foundation for flexible academic scheduling and future interdisciplinary course integration.

### 🎯 Our Vision

To transform traditional academic scheduling into an intelligent, automated, and resource-efficient process using AI and optimization technology.

---

## ✨ Key Features

### 🤖 1. AI-Powered Scheduling Agent
- Intelligent timetable generation workflow.
- Natural-language constraint input.
- Automatic constraint parsing using regex and keyword matching.
- Automated scheduling analysis.
- Timetable modification and regeneration.
- Scheduling process logs and status tracking.

### ⚡ 2. Advanced Optimization Engine
- Google OR-Tools CP-SAT constraint programming.
- Teacher availability validation.
- Classroom availability validation.
- Subject session requirement management.
- Laboratory scheduling with consecutive time slots.
- Hard and soft scheduling constraints.
- Optimized academic resource allocation.

### 📅 3. Smart Timetable Management
- Automatic weekly timetable generation.
- Multiple division support.
- Subject and faculty assignment.
- Classroom and laboratory allocation.
- Saved timetable management.
- Timetable visualization.

### 🔍 4. Intelligent Conflict Detection
- Teacher scheduling conflict detection.
- Classroom allocation conflict detection.
- Availability validation.
- Session requirement validation.
- Automated conflict reports.

### 📊 5. Academic Management Dashboard
- Teacher management.
- Subject management.
- Classroom management.
- Class and division management.
- Teacher availability management.
- Classroom availability management.
- Academic requirement configuration.

### 📁 6. Export & Reporting
- PDF timetable export.
- Excel timetable export.
- Conflict reports.
- Timetable generation history.
- Optimization score reporting.

### 🔐 7. Authentication & Security
- JWT-based authentication.
- Secure password hashing.
- Protected application routes.
- User registration and login.

---

## 🧠 AI Scheduling Workflow

The system uses a single AI scheduling agent to coordinate the complete timetable generation process.

```text
             USER INPUT
                  |
                  v
          INPUT ANALYSIS
                  |
                  v
       NATURAL LANGUAGE PARSING
                  |
                  v
        CONSTRAINT VALIDATION
                  |
          +-------+-------+
          |               |
          v               v
     TEACHER           CLASSROOM
    AVAILABILITY      AVAILABILITY
          |               |
          +-------+-------+
                  |
                  v
       GOOGLE OR-TOOLS CP-SAT
          OPTIMIZATION ENGINE
                  |
                  v
        TIMETABLE GENERATION
                  |
                  v
       POST-GENERATION VALIDATION
                  |
          +-------+-------+
          |               |
          v               v
       VALID           CONFLICT
     TIMETABLE        DETECTION
          |
          v
       MYSQL DATABASE
          |
          v
       REACT DASHBOARD
          |
          v
       PDF / EXCEL EXPORT
```

### How It Works

1. **Input Analysis:** Collects academic scheduling requirements.
2. **Natural Language Parsing:** Extracts scheduling instructions using regex and keyword matching.
3. **Constraint Validation:** Validates academic and scheduling requirements.
4. **Availability Analysis:** Checks faculty and classroom availability.
5. **AI Optimization:** Uses Google OR-Tools CP-SAT to generate timetable assignments.
6. **Conflict Detection:** Validates the generated timetable against scheduling constraints.
7. **Timetable Storage:** Saves generated timetables and agent execution logs in MySQL.
8. **Visualization:** Displays the generated timetable through the React frontend.

---

## 🏗️ System Architecture

The application follows a modular full-stack architecture.

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React.js | User interface and dashboard |
| API Layer | Flask REST API | Backend communication |
| AI Agent | Python | Scheduling workflow |
| NLP Processing | Regex and keyword matching | Constraint extraction |
| Optimization | Google OR-Tools CP-SAT | Timetable optimization |
| Database | MySQL 8 | Academic data storage |
| Authentication | JWT | User authentication |
| Reporting | ReportLab, OpenPyXL | PDF and Excel exports |

---

## 🛠️ Technology Stack

**Frontend**
- React.js 18
- JavaScript
- React Router
- Axios
- Lucide React
- CSS

**Backend**
- Python 3.10+
- Flask 3
- Flask REST API
- Flask-CORS
- Flask-JWT-Extended

**Artificial Intelligence & Optimization**
- Google OR-Tools
- CP-SAT Constraint Programming
- Python Regex
- Rule-based Natural Language Processing

**Database**
- MySQL 8
- MySQL Connector

**Reporting**
- ReportLab
- OpenPyXL

---

## 📂 Project Structure

```text
NEP-2020-AI-Timetable-Solver/
│
├── backend/
│   ├── agent/
│   │   ├── __init__.py
│   │   ├── constraint_parser.py
│   │   ├── optimizer.py
│   │   ├── timetable_agent.py
│   │   └── validator.py
│   │
│   ├── models/
│   │   ├── classroom.py
│   │   ├── division.py
│   │   ├── subject.py
│   │   ├── teacher.py
│   │   └── timetable.py
│   │
│   ├── routes/
│   │   ├── agent_routes.py
│   │   ├── auth_routes.py
│   │   ├── classroom_routes.py
│   │   ├── division_routes.py
│   │   ├── subject_routes.py
│   │   ├── teacher_routes.py
│   │   └── timetable_routes.py
│   │
│   ├── utils/
│   │   └── database.py
│   │
│   ├── app.py
│   ├── config.py
│   └── requirements.txt
│
├── database/
│   ├── schema.sql
│   └── seed.sql
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── index.jsx
│   │
│   └── package.json
│
├── .gitignore
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites

Install the following before running the application:

- Python 3.10 or above
- Node.js 18 or above
- MySQL 8
- Git
- VS Code (recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Aswini-ox/NEP-2020-AI-Timetable-Solver.git

cd NEP-2020-AI-Timetable-Solver
```

### Step 2: Configure the MySQL Database

Start your MySQL server.

Create the database and tables using:

```bash
mysql -u root -p < database/schema.sql
```

Insert the sample data:

```bash
mysql -u root -p ai_timetable_agent < database/seed.sql
```

### Step 3: Configure the Backend

Navigate to the backend folder:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Configure your database credentials through environment variables or your local environment configuration.

Example:

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=ai_timetable_agent
```

Start the backend:

```bash
python app.py
```

Backend URL:

`http://localhost:5000`

### Step 4: Configure the Frontend

Open a new terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the React application:

```bash
npm start
```

Frontend URL:

`http://localhost:3000`

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/login` | User login |
| POST | `/api/auth/register` | User registration |
| GET | `/api/teachers/` | Retrieve teachers |
| POST | `/api/teachers/` | Add teacher |
| GET | `/api/subjects/` | Retrieve subjects |
| GET | `/api/classrooms/` | Retrieve classrooms |
| GET | `/api/divisions/` | Retrieve divisions |
| GET | `/api/divisions/classes` | Retrieve classes |
| POST | `/api/agent/analyze` | Analyze natural-language constraints |
| POST | `/api/agent/generate` | Generate optimized timetable |
| GET | `/api/timetables/` | Retrieve saved timetables |
| GET | `/api/timetables/:id` | Retrieve timetable details |
| GET | `/api/timetables/:id/export/pdf` | Export timetable as PDF |
| GET | `/api/timetables/:id/export/excel` | Export timetable as Excel |
| GET | `/api/health` | Check backend status |

---

## 🧪 Example AI Scheduling Request

The scheduling agent accepts natural-language instructions.

Example:

```json
{
  "class_id": 1,
  "division_ids": [1, 2],
  "nl_input": "Prof. Sharma not available on Friday. ML needs 2 sessions per week.",
  "name": "TY CSE Semester 5",
  "time_limit": 60
}
```

The system analyzes the instructions, applies the recognized scheduling constraints and runs the optimization engine.

---

## 📅 Academic Scheduling Structure

The current scheduling configuration supports five academic days and six one-hour teaching slots per day.

| Period | Time |
|---|---|
| Period 1 | 10:00 AM – 11:00 AM |
| Period 2 | 11:00 AM – 12:00 PM |
| Break | 12:00 PM – 12:40 PM |
| Period 3 | 12:40 PM – 1:40 PM |
| Period 4 | 1:40 PM – 2:40 PM |
| Break | 2:40 PM – 2:50 PM |
| Period 5 | 2:50 PM – 3:50 PM |
| Period 6 | 3:50 PM – 4:50 PM |

Laboratory sessions occupy two consecutive teaching slots.

---

## 🎓 NEP 2020 Alignment

The project is designed to support the multidisciplinary and flexible academic scheduling vision associated with the National Education Policy 2020.

Potential academic applications include:

- Multidisciplinary course combinations.
- Interdepartmental subject coordination.
- Flexible elective scheduling.
- Faculty and classroom resource optimization.
- Academic timetable management across divisions.
- Future credit-based course scheduling support.

The current implementation provides the timetable optimization foundation. Advanced elective and credit-based scheduling capabilities are planned enhancements.

---

## 🚀 Future Enhancements

We aim to extend the platform with more advanced intelligent scheduling capabilities.

- 🧠 LLM-powered natural-language scheduling assistant.
- 🎓 Multidisciplinary elective recommendation engine.
- 🔬 Flexible credit-based academic scheduling.
- ⚡ Genetic algorithm-based alternative timetable generation.
- 📊 Predictive classroom utilization analytics.
- 🔍 Explainable AI scheduling recommendations.
- 🌐 Cloud-based deployment.
- 📱 Mobile-responsive application.
- 📅 Google Calendar integration.
- 🔔 Automated academic schedule notifications.

---

## 🎯 Project Information

| Category | Details |
|---|---|
| Project ID | PS-025 |
| Project Title | NEP 2020 Multidisciplinary AI Timetable Solver |
| Domain | Artificial Intelligence |
| Project Type | Full-Stack AI Application |
| Frontend | React.js |
| Backend | Python Flask |
| Database | MySQL |
| Optimization Engine | Google OR-Tools CP-SAT |
| Academic Focus | Multidisciplinary Scheduling |

---

## 👩‍💻 Developer

**Aswini R I**

Computer Science and Engineering Student

Interests: Artificial Intelligence, Full-Stack Development, Cloud Computing and Intelligent Automation.

GitHub: [@Aswini-ox](https://github.com/Aswini-ox)

**Project Repository:**

[NEP-2020-AI-Timetable-Solver](https://github.com/Aswini-ox/NEP-2020-AI-Timetable-Solver)

---

## ⭐ Support the Project

If you find this project useful and interesting, please consider giving it a ⭐ on GitHub!

Your support motivates us to continue improving intelligent academic scheduling solutions.

**Built with ❤️ using Artificial Intelligence, Constraint Optimization, and Full-Stack Development.**

### Smart Scheduling. Better Education. A Future Powered by AI. 🚀
