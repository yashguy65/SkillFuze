# SkillFuze (SkillSync) System Architecture Guide

This document provides a comprehensive technical deep-dive into the architecture of the **SkillFuze (SkillSync)** platform. It is designed to prepare you for technical interviews by detailing **what** technologies are used, **how** they interact, and **why** specific architectural decisions were made.

---

## 🏗️ High-Level System Architecture

SkillFuze is built on a distributed, microservices-oriented architecture optimized for real-time communication, heavy parsing workloads, and semantic search.

```mermaid
graph TD
    Client[Next.js Frontend] -->|API Proxy Routes /api/*| NextProxy[Next.js API Routes]
    Client -->|STOMP over WebSockets| SpringBoot[Spring Boot Backend]
    
    NextProxy -->|HTTP / REST| SpringBoot
    NextProxy -->|HTTP / REST| FastAPI[FastAPI AI Service]
    
    SpringBoot -->|JPA / JDBC| SupabaseDB[(Supabase Postgres + pgvector)]
    FastAPI -->|psycopg / pgvector| SupabaseDB
    
    FastAPI -->|HuggingFace / PyTorch| SentenceTransformers[Sentence-Transformers MiniLM-L6-v2]
```

### 1. Technology Stack Breakdown

| Layer | Technology | Key Role / Rationale |
| :--- | :--- | :--- |
| **Frontend** | Next.js 16 (App Router), React 19, TS 5, Tailwind CSS v4 | Provides a fast, SEO-friendly, responsive single-page experience. API route proxying prevents CORS issues and encapsulates API keys. |
| **Messaging & Presence** | Spring Boot, Spring WebSockets (STOMP), Spring Security, JPA | Handles stateful, secure real-time connections, presence tracking, and complex transactional relational data (chats, memberships). |
| **AI / Machine Learning** | FastAPI, Python 3.12, `sentence-transformers`, `pdfplumber` | Handles resource-heavy parsing (LinkedIn PDFs, GitHub API data ingestion) and embedding generation. |
| **Database & Auth** | Supabase (PostgreSQL + `pgvector`), GitHub/LinkedIn OAuth | Scalable relational storage, built-in vector search capability (Cosine Similarity via SQL functions), and managed secure user authentication. |

---

## 🧭 User Journey: Step-by-Step System Interaction

To demonstrate how these systems work together, here is the end-to-end journey of a developer interacting with SkillFuze:

```mermaid
graph TD
    A[1. OAuth Signup / Login] --> B[2. Profile Ingestion & Parsing]
    B --> C[3. Discover / Match Search]
    C --> D[4. Initiate Real-Time Chat]
    D --> E[5. Receive Push Notifications]
```

### 1. Onboarding & Authentication
*   **User Action:** The user visits the landing page and logs in using **LinkedIn or GitHub OAuth**.
*   **System Action:** Next.js uses Supabase Auth helpers to redirect the user to the third-party OAuth provider. Upon redirect, Supabase creates a secure user session, issues a JWT token, and records the profile metadata inside PostgreSQL.

### 2. Profile Parsing & Ingestion (Data Vectorization)
*   **User Action:** The user connects their GitHub account or uploads a PDF version of their LinkedIn resume.
*   **System Action:** Next.js sends a request containing the PDF or GitHub username through the API proxy route to the **FastAPI AI Service**.
    *   For **GitHub**, FastAPI fetches the user's public repositories, topics, and programming language statistics.
    *   For **LinkedIn**, FastAPI parses the resume using `pdfplumber`.
    *   The text is chunked, converted into 384-dimensional embeddings using `sentence-transformers` (MiniLM), and written directly into the `github_chunks` database table inside Supabase.

### 3. Discovering & Matching Peers
*   **User Action:** The user inputs a query like *"Looking for a React developer with Python backend experience"* in the search bar.
*   **System Action:**
    1. The query is proxied to FastAPI which embeds it into a 384-dimensional vector.
    2. FastAPI calls the Supabase RPC `match_github_chunks`, calculating cosine similarities between the query vector and developer profiles.
    3. The matches are reranked (boosting by repository star count and language matches) and returned to the Next.js frontend, rendering a dynamic list of matching candidates.

