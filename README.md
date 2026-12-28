<p align="center">
  <img src="./assets/profile-banner.svg" alt="Rohit Patil — Backend Engineer focused on Java, Spring Boot, distributed systems, and data structures." width="100%" />
</p>

<h1 align="center">Rohit Patil</h1>

<p align="center">
  <strong>Software Engineer &nbsp;|&nbsp; Backend Development &nbsp;|&nbsp; Java &amp; Spring Boot &nbsp;|&nbsp; Data Structures &amp; Algorithms</strong>
</p>

<p align="center">
  <a href="mailto:rohitpa0417@gmail.com">Email</a>
  &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/rohit_patil_897/">LeetCode</a>
  &nbsp;·&nbsp;
  <a href="https://codeforces.com/profile/rohit_patil_897">Codeforces</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Rohitpatil990?tab=repositories">Repositories</a>
</p>

<p align="center">
  <a href="#about-me">About</a>
  &nbsp;·&nbsp;
  <a href="#experience">Experience</a>
  &nbsp;·&nbsp;
  <a href="#achievements--recognition">Achievements</a>
  &nbsp;·&nbsp;
  <a href="#competitive-programming">Competitive Programming</a>
  &nbsp;·&nbsp;
  <a href="#featured-projects">Projects</a>
  &nbsp;·&nbsp;
  <a href="#technical-skills">Skills</a>
  &nbsp;·&nbsp;
  <a href="#github-activity">Activity</a>
  &nbsp;·&nbsp;
  <a href="#contact">Contact</a>
</p>

---

## About Me

I am a third-year Electronics and Computer Science undergraduate at **Fr. C. Rodrigues College of Engineering, Mumbai** (expected graduation: 2028), following a Diploma in Computer Engineering.

My primary focus is backend engineering with **Java and Spring Boot**. I spend most of my time building REST APIs, designing relational and document schemas, and working through fundamentals such as object-oriented design, DBMS, transactions, authentication, caching, concurrency, and idempotency. Alongside project work, I practice Data Structures and Algorithms regularly and contribute to open-source Android tooling.

---

## Experience

### Fostride Technologies — Web Developer Intern
`May 2026 – Jul 2026` &nbsp;|&nbsp; React · Next.js · TypeScript

- Built manager and staff workflows for **PULSE**, an IoT smart waste-monitoring dashboard.
- Implemented device mapping, alert handling, worker assignment, and route-management features.
- Added middleware-based route protection (`middleware.ts`) across authenticated dashboard views.

### AnkiDroid — Open-Source Contributor
`Jun 2025 – Jul 2025` &nbsp;|&nbsp; Kotlin · Gradle · Android

