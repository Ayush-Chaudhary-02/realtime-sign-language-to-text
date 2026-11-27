<div align="center">

<img src="frontend/public/images/bst-logo.png" alt="BST Logo" width="110" />

# 🎓 Campus Copilot

### Your entire campus. One intelligent agent.

**An AI-powered student portal for B.Tech CSE (AI & ML) — Batch 2026**
**Bosscoder School of Technology (BST), Bengaluru**

<br/>

![Next.js](https://img.shields.io/badge/Next.js-App_Router-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python_3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
<br/>
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F00?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Gemini_2.5_Flash-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)

![License: MIT](https://img.shields.io/badge/License-MIT-D9C9A7?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-7B263A?style=flat-square)
![Made in Bengaluru](https://img.shields.io/badge/Made_in-Bengaluru-172A46?style=flat-square)

[**Features**](#-key-features) · [**Architecture**](#-architecture) · [**Quick Start**](#-quick-start) · [**API**](#-core-api-endpoints) · [**Roadmap**](#-roadmap)

</div>

---

## 📖 Overview

Students juggle **WhatsApp groups, Excel sheets, PDFs, notice boards and portals** just to answer simple questions:

> *"What's my attendance in Data Structures?" · "How many classes can I safely skip?" · "When's the next long weekend?" · "What did I score in IA1 compared to my section?"*

**Campus Copilot** brings all of it into **one personalized portal** with an **AI assistant that actually knows your data**. Log in once, and every page — timetable, attendance, marks, assignments, and the AI's context — is scoped to *you*.

### Why it's different

| | Traditional Portals | Generic Chatbots | **Campus Copilot** |
|---|:---:|:---:|:---:|
| Personalized to your USN & section | ✅ | ❌ | ✅ |
| Answers in natural language | ❌ | ✅ | ✅ |
| Accurate numbers (no hallucinated attendance) | ✅ | ❌ | ✅ *deterministic tools* |
| Grounded in official syllabus & policies | ⚠️ | ❌ | ✅ *RAG over source docs* |
| Visual attendance heatmap | ❌ | ❌ | ✅ |

---

## 📸 Screenshots

> 💡 Add your screenshots to `docs/screenshots/` and they will appear here.

| Dashboard & Attendance Heatmap | Campus Copilot AI |
|:---:|:---:|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Copilot](docs/screenshots/copilot.png) |
| **IA1 Results Portal** | **Syllabus Viewer** |
| ![Results](docs/screenshots/results.png) | ![Syllabus](docs/screenshots/syllabus.png) |

---

## ✨ Key Features

<table>
<tr>
<td width="50%" valign="top">

### 🔐 Dual Authentication
**Google Sign-In (OAuth)** or **Email + USN** login. One login scopes the entire portal — timetable, attendance, marks, assignments, and AI context — to the authenticated student.

</td>
<td width="50%" valign="top">

### 📅 Attendance Heatmap Calendar
Interactive monthly calendar (**Aug – Dec 2026**) parsed straight from the official BST attendance workbook. Click any date for **slot-by-slot Present / Absent** logs mapped to your section's timetable.

</td>
</tr>
<tr>
<td valign="top">

### 📊 Subject-Wise Attendance Cards
Live per-subject percentages against the **75% eligibility threshold**, with smart **"safe skips"** and **"classes needed"** indicators.

</td>
<td valign="top">

### 🗓️ Section-Aware Timetables
Auto-loads **Section A (Ground Floor, Classroom 5)** or **Section B (Classroom 6)** weekly schedules.

</td>
</tr>
<tr>
<td valign="top">

### 📝 IA1 Results Portal
Overall score, section & cohort benchmarks, subject-wise comparison bars, and automatic **< 12/30 attention flags**.

</td>
<td valign="top">

### ✅ Assignments & Deadlines
Filter by **Pending / Completed / Overdue**, live countdowns, and completion toggles **synced with the AI assistant**.

</td>
</tr>
<tr>
<td valign="top">

### 📚 Official Syllabus Viewer
Searchable, verbatim **S-VYASA Regulation 2026** course documents with modules, COs, activities, lecture plans and resources.

</td>
<td valign="top">

### 👥 Leadership & Faculty Directory
Profiles with office hours, ratings, and key topics for BST leadership and Semester 1 faculty.

</td>
</tr>
</table>

### 🎨 Attendance Color Legend

| Color | Hex | Meaning |
|:---:|:---:|---|
| 🟩 | `#2E7D32` | All classes attended (4/4) |
| 🟨 | `#EAB308` | 3/4 classes attended |
| 🍑 | `#FDBA8C` | 2/4 classes attended |
| 🟧 | `#EA580C` | 1/4 classes attended |
| 🟥 | `#DC2626` | 0 classes attended |
| ⬜ | — | Holiday / weekend |

---

## 🤖 Meet the Copilot

The assistant is available as a **slide-over drawer** on every page or as a full-page **`/copilot`** view. It's built on **LangGraph** and follows one rule:

> **Numbers come from code. Knowledge comes from documents. The LLM only reasons and explains.**

| Question type | How it's answered | Example |
|---|---|---|
| 📈 Attendance | Deterministic Python tool | *"How many classes did I miss in October?"* |
| 🧮 Marks | Deterministic Python tool | *"How did I do in IA1 Maths vs my section?"* |
| ⏰ Assignments | Deterministic Python tool | *"What's my nearest deadline?"* |
| 🏖️ Holidays | Deterministic Python tool | *"When is the next 3+ day break?"* |
| 📚 Syllabus & policies | ChromaDB RAG retrieval | *"What topics are in Module 3 of BTBC112?"* |

Because attendance, marks and deadlines are computed by tools rather than generated by the model, the Copilot **does not invent numbers**.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U([👩‍🎓 Student]) --> FE

    subgraph FE [Frontend · Next.js]
        P[Dashboard · Results · Syllabus · Faculty]
        D[Copilot Drawer / page]
        A[NextAuth · Google OAuth + USN]
    end

    FE -->|REST| API

    subgraph BE [Backend · FastAPI]
        API[REST Routes]
        AG[LangGraph Agent]
        T[Deterministic Tools]
        R[RAG Retriever]
    end

    API --> AG
    AG --> T
    AG --> R
    AG <-->|reasoning| LLM[(Gemini 2.5 Flash)]

    T --> DB[(SQLite)]
    T --> XL[[Attendance .xlsx<br/>Pandas / OpenPyXL]]
    R --> VDB[(ChromaDB)]
    VDB --- DOCS[[Syllabus PDFs<br/>& Policies]]
```

### Copilot request flow

```mermaid
sequenceDiagram
    participant S as Student
    participant F as Next.js
    participant B as FastAPI /api/chat
    participant G as LangGraph Agent
    participant T as Tools / RAG
    participant L as Gemini

    S->>F: "Can I skip tomorrow's DSA class?"
    F->>B: message + session (USN, section)
    B->>G: invoke with student context
    G->>L: decide which tool to call
    L-->>G: call get_subject_attendance(usn, "DSA")
    G->>T: run tool
    T-->>G: 31/38 attended (81.6%)
    G->>L: compose answer from tool result
    L-->>G: final response
    G-->>F: "Yes — you'd stay at 79.5%, above 75%."
    F-->>S: rendered answer
```

---

## 🎨 Brand & Design System

A refined **collegiate-editorial** aesthetic:

| Role | Name | Hex |
|---|---|---|
| Primary / Navigation | Oxford Navy | `#172A46` |
| Accent / Alerts | Burgundy | `#7B263A` |
| Canvas / Background | Parchment | `#F6F2E9` |
| Secondary / Borders | Antique Gold | `#D9C9A7` |

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js (App Router) · React · TypeScript · Tailwind CSS |
| **Backend** | Python · FastAPI · SQLite · Pandas · OpenPyXL |
| **Agent** | LangGraph — stateful agent with deterministic tool calling |
| **RAG** | LangChain · ChromaDB (persistent local vector store) |
| **LLM** | Google Gemini `gemini-2.5-flash` via `langchain-google-genai` (free tier) |
| **Auth** | NextAuth.js · Google OAuth · Email + USN login |

---

## 📁 Project Structure

```plaintext
campus-copilot/
├── frontend/
│   ├── public/
│   │   └── images/                 # BST logo & leadership/faculty portraits
│   ├── src/
│   │   ├── app/                    # App Router pages: dashboard, results, syllabus, faculty, copilot
│   │   ├── components/             # AttendanceCalendar, SubjectCards, CopilotDrawer, ...
│   │   └── lib/                    # API client & auth helpers
│   └── package.json
├── backend/
│   ├── app/
│   │   ├── main.py                 # FastAPI entry point & REST routes
│   │   ├── agent.py                # LangGraph agent & deterministic tools
│   │   ├── rag.py                  # ChromaDB syllabus & policy indexer
│   │   └── attendance_parser.py    # Excel attendance workbook parser
│   ├── data/
│   │   ├── attendance-batch2026-2026-08-19.xlsx
│   │   └── syllabus/               # Official Semester 1 PDF documents
│   └── requirements.txt
├── docs/
│   └── screenshots/                # README images
├── .env.example
├── LICENSE
└── README.md
```

---

## ⚡ Quick Start

### Prerequisites

- **Node.js** v18+
- **Python** 3.10+
- A free **Gemini API key** from [Google AI Studio](https://aistudio.google.com/)

### 1️⃣ Clone

```bash
git clone https://github.com/<your-username>/campus-copilot-bst.git
cd campus-copilot-bst
```

### 2️⃣ Configure environment

```bash
cp .env.example .env
```

```env
# ── Backend ──────────────────────────────
GEMINI_API_KEY=your_free_gemini_api_key_here
ATTENDANCE_FILE=data/attendance-batch2026-2026-08-19.xlsx

# ── Frontend ─────────────────────────────
NEXT_PUBLIC_API_URL=http://localhost:8000

# ── Optional: Google OAuth ───────────────
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
NEXTAUTH_SECRET=your_random_secret
```

> [!TIP]
> Generate a `NEXTAUTH_SECRET` with `openssl rand -base64 32`.

> [!WARNING]
> Never commit `.env`. Keep it listed in `.gitignore`.

### 3️⃣ Start the backend

<details open>
<summary><b>macOS / Linux</b></summary>

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```
</details>

<details>
<summary><b>Windows</b></summary>

```powershell
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```
</details>

API → **http://localhost:8000** · Swagger docs → **http://localhost:8000/docs**

### 4️⃣ Start the frontend

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:3000** and log in. 🎉

---

## 🔌 Core API Endpoints

| Method | Endpoint | Description |
|:---:|---|---|
| `POST` | `/api/auth/login` | Authenticate via Email + USN or Google OAuth |
| `GET` | `/api/attendance/{usn}` | Daily calendar logs, monthly totals, subject-wise % |
| `GET` | `/api/marks/{usn}` | IA1 marks with section & cohort benchmarks |
| `GET` `POST` | `/api/assignments/{usn}` | Fetch or toggle assignment completion |
| `GET` | `/api/timetable/{section}` | Section A / B weekly schedule |
| `GET` | `/api/syllabus` | Full Semester 1 S-VYASA Regulation 2026 curriculum |
| `GET` | `/api/faculty` | Leadership & Semester 1 faculty directory |
| `POST` | `/api/chat` | LangGraph Copilot — tool calling + RAG |

<details>
<summary><b>Example: chat with the Copilot via cURL</b></summary>

```bash
curl -X POST http://localhost:8000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"usn": "<YOUR_USN>", "message": "What is my attendance in each subject?"}'
```
</details>

---

## 🧰 Troubleshooting

<details>
<summary><b><code>GEMINI_API_KEY</code> not found / 401 from Gemini</b></summary>

Make sure `.env` is in the folder the backend is started from (or the project root, depending on your config), and restart `uvicorn` after editing it.
</details>

<details>
<summary><b>Frontend shows "Network Error"</b></summary>

Check that the backend is running on port `8000` and that `NEXT_PUBLIC_API_URL` matches. Restart `npm run dev` after changing env variables.
</details>

<details>
<summary><b>Copilot doesn't know syllabus content</b></summary>

The ChromaDB index may be empty. Confirm the PDFs exist in `backend/data/syllabus/` and that the indexer in `rag.py` ran on startup.
</details>

<details>
<summary><b>Google Sign-In fails</b></summary>

Add `http://localhost:3000/api/auth/callback/google` as an authorized redirect URI in your Google Cloud OAuth client.
</details>

---

## 🗺️ Roadmap

- [x] Attendance heatmap calendar
- [x] Subject-wise attendance with safe-skip calculator
- [x] IA1 results portal with benchmarks
- [x] LangGraph Copilot with tools + RAG
- [ ] IA2 & semester-end results
- [ ] Push / email reminders for deadlines
- [ ] Mobile-first PWA
- [ ] Admin dashboard for faculty uploads
- [ ] Multi-semester support

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repo
2. Create a branch: `git checkout -b feature/amazing-feature`
3. Commit: `git commit -m "feat: add amazing feature"`
4. Push: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 🏫 Built For

<div align="center">

**Bosscoder School of Technology (BST), Bengaluru**
B.Tech in Computer Science & Engineering (AI & ML) · Batch 2026

*Leadership:* Manish Garg (Director) · Rajat Garg (Co-Director)
*Semester 1 Faculty:* Ankur Raj · Pavitra Lalwani · Nishkarsh Saxena · Manish Garg

</div>

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

<div align="center">

<br/>

**⭐ If Campus Copilot helped you, consider giving it a star!**

<sub>Made with ☕ and a lot of attendance anxiety in Bengaluru.</sub>

</div>
