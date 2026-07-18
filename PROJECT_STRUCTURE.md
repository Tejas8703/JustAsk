# AskPDF — Project Structure & File-by-File Description

> A complete, AI-ready description of every file in the **AskPDF** repository. Paste this into any AI (Claude, ChatGPT, etc.) to give it full context about the project before asking questions.

---

## 1. High-Level Overview

**AskPDF** is a full-stack **Retrieval-Augmented Generation (RAG)** web app where users upload PDF documents and chat with them in natural language.

- **Frontend (client/)**: React 19 + TypeScript SPA built with Vite, styled with TailwindCSS, communicates with the backend via REST.
- **Backend (server/)**: Express + TypeScript API that handles PDF upload, text extraction, chunking, embedding generation, vector storage, and LLM-powered answer generation.
- **AI / RAG pipeline**: LangChain + LangGraph orchestrate retrieval from a **Neon PostgreSQL** vector store (using **pgvector**) and answer generation by **Google Gemini**. **Redis** stores per-session chat history.
- **Live demo**: https://askpdf-vlti.onrender.com/

### Data flow at a glance
1. User uploads a PDF → server saves it to disk via **Multer**.
2. **PDFLoader** (LangChain) extracts text.
3. **RecursiveCharacterTextSplitter** splits text into ~1000-char chunks with 200-char overlap.
4. Each chunk is embedded with **Google Generative AI Embeddings** (`text-embedding-004`).
5. Embeddings + metadata are written to **Neon PostgreSQL** (pgvector), tagged with a session ID.
6. A Redis key `chat_history:<sessionId>` is initialized as an empty array.
7. User asks a question → `POST /api/v1/search` is called.
8. A **LangGraph** workflow runs:
   - **retrieve** node: similarity search filtered by `sessionId`, top 5 chunks.
   - **generate** node: prompt Gemini (`gemini-2.0-flash`) with the retrieved context + last 6 messages of chat history.
9. The new Q&A pair is appended to Redis history and returned to the client.

---

## 2. Root Files

| File | Purpose |
|---|---|
| `README.md` | Project overview, feature list, tech stack, and the 8-step "How It Works" data flow. |
| `client/` | Frontend React app (see §3). |
| `server/` | Backend Express API (see §4). |

---

## 3. Client (`client/`) — React 19 + TypeScript + Vite + TailwindCSS

### 3.1 Root files
| File | Purpose |
|---|---|
| `client/package.json` | Frontend dependencies (React 19, axios, lucide-react, react-router-dom, react-toastify, tailwindcss 4) and scripts (`dev`, `build`, `lint`, `preview`). |
| `client/vite.config.ts` | Vite build config, registers the React plugin and the Tailwind CSS plugin (`@tailwindcss/vite`). |
| `client/tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json` | TypeScript configs (project references for app + node tooling). |
| `client/index.html` | Single HTML entry point that mounts `<div id="root">`. |
| `client/eslint.config.js` | ESLint flat config (typescript-eslint + react-hooks + react-refresh). |

### 3.2 `client/src/` — Application source
| File | Purpose |
|---|---|
| `client/src/main.tsx` | React 19 entry. Calls `createRoot(...).render(<App />)` inside `<StrictMode>`. Imports global CSS. |
| `client/src/App.tsx` | **Root component**. Holds global state (sessions, currentSession, loading flags). Persists sessions to `localStorage` under keys `askpdf-sessions`, `askpdf-current-session`, `askpdf-user-id`. Enforces a 3-session-per-user limit. Composes `Header`, `SessionManager`, `PDFUploader`, and `ChatInterface`. Mounts `<ToastContainer />` from react-toastify. |
| `client/src/App.css` | Minor layout overrides (largely unused; Tailwind handles most styling). |
| `client/src/index.css` | Tailwind v4 entry CSS (`@import "tailwindcss";`) plus any global styles. |
| `client/src/vite-env.d.ts` | TypeScript ambient declarations for Vite (e.g. `import.meta.env.VITE_BASEURL`). |
| `client/src/assets/react.svg` | Default Vite asset (not actively used in the UI). |

### 3.3 `client/src/api/`
| File | Purpose |
|---|---|
| `client/src/api/index.tsx` | **API client**. Class `ApiClient` wraps `fetch` and exposes 5 functions (also exported as named bindings): `uploadPDF(file)` → `POST /upload-pdf` (multipart), `searchDocument(question, sessionId)` → `POST /search`, `getChatHistory(sessionId)` → `GET /history/:sessionId`, `clearChatHistory(sessionId)` → `DELETE /history/:sessionId`, `deleteSession(sessionId)` → `DELETE /session/:sessionId`. Base URL is read from `VITE_BASEURL`. Throws on non-2xx with the server's error message. |

### 3.4 `client/src/types/`
| File | Purpose |
|---|---|
| `client/src/types/index.ts` | Shared TS interfaces: `Session` (id, name, createdAt, chunks, lastActivity), `ChatMessage` (type `'human' \| 'ai'`, content, optional timestamp), `ChatHistory`, `UploadResponse`, `SearchResponse`, `ApiError`. |