- **Merged:** [PR #19844](https://github.com/ankidroid/Anki-Android/pull/19844) — replaced deprecated Kotlin compiler `jvmTarget` configuration in `ankidroid/Anki-Android`.
- **Closed (not merged):** [PR #19849](https://github.com/ankidroid/Anki-Android/pull/19849) (`TabLayout` `doOnTabSelected` extension) and [PR #19858](https://github.com/ankidroid/Anki-Android/pull/19858) (deprecated WebView file-scheme cookie cleanup).

### EKEEDA — Software Development Intern
`Jan 2024 – Mar 2024` &nbsp;|&nbsp; Java · JDBC · MySQL · Swing / AWT

- Built employee, attendance, and payroll modules on a 3NF-normalised MySQL schema using Java and JDBC.
- Identified N+1 query bottlenecks through query-plan analysis.

---

## Achievements & Recognition

- **Smart India Hackathon 2025** — Finalist.
- **VJTI HackXcelerate** — Runner-Up, 2nd place among 200+ teams.
- **WidgetAI Hackathon** — Winner.
- **Diploma Academic Performance** — 90.11% (9.01 / 10 GPA), college and department topper (top 5%) and scholarship recipient.

---

## Competitive Programming

| Platform | Achievement | Statistics |
|:---|:---|:---|
| [LeetCode](https://leetcode.com/u/rohit_patil_897/) | **Knight** | `1,644` rating · `347` solved (`114` Easy / `201` Medium / `32` Hard) · Top `19.33%` |
| [Codeforces](https://codeforces.com/profile/rohit_patil_897) | Newbie | `825` rating · `27` distinct problems accepted |

<details>
<summary><strong>Detailed LeetCode snapshot (28 Dec 2026)</strong></summary>
<br />

| Metric | Value | Metric | Value |
|:---|---:|:---|---:|
| Profile rank | `427,192` | Active days | `322` |
| Global contest ranking | `170,976 / 897,632` | Maximum streak | `247 days` |
| Contests attended | `9` | Submissions (past year) | `962` |
| Primary language | `Java` | Badges | `200 Days`, `Annual`, `100 Days` (2026) |

- **Advanced:** Dynamic Programming (`61`) · Union Find (`13`) · Divide and Conquer (`10`)
- **Intermediate:** Hash Table (`70`) · Binary Search (`43`) · Math (`34`)
- **Fundamental:** Array (`195`) · String (`72`) · Sorting (`49`)

</details>

<sub>LeetCode values reflect a dated snapshot (28 Dec 2026). Codeforces rating and accepted count were verified via the public Codeforces API on 28 Dec 2026.</sub>

---

## Featured Projects

### 1. JobWallah
Full-stack career platform for resume building, PDF export, job discovery, and application tracking.

`Java 21` · `Spring Boot` · `React 19` · `MySQL 8 / TiDB` · `Spring Data JPA` · `Flyway` · `JWT` · `Docker`

- **Implemented:** Active Java 21 / Spring Boot REST API (`backend-springboot/`) migrated from an earlier Node.js reference (`backend/`), paired with a React 19 SPA and Docker Compose setup.
- **Engineering decisions:** Layered controller → service → repository architecture, versioned Flyway migrations (`V1__init_schema.sql`, `V2__analysis_cache.sql`) with startup Hibernate validation, and HttpOnly JWT cookie authentication with BCrypt hashing.
- **Features & verification:** PDF resume export via Apache PDFBox, Springdoc OpenAPI docs, backend unit tests (`mvn test`), and frontend checks. Optional integrations (SerpAPI, Gemini, Razorpay, SMTP) require server-side keys and are disabled by default.

[Repository](https://github.com/Rohitpatil990/JobWallah)

### 2. CodeMitra
AI-assisted LeetCode interview helper pairing a Java 21 / Spring Boot API with a Manifest V3 Chrome Extension.

`Java 21` · `Spring Boot 3.5` · `MongoDB 7` · `Redis 7` · `Chrome Extension MV3` · `JWT` · `Gemini API`

- **Implemented:** Secured backend API and Chrome Extension popup providing coding hints, debugging, explanations, Big-O complexity analysis, and DSA pattern detection.
- **Engineering decisions:** Separate HMAC signing keys for 15-minute access and 7-day refresh cookies with unique `jti` claims, CSRF protection (`X-XSRF-TOKEN`), and SHA-256 pre-hashed BCrypt refresh-token rotation using atomic MongoDB `updateFirst`.
- **Features & verification:** Fail-closed Redis atomic Lua rate limiters (per IP and hashed email), 24-hour SHA-256 response caching, zero-dependency AST markdown rendering (no `dangerouslySetInnerHTML`), plus unit, MockMvc, and opt-in DB/Redis integration tests (`mvn verify`).

[Repository](https://github.com/Rohitpatil990/CodeMitra-SpringBoot)

### 3. UPI Mesh Pro
Offline-first payment-ingestion prototype exploring encrypted packet handling, idempotency, and ledger consistency.

`Java 17` · `Spring Boot 3.3` · `Spring Data JPA` · `PostgreSQL 16` · `React 18` · `Docker`

- **Implemented:** Backend packet-ingestion and settlement pipeline with a React monitoring dashboard.
- **Engineering decisions:** Hybrid RSA-2048 (OAEP-SHA256) + AES-256-GCM encryption with signatures and freshness checks; hash-based idempotency keyed on `SHA-256(ciphertext)` with a unique DB constraint and deterministic lock ordering.
- **Features & verification:** Durable PostgreSQL retry queue with optimistic locking and exponential backoff, 6-rule risk scoring, and Dijkstra / BFS route selection. Relay forwarding is **simulated in software**; native Bluetooth / Wi-Fi Direct transport is not implemented, and this does not solve real-world offline UPI double-spending.

[Repository](https://github.com/Rohitpatil990/upi-mesh-pro)

<details>
<summary><strong>Architecture diagram — UPI Mesh Pro</strong></summary>
<br />
<p><img src="./assets/upi-mesh-architecture.svg" width="100%" alt="UPI Mesh Pro packet ingestion flow: encrypted packet, simulated relays, atomic idempotency check, risk scoring, and transactional ledger settlement." /></p>
</details>

### Additional Projects

| Project | Stack | Summary | Links |
|:---|:---|:---|:---|
| **VectorDB-Java** | `Java` · `HNSW` · `KD-Tree` · `Ollama` | Compares HNSW, KD-Tree, and brute-force vector search behind a REST API, paired with a local 768D Ollama RAG pipeline. | [Repository](https://github.com/Rohitpatil990/VectorDB-Java) |
| **FRCRCE Events** | `Node.js` · `Express` · `MongoDB` · `PDFKit` | Role-based campus event portal covering proposals, approvals, waitlists, attendance, and PDF certificates. | [Repository](https://github.com/Rohitpatil990/frcrce-events) · [Preview](https://frcrce-events.vercel.app/) |
| **Deepfake Trust Platform** | `Python` · `FastAPI` · `PyTorch` · `OpenCV` | Experimental multi-modal prototype (image, video, audio) with Grad-CAM overlays and SHA-256 metadata. | [Repository](https://github.com/Rohitpatil990/deepfake-trust-platform) |
| **OnlySands** | `Flutter` · `Dart` · `Supabase` · `Google Maps` | Mobile viewer for sand-sample measurements, map locations, and Supabase Realtime sensor events. | [Repository](https://github.com/Rohitpatil990/OnlySands-Mobile-Application) |
| **BMP Messenger** | `Java` · `Android` · `Firebase` | One-to-one native Android messaging app with Firebase Authentication and Realtime Database sync. | [Repository](https://github.com/Rohitpatil990/BMP-Messanger) |

<details>
<summary><strong>Architecture diagram — VectorDB-Java</strong></summary>
<br />
<p><img src="./assets/vectordb-architecture.svg" width="100%" alt="VectorDB-Java architecture: text chunked and embedded via Ollama into an HNSW index for local question answering, separate from demo search algorithm comparisons." /></p>
</details>

---

## Technical Skills

| Category | Technologies |
|:---|:---|
| **Programming Languages** | Java, Python, C, C++, JavaScript, TypeScript, Kotlin, Dart |
| **Backend** | Spring Boot, Spring Security, Spring Data JPA, Node.js, Express.js, FastAPI |
| **Frontend &amp; Mobile** | React, Next.js, HTML, CSS, Tailwind CSS, Android, Flutter |
| **Databases &amp; Caching** | PostgreSQL, MySQL, TiDB, MongoDB, Redis, Firebase, Supabase |
| **Tools** | Git, GitHub, Docker, Maven, Flyway, JUnit 5, IntelliJ IDEA, Android Studio, Ollama |
| **Core CS** | DSA, OOP, DBMS, Operating Systems, Computer Networks |
| **Engineering Concepts** | REST APIs, Transactions, Caching, Concurrency, Idempotency, API Security |

---

## GitHub Activity

<p align="center">
  <img src="https://ghchart.rshah.org/5c8db8/Rohitpatil990" width="100%" alt="GitHub contribution graph for Rohitpatil990" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Rohitpatil990&amp;theme=github-dark-blue&amp;hide_border=true&amp;background=0B1220&amp;ring=73B7FF&amp;fire=56D6E8&amp;currStreakLabel=C8D4E3" width="66%" alt="GitHub contribution streak for Rohitpatil990" />
</p>

<sub>External images may occasionally be rate-limited. If unavailable, view the full history directly on <a href="https://github.com/Rohitpatil990">github.com/Rohitpatil990</a>.</sub>

---

## Contact

- **Email:** [rohitpa0417@gmail.com](mailto:rohitpa0417@gmail.com)
- **GitHub:** [github.com/Rohitpatil990](https://github.com/Rohitpatil990)
- **LeetCode:** [leetcode.com/u/rohit_patil_897](https://leetcode.com/u/rohit_patil_897/)
- **Codeforces:** [codeforces.com/profile/rohit_patil_897](https://codeforces.com/profile/rohit_patil_897)