### 4. Real-time Communication
*   **User Action:** The user clicks "Message" on a candidate's profile to open a chat.
*   **System Action:**
    1. The frontend client opens a **STOMP WebSocket** connection to the **Spring Boot** backend.
    2. Spring Security authenticates the connection using the Supabase JWT.
    3. When the user sends a message, it is processed via `@MessageMapping` in Spring Boot, written to the database via JPA, and instantly broadcast to the recipient's active WebSocket subscription queue (`/user/queue/messages`).
    4. Concurrently, user presence (online/offline status) is tracked and broadcast over `/topic/presence`.

### 5. Desktop Push Notifications
*   **User Action:** A user receives a message while their tab is closed or in the background.
*   **System Action:** The Spring Boot backend detects that the recipient has no active WebSocket connection. It triggers a push notification payload, sending it to the user's browser push service using VAPID (Voluntary Application Server Identification) keys.

---

## 🔄 Core Data Flows

### A. Developer Profile Ingestion & Vectorization Details
To enable semantic developer matching, we extract skills and context from Github and LinkedIn profiles.

```mermaid
sequenceDiagram
    participant User as User
    participant Web as Next.js Frontend
    participant API as Next.js API Proxy
    participant AI as FastAPI Service
    participant DB as Supabase pgvector
    
    User->>Web: Connect GitHub / Upload LinkedIn PDF
    Web->>API: POST /api/ai/ingest
    API->>AI: POST /api/v1/ingest
    Note over AI: GitHub: Fetch repos, topics, languages<br/>LinkedIn: Parse text using pdfplumber
    AI->>AI: Chunk text & extract tags
    AI->>AI: Generate 384-dim embeddings (MiniLM-L6-v2)
    AI->>DB: Insert chunks and vectors into github_chunks table
    AI-->>Web: Success response
```

### B. Semantic Search & Matching
Our matching algorithm finds relevant developers based on skills, code, and search intent.

1. **Embedding Stage:** The search query is converted into a 384-dimensional dense vector using the `SentenceTransformer` model.
2. **Cosine Similarity Search:** We perform an inner-product or cosine similarity search using the `pgvector` extension in PostgreSQL via a dedicated database function (RPC `match_github_chunks`).
3. **Hybrid Reranking:** Match results are fetched, weighted by repository importance (repository stars log-scaled), source priority (LinkedIn > GitHub), and exact/partial programming language matches to bubble up the most relevant talent.

---

## 💬 Real-Time Messaging & Presence (Spring Boot Backend)

While Next.js handles the user interface and AI interactions, **Spring Boot** manages the stateful messaging system.

### Why Spring Boot for Chat?
*   **Stateful Connection Management:** Spring WebSockets using the **STOMP** subprotocol makes it easy to handle pub/sub models (e.g., subscribing to individual rooms or direct message channels).
*   **Robust Session Lifecycle Handling:** Allows tracking client connection/disconnection events to broadcast online/offline presence states globally over `/topic/presence`.
*   **Transactional Integrity:** Using Spring Data JPA and Hibernate ensures that updates (e.g., marking a message as read or adding a member to a group) are ACID-compliant and transaction-safe.
*   **JWT Handshake Security:** Spring Security validates JWT tokens issued by Supabase during the initial WebSocket handshake, ensuring that only authenticated users can connect.

### How Unread Message Counts Work
1. **Direct Messages:** Tracked on the `messages` table. A message is unread if `receiver_id = current_user` and `status != 'read' OR status IS NULL`. Marked read via a database RPC triggered when entering a chat.
2. **Group Messages:** Tracked using the `chat_group_members.last_read_at` timestamp. A message is unread if it was sent after `last_read_at` and the sender is not the current user.

---

## 💡 Key Architectural Design Decisions & Interview Justifications

### 1. Why `pgvector` instead of a standalone Vector DB (like Pinecone/Milvus)?
*   **Interview Answer:** *"We wanted to avoid the overhead of managing a separate database system, running distributed joins across systems, and dealing with synchronization lag. By using PostgreSQL with the `pgvector` extension, we keep our vector embeddings (`github_chunks`) in the same database as our core relational data (`messages`, `users`). This lets us run vector similarity searches and join the results directly with user profile metadata in a single, highly optimized SQL query."*