### 3.5 `client/src/components/`
| File | Purpose |
|---|---|
| `client/src/components/Header.tsx` | Top app bar. Renders the AskPDF logo, title, subtitle "Chat with your documents", and a "AI-Powered Document Analysis" tagline with a search icon. Pure presentational, no state. |
| `client/src/components/SessionManager.tsx` | Sidebar that lists all sessions. Shows name, chunk count, and "x minutes ago" relative time. Provides a "new session" plus button (disabled at the 3-session cap) and a per-session delete button with a confirm dialog. Calls `deleteSession` from the API and bubbles deletion up via `onSessionDeleted`. Highlights the currently selected session in blue. |
| `client/src/components/PdfUploader.tsx` | Drag-and-drop + click-to-browse PDF uploader. Validates file type (`application/pdf`), shows file size in MB, and shows a "Session Limit Reached" panel if the user is at the 3-session cap. On submit, calls `uploadPDF`, builds a new `Session` object from the response, and calls `onSessionCreated`. Shows a loading spinner while uploading. |
| `client/src/components/ChatInterface.tsx` | The main chat panel for an active session. Auto-loads history via `getChatHistory(session.id)` when the session changes. Maintains a `messages` state, appends the user's question immediately, calls `searchDocument`, and appends the AI answer. Includes an auto-growing textarea (Enter to send, Shift+Enter for newline), a "clear history" button, an auto-scroll-to-bottom effect, an inline "AI is thinking..." loading state, and an empty-state greeting. Bumps `lastActivity` on the session via `onSessionUpdate`. |
| `client/src/components/ChatMessage.tsx` | Single message bubble. Renders the avatar (`UserIcon` for human, `CpuIcon` for AI) and styles the bubble blue for human, gray for AI, with timestamp underneath. |
| `client/src/components/LoadingSpinner.tsx` | Reusable animated spinner with `size` (`sm`/`md`/`lg`) and `color` (`blue`/`gray`/`white`) props. |

---

## 4. Server (`server/`) — Express 5 + TypeScript + LangChain

