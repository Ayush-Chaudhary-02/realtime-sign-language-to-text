<div align="center">

<img width="75" height="70" alt="image" src="https://github.com/user-attachments/assets/e0e54c43-f8ff-432d-a2f3-27bb4a2fa4d2" />


# 🎓 Bosscoder School of Technology

### Your entire campus. One intelligent agent — meet **Lexis**.

**An AI-powered student portal for B.Tech CSE (AI & ML), Batch 2026**
**Bosscoder School of Technology (BST), Bengaluru**

🟢 **Powered by real-time campus data**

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
![Real-time Data](https://img.shields.io/badge/Data-Real--time-2E7D32?style=flat-square)
![Made in Bengaluru](https://img.shields.io/badge/Made_in-Bengaluru-172A46?style=flat-square)

[**Features**](#features) · [**Lexis AI**](#lexis) · [**Architecture**](#architecture) · [**Quick Start**](#quick-start) · [**Login**](#login) · [**API**](#api) · [**Roadmap**](#roadmap)

</div>

---

<a id="overview"></a>

## 📖 Overview

Students at **Bosscoder School of Technology** juggle **WhatsApp groups, Excel sheets, PDFs, notice boards and portals** just to answer simple questions:

> *"What's my attendance in Data Structures?" · "How many classes can I safely skip?" · "When's the next long weekend?" · "What did I score in IA1 compared to my section?"*

**Campus Copilot** brings all of it into **one personalized portal**, with **Lexis**, an AI assistant that actually knows your data. Log in once, and every page (timetable, attendance, marks, assignments, and Lexis's context) is scoped to *you*.

> [!IMPORTANT]
> **Everything is based on real-time data.** Attendance, IA1 marks, assignments, timetables and deadlines are pulled live from official Bosscoder School of Technology records. Nothing is a mock-up, and Lexis always answers from the latest data available.

### Why it's different

| | Traditional Portals | Generic Chatbots | **Campus Copilot + Lexis** |
|---|:---:|:---:|:---:|
| Personalized to your USN & section | ✅ | ❌ | ✅ |
| Answers in natural language | ❌ | ✅ | ✅ |
| Real-time campus data | ⚠️ | ❌ | ✅ |
| Accurate numbers (no hallucinated attendance) | ✅ | ❌ | ✅ *deterministic tools* |
| Grounded in official syllabus & policies | ⚠️ | ❌ | ✅ *RAG over source docs* |
| Visual attendance heatmap | ❌ | ❌ | ✅ |

---

## 📸 Screenshots

<table>
  <tr>
    <th width="50%">Dashboard & Attendance Heatmap</th>
    <th width="50%">Lexis AI Assistant</th>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/57e42641-67b4-4720-a2b9-e6017d353e8d" alt="Dashboard" width="100%" /></td>
    <td><img src="https://github.com/user-attachments/assets/0079f0f9-cba3-480c-8f5f-dc7a485bb680" alt="Lexis AI Assistant" width="100%" /></td>
  </tr>
  <tr>
    <th>IA1 Results Portal</th>
    <th>Syllabus Viewer</th>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/7d007096-2523-4540-a025-c90df0308bf8" alt="IA1 Results Portal" width="100%" /></td>
    <td><img src="https://github.com/user-attachments/assets/09a495e8-2de1-4bf6-a67f-5abc99749aa8" alt="Syllabus Viewer" width="100%" /></td>
  </tr>
</table>

## ✨ Key Features

<table>
<tr>
<td width="50%" valign="top">

### 🔐 Simple Login
Sign in with just your **Email ID + USN** (or Google Sign-In). One login scopes the entire portal (timetable, attendance, marks, assignments, and Lexis) to the authenticated student.

</td>
<td width="50%" valign="top">

### 📅 Attendance Heatmap Calendar
Interactive monthly calendar (**Aug – Dec 2026**) built from **real-time** BST attendance records. Click any date for **slot-by-slot Present / Absent** logs mapped to your section's timetable.

</td>
</tr>
<tr>
<td valign="top">

### 📊 Subject-Wise Attendance Cards
Live per-subject percentages against the **75% eligibility threshold**, with smart **"safe skips"** and **"classes needed"** indicators.

</td>
<td valign="top">

### 📆 Section-Aware Timetables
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
Filter by **Pending / Completed / Overdue**, live countdowns, and completion toggles **synced with Lexis**.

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

<a id="lexis"></a>

## 🤖 Meet Lexis — Your Campus AI

**Lexis** is the AI assistant built into Campus Copilot. Open it from the **slide-over drawer** on any page or the full-page chat view. Lexis runs on **LangGraph** and follows one rule:

> **Numbers come from code. Knowledge comes from documents. The LLM only reasons and explains.**

| Question type | How Lexis answers | Example |
|---|---|---|
| 📈 Attendance | Deterministic Python tool on real-time data | *"How many classes did I miss in October?"* |
| 🧮 Marks | Deterministic Python tool on real-time data | *"How did I do in IA1 Maths vs my section?"* |
| ⏰ Assignments | Deterministic Python tool on real-time data | *"What's my nearest deadline?"* |
| 🏖 Holidays | Deterministic Python tool | *"When is the next 3+ day break?"* |
| 📚 Syllabus & policies | ChromaDB RAG retrieval | *"What topics are in Module 3 of BTBC112?"* |

Because attendance, marks and deadlines are computed by tools from **live data** rather than generated by the model, **Lexis does not invent numbers**.

---

<a id="architecture"></a>

## 🧱 Architecture

```text
┌──────────────┐        ┌────────────────────────────────────┐
│   Student    │──────▶ │         FRONTEND · Next.js         │
└──────────────┘        │  Dashboard · Results · Syllabus    │
                        │  Faculty · Lexis Chat              │
                        │  NextAuth (Google OAuth + USN)     │
                        └─────────────────┬──────────────────┘
                                          │ REST API
                                          ▼
                        ┌────────────────────────────────────┐
                        │          BACKEND · FastAPI         │
                        │         REST Routes  /api/*        │
                        └─────────────────┬──────────────────┘
                                          │
                                          ▼
                        ┌────────────────────────────────────┐
                        │      LEXIS · LangGraph Agent       │◀────▶  Gemini 2.5 Flash
                        └──────────┬──────────────┬──────────┘        (reasoning)
                                   │              │
                    ┌──────────────▼───┐    ┌─────▼──────────────┐
                    │ Deterministic    │    │   RAG Retriever    │
                    │ Python Tools     │    │   (LangChain)      │
                    └───┬──────────┬───┘    └─────────┬──────────┘
                        │          │                  │
                        ▼          ▼                  ▼
                    ┌────────┐ ┌──────────────┐ ┌──────────────┐
                    │ SQLite │ │ Attendance   │ │  ChromaDB    │
                    │        │ │ .xlsx        │ │  Syllabus &  │
                    │        │ │ (Pandas)     │ │  Policies    │
                    └────────┘ └──────────────┘ └──────────────┘
```

> All data sources above are read in **real time**, so every page and every Lexis answer reflects the latest records.

### How Lexis answers a question

| Step | What happens | Example |
|:---:|---|---|
| 1 | Student asks a question in the Lexis chat | *"Can I skip tomorrow's DSA class?"* |
| 2 | Next.js sends the message with the student's session (USN, section) to `POST /api/chat` | `{ usn, message }` |
| 3 | The LangGraph agent asks Gemini which tool to use | → `get_subject_attendance(usn, "DSA")` |
| 4 | The tool reads **real-time** attendance data | `31 / 38 attended (81.6%)` |
| 5 | Gemini turns the tool result into a clear answer | *"Yes, you'd stay at 79.5%, above the 75% limit."* |
| 6 | The answer appears in the chat | ✅ |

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

## 🔧 Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js (App Router) · React · TypeScript · Tailwind CSS |
| **Backend** | Python · FastAPI · SQLite · Pandas · OpenPyXL |
| **AI Agent (Lexis)** | LangGraph — stateful agent with deterministic tool calling |
| **RAG** | LangChain · ChromaDB (persistent local vector store) |
| **LLM** | Google Gemini `gemini-2.5-flash` via `langchain-google-genai` (free tier) |
| **Auth** | NextAuth.js · Email ID + USN login · Google OAuth |

---

## 📁 Project Structure

```plaintext
campus-copilot/
├── frontend/
│   ├── public/
│   │   └── images/                 # BST logo & leadership/faculty portraits
│   ├── src/
│   │   ├── app/                    # App Router pages: dashboard, results, syllabus, faculty, copilot (Lexis)
│   │   ├── components/             # AttendanceCalendar, SubjectCards, CopilotDrawer (Lexis), ...
│   │   └── lib/                    # API client & auth helpers
│   └── package.json
├── backend/
│   ├── app/
│   │   ├── main.py                 # FastAPI entry point & REST routes
│   │   ├── agent.py                # Lexis: LangGraph agent & deterministic tools
│   │   ├── rag.py                  # ChromaDB syllabus & policy indexer
│   │   └── attendance_parser.py    # Attendance data parser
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

<a id="quick-start"></a>

## ⚡ Quick Start

### Prerequisites

- **Node.js** v18+
- **Python** 3.10+
- A free **Gemini API key** from [Google AI Studio](https://aistudio.google.com/)

### 1. Clone

```bash
git clone https://github.com/<your-username>/campus-copilot-bst.git
cd campus-copilot-bst
```

### 2. Configure environment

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

### 3. Start the backend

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

### 4. Start the frontend

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:3000** and log in. 🎉

---

<a id="login"></a>

## 🔑 Login Credentials

Campus Copilot uses only **two credentials** to sign in:

| Field | What to enter |
|---|---|
| 📧 **Email ID** | Your registered Gmail address |
| 🆔 **USN** | Your University Seat Number (used as the password) |

**Steps to log in:**

1. Open **http://localhost:3000**
2. Enter your **Email ID**
3. Enter your **USN** in the password field
4. Click **Login**. The portal loads your section, timetable, real-time attendance, marks and assignments automatically.


### ✅ Working Test Accounts

These accounts are active and can be used to explore the portal:

| # | Email ID | USN |
|:---:|---|---|
| 1 | `shatri2009@gmail.com` | `23926208100` |
| 2 | `yashkhemnani523@gmail.com` | `23926208012` |
| 3 | `shuklamarsh@gmail.com` | `23926208078` |
| 4 | `yashrajgurejani@gmail.com` | `23926208161` |
| 5 | `chaudharyayush9315@gmail.com` | `23926208001` |

---

<a id="api"></a>

## 🔌 Core API Endpoints

| Method | Endpoint | Description |
|:---:|---|---|
| `POST` | `/api/auth/login` | Authenticate via Email ID + USN or Google OAuth |
| `GET` | `/api/attendance/{usn}` | Real-time daily logs, monthly totals, subject-wise % |
| `GET` | `/api/marks/{usn}` | IA1 marks with section & cohort benchmarks |
| `GET` `POST` | `/api/assignments/{usn}` | Fetch or toggle assignment completion |
| `GET` | `/api/timetable/{section}` | Section A / B weekly schedule |
| `GET` | `/api/syllabus` | Full Semester 1 S-VYASA Regulation 2026 curriculum |
| `GET` | `/api/faculty` | Leadership & Semester 1 faculty directory |
| `POST` | `/api/chat` | Chat with Lexis (LangGraph tool calling + RAG) |

<details>
<summary><b>Example: chat with Lexis via cURL</b></summary>

```bash
curl -X POST http://localhost:8000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"usn": "23926208100", "message": "What is my attendance in each subject?"}'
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
<summary><b>Lexis doesn't know syllabus content</b></summary>

The ChromaDB index may be empty. Confirm the PDFs exist in `backend/data/syllabus/` and that the indexer in `rag.py` ran on startup.
</details>

<details>
<summary><b>Login fails with correct Email ID + USN</b></summary>

Check for extra spaces, and make sure the Email ID is entered in lowercase exactly as listed.
</details>

<details>
<summary><b>Google Sign-In fails</b></summary>

Add `http://localhost:3000/api/auth/callback/google` as an authorized redirect URI in your Google Cloud OAuth client.
</details>

---

<a id="roadmap"></a>

## 🧭 Roadmap

- [x] Real-time attendance heatmap calendar
- [x] Subject-wise attendance with safe-skip calculator
- [x] IA1 results portal with benchmarks
- [x] Lexis AI assistant with tools + RAG
- [ ] IA2 & semester-end results
- [ ] Push / email reminders for deadlines
- [ ] Mobile-first PWA
- [ ] Admin dashboard for faculty uploads
- [ ] Multi-semester support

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

**Campus Copilot · Lexis AI · Bosscoder School of Technology**

<sub>Made with ☕ and a lot of attendance anxiety in Bengaluru.</sub>

</div>
