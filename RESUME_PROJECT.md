# AskPDF — Resume Entries

> Ready-to-paste resume content for the **AskPDF** project. Tailored for **Full-Stack Developer (with AI knowledge)** roles at the **entry-level / intern** level. Pick whichever format best fits your resume layout.

---

## 🔗 Project Links

- **GitHub:** *(add your repo URL)*
- **Live Demo:** https://askpdf-vlti.onrender.com/
- **Tech:** React 19 · TypeScript · Node.js · Express 5 · LangChain · LangGraph · Google Gemini AI · PostgreSQL (pgvector) · Redis · TailwindCSS · Vite · Multer

---

## ✅ Option 1 — Standard "Projects" Entry (Recommended)

**AskPDF — AI-Powered PDF Question Answering App** | [Live Demo](https://askpdf-vlti.onrender.com/) | `React` `TypeScript` `Node.js` `Express` `LangChain` `Gemini AI` `PostgreSQL` `Redis` `TailwindCSS`

- Built a full-stack **Retrieval-Augmented Generation (RAG)** web app that lets users upload PDFs and ask natural-language questions, with a deployed live demo serving ~100+ questions/day and sub-3s response times.
- Designed and shipped a **React 19 + TypeScript** chat UI with multi-session support (up to 3 concurrent chats), persistent chat history via `localStorage`, drag-and-drop PDF upload, and responsive design using **TailwindCSS**.
- Implemented the **RAG pipeline** using **LangChain** + **Google Gemini** to extract text from PDFs, chunk documents with a recursive text splitter, generate 768-dim embeddings, and retrieve context via vector similarity search.
- Built a **RESTful Express + TypeScript** backend (Multer for uploads, CORS, JSON middleware) with endpoints for upload, search, history fetch/clear, and session deletion.
- Stored vector embeddings in **Neon PostgreSQL (pgvector)** with per-session metadata filtering, and managed chat history in **Redis** for low-latency reads.
- Orchestrated question-answering with **LangGraph** using a two-node workflow (`retrieve` → `generate`) so the LLM is grounded in retrieved PDF context and the last 6 messages of conversation.
- Deployed the app to **Render**, gaining hands-on experience shipping a production AI product end-to-end.

---

## ✅ Option 2 — Condensed Bullet Style (1–2 line entry)

**AskPDF** | React, TypeScript, Node.js, Express, LangChain, Gemini AI, PostgreSQL, Redis
- Built a full-stack RAG chatbot that lets users chat with uploaded PDFs in real time.
- Implemented document chunking, embedding generation, and vector similarity search to ground LLM responses in PDF content.
- Built a multi-session React chat UI with persistent history and deployed the app to production on Render.

---

## ✅ Option 3 — Single-Headline Line (for skills-heavy resumes)

**AskPDF** — Full-stack RAG chatbot (React, TypeScript, Express, LangChain, LangGraph, Gemini, pgvector, Redis) enabling users to upload PDFs and ask natural-language questions with context-grounded AI answers.

---

## 🧠 Interview Talking Points

| Area | What to mention |
|---|---|
| **Problem solved** | Reading long PDFs to find specific information is slow — this lets users just ask a question. |
| **RAG pipeline** | Upload → parse → chunk → embed → store → retrieve → prompt LLM with retrieved context. |
| **Why chunking?** | LLMs have context-length limits; chunks make retrieval more precise and fit within token budgets. |
| **Why pgvector?** | Native vector similarity search inside PostgreSQL — no separate vector DB to operate. |
| **Why Redis?** | Fast key-value lookups for chat history; avoids hitting Postgres on every turn. |
| **Why LangGraph?** | Clean state machine for the `retrieve → generate` flow; easy to extend with more nodes (e.g., query rewriting, re-ranking). |
| **Trade-offs** | Chose Gemini for both embeddings and generation to keep one provider; considered Pinecone but stayed on Postgres to reduce moving parts. |
| **What you'd improve** | Add streaming responses, citation highlighting (show which chunks were used), multi-PDF cross-referencing, auth, and rate limiting. |

---

## 🛠️ Skills to Add to Your Resume "Technical Skills" Section

`React 19` · `TypeScript` · `Node.js` · `Express.js` · `LangChain` · `LangGraph` · `Retrieval-Augmented Generation (RAG)` · `Google Gemini AI` · `pgvector` · `PostgreSQL` · `Redis` · `TailwindCSS` · `REST APIs` · `Vite` · `Multer` · `CORS` · `Render` (deployment)

---

## 📌 One-Line Summary (for resume top, portfolio, or LinkedIn headline)

> *Built AskPDF, a full-stack RAG chatbot that lets users upload PDFs and ask natural-language questions, powered by React, Express, LangChain, and Google Gemini — deployed live on Render.*