### 4.1 Root files
| File | Purpose |
|---|---|
| `server/package.json` | Backend deps: `express`, `cors`, `dotenv`, `multer`, `langchain`, `@langchain/*` (community, core, google-genai, langgraph), `@neondatabase/serverless`, `pg`, `ioredis`, `redis`, `pdf-parse` (transitive via LangChain's `PDFLoader`), `uuid`. Scripts: `dev` (ts-node ESM loader), `build` (tsc), `start` (node dist). |
| `server/tsconfig.json` | TypeScript config for the server (ESM, `NodeNext` modules, `outDir: dist`). |

### 4.2 `server/src/index.ts`
- **App entrypoint**. Loads `.env`, creates the Express app, applies `cors({ origin: "*" })` and `express.json()`, mounts routes under `/api/v1`. Defines two health endpoints: `GET /` (`{ message: 'AskPDF API is running!', status: 'healthy' }`) and `GET /health` (status + ISO timestamp). Listens on `process.env.PORT` (default 3000).

### 4.3 `server/src/routes/pdf.ts`
- Express `Router` with the 5 endpoints:
  - `POST /upload-pdf` — uses Multer middleware (`upload.single("pdfFile")`) → `upload_pdf`
  - `POST /search` → `search`
  - `GET /history/:sessionId` → `get_chat_history`
  - `DELETE /history/:sessionId` → `clear_chat_history`
  - `DELETE /session/:sessionId` → `delete_session`

### 4.4 `server/src/controller/document.ts`
- **All HTTP handlers**:
  - `upload_pdf`:
    1. Validates the uploaded file (Multer + `application/pdf` mime check).
    2. Generates a `sessionId` via `uuidv4()`.
    3. Calls `loadPdfContent` → `splitIntoChunks` (cap: 5000 chunks).
    4. Tags each chunk with `metadata.sessionId` and a unique `metadata.docId`.
    5. Bulk-inserts chunks into the vector store with explicit IDs.
    6. Initializes a Redis key `chat_history:<sessionId>` to an empty JSON array.
    7. Deletes the temp file in the `finally` block.
  - `search`:
    1. Reads `{ question, sessionId }` from the body.
    2. Loads chat history from Redis (404 if session missing).
    3. Runs the LangGraph workflow (`createChatWorkflow().invoke({ question, sessionId })`).
    4. Appends the new `human` + `ai` turn to Redis history.
    5. Returns `{ message, answer, sessionId, conversationLength }`.
  - `get_chat_history` — returns the parsed array from Redis (empty array if missing).
  - `clear_chat_history` — overwrites the Redis key with `[]`.
  - `delete_session` — deletes the Redis key and removes all vectors whose metadata `sessionId` matches (uses a dummy similarity search to find IDs, then `vectorStore.delete({ ids })`).

### 4.5 `server/src/middleware/uploaderMiddleware.ts`
- **Multer configuration**.
  - Disk storage writes to `./uploads/` (auto-created if missing) with a unique timestamped filename.
  - File filter only accepts `application/pdf`.
  - File size limit: **100 MB**.
  - Exports `upload` configured for use in routes.

### 4.6 `server/src/services/`
| File | Purpose |
|---|---|
| `server/src/services/pdfLoader.ts` | Wraps LangChain's `PDFLoader` from `@langchain/community/document_loaders/fs/pdf`. Exports `loadPdfContent(filePath)` returning a `Document[]`. |
| `server/src/services/textSplitter.ts` | Uses `RecursiveCharacterTextSplitter` with `chunkSize: 1000`, `chunkOverlap: 200`. Exports `splitIntoChunks(docs)`. |
| `server/src/services/vectorStore.ts` | Initializes a `NeonPostgres` vector store (LangChain community) using the shared `embeddings` and `POSTGRES_URL` from `.env`. Exports `vectorStore` as a ready-to-use singleton and a `loadVectorStore()` factory. |

### 4.7 `server/src/utils/`
| File | Purpose |
|---|---|
| `server/src/utils/embeddings.ts` | Configures `GoogleGenerativeAIEmbeddings` with model `text-embedding-004` (768-dim), `TaskType.RETRIEVAL_DOCUMENT`, and a fixed `title: "langchain-vetors"` (sic) used for embedding task hints. |
| `server/src/utils/ai.ts` | Configures the LLM: `ChatGoogleGenerativeAI` with `model: "gemini-2.0-flash"`, `temperature: 0` (deterministic), and the `GOOGLE_API_KEY` from `.env`. Exports as `model`. |
| `server/src/utils/graph.ts` | **The RAG brain**. Defines a `StateAnnotation` (LangGraph) with fields `messages`, `question`, `context`, `answer`, `sessionId`. Two nodes:<br>• `retrieveDocuments`: uses `vectorStore.asRetriever({ k: 5, filter: { sessionId } })`, joins the top-5 chunks into a single `context` string.<br>• `generateAnswer`: loads the last 6 messages from Redis, formats a `ChatPromptTemplate` instructing Gemini to answer ONLY from the document context (with a fallback phrase when not found), invokes the model, persists the new turn back to Redis.<br>Exports `createChatWorkflow()` which returns a compiled `StateGraph` with edges `__start__ → retrieve → generate → __end__`. |
| `server/src/utils/redisClient.ts` | Initializes a single `redis` client (using the `redis` package, not `ioredis` despite both being in deps) with `REDIS_HOST`, `REDIS_PASSWORD`, and port `19440`. Logs errors and immediately calls `await redis.connect()` at module load. |

---

## 5. Environment Variables (server)

The server expects these in a `.env` file (used by `dotenv`):

| Var | Used by | Purpose |
|---|---|---|
| `GOOGLE_API_KEY` | `utils/ai.ts`, `utils/embeddings.ts` | Auth for Gemini chat + embeddings. |
| `POSTGRES_URL` | `services/vectorStore.ts` | Neon PostgreSQL connection string (with pgvector enabled). |
| `REDIS_HOST` | `utils/redisClient.ts` | Redis server hostname. |
| `REDIS_PASSWORD` | `utils/redisClient.ts` | Redis password. |
| `PORT` | `index.ts` | HTTP port (default 3000). |

The client expects:
| Var | Used by | Purpose |
|---|---|---|
| `VITE_BASEURL` | `api/index.tsx` | Backend base URL (e.g. `http://localhost:3000/api/v1`). |

---

## 6. Tech Stack Summary

**Frontend:** React 19 · TypeScript · Vite 7 · TailwindCSS 4 · Axios/fetch · React Router (installed, not used in current routing) · React-Toastify · Lucide-React icons.

**Backend:** Node.js · Express 5 · TypeScript · Multer · LangChain · LangGraph · @langchain/google-genai · @neondatabase/serverless + pg (pgvector) · Redis · uuid · dotenv · cors.

**AI:** Google Gemini 2.0 Flash (chat) + Google text-embedding-004 (embeddings).

---

## 7. Notable Design Decisions & Observations

- **Session isolation** is enforced by tagging every vector with `metadata.sessionId` AND filtering on retrieval. This is a clean multi-tenant design on top of a single vector table.
- **Chat history is two-tiered**: the controller updates Redis once per request, but `graph.ts` also updates it from inside the `generateAnswer` node (writes a slightly different shape — the controller then appends again on top). This is a known redundancy that may cause the last message to be appended twice after a real run; worth flagging if asked.
- **Delete session** uses a "dummy" similarity search to discover vector IDs — this is a workaround for the absence of a direct filter-by-metadata-delete API in the NeonPostgres integration.
- **No authentication**: the app uses a client-generated anonymous `userId` for `localStorage` only; sessions are not server-side user-scoped.
- **No streaming**: answers are returned as a single response once generation completes.
- **Health endpoints** are exposed at `/` and `/health` (mounted outside the `/api/v1` prefix).

---

## 8. How to Run

```bash
# Backend
cd server
npm install
# create .env with the variables listed in §5
npm run dev          # ts-node ESM, port 3000

# Frontend (in a second terminal)
cd client
npm install
# create .env with VITE_BASEURL=http://localhost:3000/api/v1
npm run dev          # Vite dev server
```
