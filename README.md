# 🧩 Mini Project 2 — MongoDB & Flask Integration

## 🧭 Project Overview
This project demonstrates how to design and implement a **MongoDB-backed Flask API** for managing job listings.  
The system includes:
- Data import from CSV files into MongoDB collections  
- A Python API layer using **Flask** and **PyMongo**  
- Query endpoints for filtering jobs, companies, salaries, industries, and experience levels  

---

## 🧱 Schema Design
Three main collections are used:

1. **jobs** – embedded with job details, requirements, and references to company and industry IDs  
2. **companies** – referenced by `company_id`  
3. **industries** – referenced by `industry_id`

**Example document (jobs):**
```json
{
  "job_id": "JOB001",
  "title": "Quantitative Researcher",
  "company_id": 0,
  "industry_id": 2,
  "requirements": {
    "skills": ["Python", "R", "Risk Analysis"],
    "years_of_experience": "3-5",
    "education_level": "Masters"
  },
  "salary": { "min": 48000, "max": 65000, "currency": "USD" },
  "status": "active"
}
```

> **Design rationale:** A hybrid model — small reusable entities (`companies`, `industries`) are referenced; job-specific details are embedded in `jobs`. This keeps writes simple while still allowing efficient joins via `$lookup` when needed.

---

## ⚙️ Setup Instructions

### 1️⃣ Prerequisites
Install the following:
- **Python 3.10+**
- **MongoDB** (running locally or via Docker)
- Required Python libraries:
  ```bash
  pip install flask pymongo
  ```

### 2️⃣ Import CSV Data
Run the import script:
```bash
python import_data.py
```
This populates MongoDB database **careerhub** with:
- `jobs`
- `companies`
- `industries`

Verify the import:
```bash
mongo
use careerhub
show collections
db.jobs.countDocuments()
```

### 3️⃣ Start Flask Server
Run:
```bash
python app.py
```
If successful, Flask displays:
```
* Running on http://localhost:5000
```

> **Mongo connection string tip:** If MongoDB has authentication enabled, use  
> `mongodb://<user>:<pass>@localhost:27017/?authSource=admin`

---

## 🚀 API Endpoints

| Endpoint | Method | Description | Example |
|-----------|--------|-------------|----------|
| `/` | GET | Homepage JSON message | `GET http://localhost:5000/` |
| `/create/jobPost` | POST | Add a new job posting | Body: JSON job details |
| `/job/<job_id>` | GET | Retrieve job by ID | `/job/JOB001` |
| `/jobs/industry/<industry_name>` | GET | Find jobs by industry (case-insensitive) | `/jobs/industry/Technology` |
| `/jobs/employer/<company_name>` | GET | Find jobs by employer (case-insensitive) | `/jobs/employer/Quantum Finance Group` |
| `/jobs/salary?min_salary=40000&max_salary=70000` | GET | Find jobs by salary range | `/jobs/salary?min_salary=40000&max_salary=70000` |
| `/jobs/location/<location>` | GET | Find jobs by location (URL-safe) | `/jobs/location/Nashville%2C%20TN` |
| `/jobs/skill/<skill_name>` | GET | Find jobs requiring a single skill | `/jobs/skill/Python` |
| `/jobs/skills/<skill1&skill2&...>` | GET | Find jobs requiring **all** the listed skills | `/jobs/skills/Python&SQL` |
| `/jobs/degree/<degree_name>` | GET | Find jobs by degree requirement | `/jobs/degree/Bachelor` |
| `/jobs/experience/<experience_level>` | GET | Find jobs by experience level (`Entry`, `Mid`, `Senior`) | `/jobs/experience/Entry` |
| `/companies` | GET | List companies currently hiring (≥1 active job) | `/companies` |
| `/update/job/<job_id>` | PUT | Partially update a job posting | `/update/job/JOB001` |
| `/delete/job/<job_id>` | DELETE | Delete a job posting | `/delete/job/JOB001` |

---

## 🧪 Testing with Postman

1. Open **Postman**.
2. Set base URL: `http://localhost:5000`.
3. Try these examples:
   - `GET /jobs/industry/Technology` → list all technology jobs  
   - `GET /companies` → list companies currently hiring  
   - `GET /jobs/experience/Mid` → list mid-level positions  
   - `GET /jobs/salary?min_salary=40000&max_salary=70000` → salary filter
4. Include **screenshots** of successful responses for grading.

---

## 🧩 Experience Levels Mapping

The dataset represents experience as ranges, e.g. `"1-3"`, `"3-5 years"`, `"6-10"`.  
For the `/jobs/experience/<experience_level>` endpoint, ranges are mapped as:

- **Entry**: `["1-3", "2-4", "3-5"]`  
- **Mid**: `["3-5 years", "4-6", "4-7"]`  
- **Senior**: `["5-7", "5-8", "6-10"]`

This allows friendly queries such as `/jobs/experience/Entry` while matching the underlying ranges.

---

## 🏢 Companies That Are Hiring

The `/companies` endpoint returns companies that have **at least one open job** (`status: "active"`).  
Implementation detail: it uses `db.jobs.distinct("company_id", {"status": "active"})` and then fetches those companies, sorted by name.

Example response:
```json
{
  "total_companies": 47,
  "companies": [
    { "company_id": 0, "name": "Quantum Finance Group" },
    { "company_id": 2, "name": "HealthSync Systems" }
  ]
}
```

---

## 🧠 Troubleshooting

- **404 on `/job/<job_id>` but job exists?**  
  Ensure the Flask app connects to the same DB instance you imported into, e.g.  
  `mongodb://admin:admin123@localhost:27017/?authSource=admin`

- **Industry/Employer search returns empty results**  
  Ensure the query is case-insensitive (use `$regex` with `i` option), and the company/industry names exist in your database.

- **ObjectId not JSON serializable**  
  Convert MongoDB `_id` to string before returning JSON:
  ```python
  doc["_id"] = str(doc["_id"])
  ```

- **Docker users**  
  If Flask runs in a container, `localhost` refers to the container itself. Use the service name or host IP, or a Compose network alias like `mongo`:
  `mongodb://admin:admin123@mongo:27017/?authSource=admin`


---

## 👩‍💻 Author
**Siyang Zhao (Margot)**  
Vanderbilt University — M.S. in Data Science  
**Mini Project 2:** Flask + MongoDB Integration
