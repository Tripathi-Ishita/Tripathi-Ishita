<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img src="assets/hero.svg" width="100%" alt="Ishita Tripathi">
</picture>

**Software engineer · backend systems and applied GenAI**<br>
[Portfolio](https://tripathi-ishita.github.io) · [Resume](https://tripathi-ishita.github.io/Ishita_Tripathi_Resume.pdf)

I'm a software engineer focused on backend systems and applied AI. At Stryker, I implemented the new upload feature of an Angular web app for medical-device software updates. Files of up to 15 GB now upload in the background, and the feature is live in production. Now I'm building the backend of an AI study assistant in Python, with FastAPI and LangGraph.

Open to backend, full-stack and applied GenAI roles, in India and abroad.

## Experience

**Stryker** · R&D Intern, Gurugram · Jul 2025 – Jun 2026<br>
Application Upload Manager · Angular, TypeScript, RxJS, Web Workers

- Implemented the redesigned file-upload module in Stryker's existing web application, used for over-the-air software updates to medical devices. It is in production.
- Moved the existing hashing, chunking and upload of files up to 15 GB off the browser's main thread into Web Workers, so the app stays responsive during uploads.
- Replaced the page-blocking upload dialog with a dedicated upload page and a status panel, with live progress and cancellation.

## Projects

<a href="https://github.com/Tripathi-Ishita/ai-learning-companion"><img src="assets/cover-ai.svg" width="100%" alt="AI Learning Companion: step 1, a document uploaded in the sidebar; step 2, the question What is Docker? answered by the tutor agent"></a>

### AI Learning Companion
*In active development* · Python, FastAPI, LangGraph, LangChain, ChromaDB, pytest

Upload a document or a link, then ask about it. It works with PDFs, web pages, YouTube transcripts and notes, and every answer comes from your material, with the passages it was built from.

- An LLM router sends each question to one of three LangGraph agents: tutor, quiz or research. Conversation memory is saved in SQLite.
- Uploads are checked for type, size and unsafe file names, and a re-upload replaces the old chunks. Both are covered by pytest tests.
- Loading the models on first use cut the API's import time from 97 s to 20 s.

**In progress:** tests with a fake LLM in GitHub Actions CI. **Next:** PostgreSQL, JWT login, Docker Compose and an Angular frontend.

[Live demo](https://studybook-ai.streamlit.app) · [Code](https://github.com/Tripathi-Ishita/ai-learning-companion) · [Case study](https://tripathi-ishita.github.io/#ai-learning-companion)<br>
<sub>The demo sleeps when idle. If it's asleep, wake it and give it a minute.</sub>

<a href="https://github.com/Tripathi-Ishita/Task-Manager"><img src="assets/cover-task-manager.svg" width="100%" alt="Task Manager: start screen, day view, new task and delete dialog"></a>

### Task Manager
React Native, TypeScript, Zustand, AsyncStorage

An Android task planner: create, edit, complete and delete scheduled tasks across 10 categories, with week-based navigation and daily progress. One reusable form handles create and edit, with inline checks for missing fields, past start times and invalid time ranges. Tasks persist on the device, and live weather comes from the OpenWeather API.

[Live demo](https://task-manager-psi-beryl-84.vercel.app) · [Code](https://github.com/Tripathi-Ishita/Task-Manager) · [Case study](https://tripathi-ishita.github.io/#task-manager)

<a href="https://github.com/Tripathi-Ishita/V-Care"><img src="assets/cover-v-care.svg" width="100%" alt="V-Care: role choice, patient home, booking and doctor home"></a>

### V-Care
Flutter, Dart, Firebase

A healthcare app prototype with separate patient and doctor sides: appointment booking by time slot, medicine reminders and first-aid guidance. Firebase Authentication routes each role to its own app.

[Code](https://github.com/Tripathi-Ishita/V-Care) · [Case study](https://tripathi-ishita.github.io/#v-care)

## Education

**M.Tech, Computer Science and Engineering**, MNNIT Allahabad · 2026 · CGPA 8.70<br>
**B.Tech, Information Technology**, REC Bijnor · 2024 · CGPA 7.97<br>
**GATE 2024, Computer Science** · All India Rank 2,495

## Skills

**Backend and data:** Python, FastAPI, REST APIs, ChromaDB, Streamlit, Firebase<br>
**Applied GenAI:** RAG, LangChain, LangGraph, AI agents, Groq API<br>
**Frontend and mobile:** Angular, TypeScript, RxJS, Web Workers, React Native, Flutter<br>
**Foundations:** C++, data structures and algorithms, pytest, Git