### 2. Why the 384-dimensional MiniLM model instead of OpenAI's 1536-dimensional model?
*   **Interview Answer:** *"OpenAI's `text-embedding-3-small` creates 1536-dimensional embeddings, which requires more storage, increases vector search latency, and incurs external API cost/network dependency. We selected the `all-MiniLM-L6-v2` model from `sentence-transformers`. It outputs 384-dimensional embeddings, offering a 4x reduction in storage and memory footprint. It runs locally inside our FastAPI container (cached on startup), ensuring zero external API latency, predictable memory usage, and full data privacy."*

### 3. Why the API Proxy Layer in Next.js?
*   **Interview Answer:** *"To prevent CORS (Cross-Origin Resource Sharing) issues and to shield our backend services. The frontend client only communicates with Next.js API Routes (`/api/*`). Next.js acts as a secure reverse proxy, forwarding requests to the FastAPI AI service and the Spring Boot chat service. This hides our actual service URLs from the client and keeps API credentials secure on the server side."*

### 4. Why use STOMP over plain WebSockets?
*   **Interview Answer:** *"Plain WebSockets only give you a raw pipe. You have to write custom protocols for framing, routing messages to different destinations, and handling heartbeats. STOMP (Simple Text Oriented Messaging Protocol) is a standard subprotocol that provides these out-of-the-box. It defines frames (`CONNECT`, `SUBSCRIBE`, `SEND`, `MESSAGE`) and destination headers, which integrates seamlessly with Spring's messaging annotations (like `@MessageMapping` and `@SendTo`)."*

---

## 📖 Glossary of Technologies Used

Below is a detailed glossary including full forms and a brief one-line explanation of every technology utilized in the SkillFuze stack:

| Technology | Full Form (if applicable) | One-line Explanation |
| :--- | :--- | :--- |
| **Next.js** | Next.js (React Framework) | A React-based web framework used to build fast, SEO-friendly frontend pages with server-side rendering and API proxy routing. |
| **React** | React | A declarative JavaScript library used to construct interactive, component-based user interfaces. |
| **TypeScript (TS)** | TypeScript | A strongly typed programming language that builds on JavaScript, giving you better tooling and compile-time error checking. |
| **Tailwind CSS** | Tailwind Cascading Style Sheets | A utility-first CSS framework used to build custom responsive UI designs rapidly without leaving your HTML markup. |
| **FastAPI** | FastAPI (Fast API) | A high-performance Python web framework used to expose endpoints for resource-heavy AI, parsing, and ML inference tasks. |
| **Spring Boot** | Spring Boot | A Java-based enterprise framework used to build our secure, multi-threaded WebSocket chat and state management backend. |
| **JPA / Hibernate** | Java Persistence API / Hibernate | An ORM (Object-Relational Mapping) library used in Spring Boot to map Java objects directly to database tables and handle transactions. |
| **Supabase** | Supabase | A backend-as-a-service platform built on PostgreSQL that manages user database access, real-time sync, and user authentication. |
| **PostgreSQL** | PostgreSQL (Postgres) | A powerful, open-source object-relational database system used to store users, chats, messages, and vector embeddings. |
| **pgvector** | PostgreSQL Vector Extension | An extension for PostgreSQL that enables storing vector embeddings and running similarity searches (like Cosine Similarity) inside SQL. |
| **MiniLM** | Miniature Language Model | A compact, 384-dimensional sentence transformer model used to convert text (skills/queries) into vectors for semantic search. |
| **STOMP** | Simple Text Oriented Messaging Protocol | A simple frame-based messaging subprotocol that runs over WebSockets to subscribe to and publish messages in specific rooms. |
| **JWT** | JSON Web Token | A compact, URL-safe means of representing claims to securely transmit authenticated user identity between the frontend and backends. |
| **OAuth** | Open Authorization | An open-standard authorization framework used to securely verify user identities via GitHub and LinkedIn without sharing passwords. |
| **pdfplumber** | PDF Plumber | A Python library used to extract text and structure from uploaded LinkedIn PDF profiles. |
| **Turborepo** | Turborepo | A high-performance build system for JavaScript and TypeScript monorepos that optimizes caching and task execution. |
| **pnpm** | Performant Node Package Manager | A fast, disk-space-efficient package manager used to resolve, cache, and link dependencies across our monorepo workspaces. |
