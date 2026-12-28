<p align="center">
  <img src="./assets/profile-banner.svg" alt="Rohit Patil — Backend Engineer working with Java, Spring Boot, distributed systems, and data structures." width="100%" />
</p>

<h1 align="center">Rohit Patil</h1>

<p align="center">
  <strong>Software Engineer &nbsp;|&nbsp; Backend Development &nbsp;|&nbsp; Java &amp; Spring Boot &nbsp;|&nbsp; Data Structures &amp; Algorithms</strong>
</p>

<p align="center">
  <a href="https://leetcode.com/u/rohit_patil_897/">LeetCode (Knight · 1,644)</a>
  &nbsp;·&nbsp;
  <a href="https://codeforces.com/profile/rohit_patil_897">Codeforces</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Rohitpatil990?tab=repositories">Repositories</a>
  &nbsp;·&nbsp;
  <a href="mailto:rohitpa0417@gmail.com">Email</a>
</p>

<p align="center">
  <a href="#about">About</a>
  &nbsp;·&nbsp;
  <a href="#experience">Experience</a>
  &nbsp;·&nbsp;
  <a href="#achievements">Achievements</a>
  &nbsp;·&nbsp;
  <a href="#competitive-programming">Competitive Programming</a>
  &nbsp;·&nbsp;
  <a href="#featured-projects">Projects</a>
  &nbsp;·&nbsp;
  <a href="#technical-skills">Skills</a>
  &nbsp;·&nbsp;
  <a href="#github-activity">GitHub</a>
  &nbsp;·&nbsp;
  <a href="#contact">Contact</a>
</p>

---

## About

I'm an Electronics and Computer Science undergraduate at **Fr. C. Rodrigues College of Engineering, Mumbai** (graduating in 2028), after completing a Diploma in Computer Engineering.

My work focuses on backend engineering with **Java and Spring Boot**. I care about the parts of a system that keep data reliable — authentication, caching, rate limiting, database schemas, transactions, and idempotency. Alongside project development, I practice Data Structures and Algorithms regularly on LeetCode (**Knight**, 1,644 rating) and contribute upstream to open-source Android repositories.

**Focused on:** Backend Engineering · Java &amp; Spring Boot · Distributed Systems · Database Design · API Security · System Design

---

## Experience

### Web Developer Intern — Fostride Technologies
`May 2026 – Jul 2026` &nbsp;|&nbsp; React · Next.js · TypeScript

- Built manager and staff workflows for PULSE, an IoT waste-monitoring dashboard.
- Implemented device mapping, alert handling, worker assignment, and route-management features.
- Added middleware-based route protection across authenticated dashboard views.

### Open-Source Contributor — AnkiDroid
`Jun 2025 – Jul 2025` &nbsp;|&nbsp; Kotlin · Gradle · Android

- **Merged:** [PR #19844](https://github.com/ankidroid/Anki-Android/pull/19844) — replaced deprecated Kotlin compiler `jvmTarget` configuration in `Anki-Android`.
- **Closed (not merged):** [PR #19849](https://github.com/ankidroid/Anki-Android/pull/19849) (`TabLayout` `doOnTabSelected` extension) and [PR #19858](https://github.com/ankidroid/Anki-Android/pull/19858) (deprecated WebView file-scheme cookie cleanup).

### Software Development Intern — EKEEDA
`Jan 2024 – Mar 2024` &nbsp;|&nbsp; Java · JDBC · MySQL · Swing / AWT

- Built employee, attendance, and payroll backend modules on a 3NF-normalised MySQL schema using Java and JDBC.
- Identified N+1 query bottlenecks through query-plan analysis.

---

## Achievements

- **Smart India Hackathon 2025** — Finalist.
- **VJTI HackXcelerate** — Runner-up (2nd place among 200+ teams).
- **WidgetAI Hackathon** — Winner.
- **LeetCode Knight** — 1,644 contest rating (top 19.33% globally).
- **Diploma in Computer Engineering** — 9.01 / 10 GPA (90.11%), institute top 5% and scholarship recipient.

---

## Competitive Programming

| Platform | Rank / Title | Highlights | Profile |
|:---|:---|:---|:---|
| **LeetCode** | **Knight** | `1,644` contest rating · `347` solved · `247`-day max streak | [rohit_patil_897](https://leetcode.com/u/rohit_patil_897/) |
| **Codeforces** | Newbie | `825` rating · `27` distinct problems accepted | [rohit_patil_897](https://codeforces.com/profile/rohit_patil_897) |

### LeetCode Breakdown *(Snapshot · 28 Dec 2026)*

| Metric | Value | Difficulty | Solved |
|:---|---:|:---|---:|
| Problems solved | `347` | Easy | `114` |
| Contest rating | `1,644` (`Knight`) | Medium | `201` |
| Global contest ranking | `170,976 / 897,632` (Top `19.33%`) | Hard | `32` |
| Contests attended | `9` | Active days | `322` |
| Profile rank | `427,192` | Max streak | `247 days` |
| Submissions (past year) | `962` | Primary language | `Java` |

**Top problem-solving topics:**
- **Advanced:** Dynamic Programming (`61`) · Union Find (`13`) · Divide and Conquer (`10`)
- **Intermediate:** Hash Table (`70`) · Binary Search (`43`) · Math (`34`)
- **Fundamental:** Array (`195`) · String (`72`) · Sorting (`49`)

**2026 Milestones:** 200 Days Badge 2026 · Annual Badge 2026 · 100 Days Badge 2026

<p align="center">
  <a href="https://leetcode.com/u/rohit_patil_897/">
    <img src="https://leetcard.jacoblin.cool/rohit_patil_897?theme=dark&amp;font=DM%20Mono&amp;ext=contest" alt="Live LeetCode stats card for rohit_patil_897" />
  </a>
</p>

<sub>If the dynamic LeetCode card is temporarily unavailable or rate-limited, the verified snapshot table above reflects my 28 Dec 2026 profile. Codeforces data was checked on 28 Dec 2026 via the public Codeforces API.</sub>

---

## Featured Projects

### 1. [JobWallah](https://github.com/Rohitpatil990/JobWallah)
Full-stack career toolkit for building PDF resumes, searching jobs, and tracking applications.

`Java 21` · `Spring Boot` · `React 19` · `MySQL 8 / TiDB` · `Flyway` · `JWT` · `Docker`

- Controller → service → repository Spring Boot API with Flyway schema migrations and startup Hibernate validation.
- HttpOnly JWT cookie authentication with BCrypt password hashing, Apache PDFBox resume export, and Springdoc OpenAPI documentation.
- Docker Compose setup for local MySQL 8, Spring Boot API, and Vite frontend; backend tests (`mvn test`) and frontend checks included.

<sub>Optional third-party integrations (SerpAPI job search, Gemini suggestions, Razorpay checkout, SMTP reminders) require server-side environment keys and are disabled by default.</sub>

### 2. [CodeMitra](https://github.com/Rohitpatil990/CodeMitra-SpringBoot)
AI-assisted LeetCode interview helper pairing a Java 21 / Spring Boot API with a Manifest V3 Chrome Extension.

`Java 21` · `Spring Boot 3.5` · `MongoDB 7` · `Redis 7` · `Chrome Extension MV3` · `JWT` · `Gemini API`

- Separate HMAC signing keys for 15-minute access and 7-day refresh JWT cookies with unique `jti` claims, CSRF protection (`X-XSRF-TOKEN`), and SHA-256 pre-hashed BCrypt refresh-token rotation using atomic MongoDB `updateFirst`.
- Fail-closed Redis atomic Lua rate limiters for login (per IP and hashed email) and AI endpoints, plus 24-hour SHA-256 keyed response caching.
- Zero-dependency AST markdown parser in the extension avoids `dangerouslySetInnerHTML`; includes unit, MockMvc, and opt-in MongoDB/Redis integration tests (`mvn verify`).

### 3. [UPI Mesh Pro](https://github.com/Rohitpatil990/upi-mesh-pro)
Offline-first payment-ingestion prototype exploring encrypted packet handling, idempotency, and ledger consistency.

`Java 17` · `Spring Boot 3.3` · `Spring Data JPA` · `PostgreSQL 16` · `React 18` · `Docker`

- Hybrid RSA-2048 (OAEP-SHA256) + AES-256-GCM encrypted packets with digital signatures and freshness checks.
- Hash-based idempotency keyed on `SHA-256(ciphertext)` backed by a unique database constraint, deterministic lock ordering, and a durable PostgreSQL retry queue with optimistic locking and exponential backoff.
- Includes a 6-rule risk-scoring engine and Dijkstra / BFS route selection over a **simulated** relay topology.

<sub>Note: Device-to-device forwarding is simulated in software on the backend. Native Bluetooth / Wi-Fi Direct transport is not implemented, and this prototype does not solve real-world offline UPI double-spending.</sub>

<details>
<summary><strong>Architecture diagram — UPI Mesh Pro (simulated relay to ledger)</strong></summary>
<br />
<p><img src="./assets/upi-mesh-architecture.svg" width="100%" alt="UPI Mesh Pro packet ingestion flow: encrypted packet, simulated relays, atomic idempotency check, risk scoring, and transactional ledger settlement." /></p>
</details>

### Other Selected Work

| Project | Stack | Summary | Links |
|:---|:---|:---|:---|
| **VectorDB-Java** | `Java` · `HNSW` · `KD-Tree` · `Ollama` | Implements HNSW, KD-Tree, and brute-force search behind a REST API, paired with a local 768D Ollama RAG pipeline. | [Repository](https://github.com/Rohitpatil990/VectorDB-Java) |
| **FRCRCE Events** | `Node.js` · `Express` · `MongoDB` · `PDFKit` | Role-based campus event portal with proposals, approvals, capacity-aware waitlists, attendance, and PDF certificates. | [Repository](https://github.com/Rohitpatil990/frcrce-events) · [Preview](https://frcrce-events.vercel.app/) |
| **Deepfake Trust Platform** | `Python` · `FastAPI` · `PyTorch` · `OpenCV` | Experimental multi-modal prototype (image, video, audio) with Grad-CAM overlays and SHA-256 metadata. | [Repository](https://github.com/Rohitpatil990/deepfake-trust-platform) |
| **OnlySands** | `Flutter` · `Dart` · `Supabase` · `Google Maps` | Mobile viewer for sand-sample measurements, collection sites, and Supabase Realtime sensor events. | [Repository](https://github.com/Rohitpatil990/OnlySands-Mobile-Application) |

<details>
<summary><strong>Architecture diagram — VectorDB-Java (indexing &amp; RAG path)</strong></summary>
<br />
<p><img src="./assets/vectordb-architecture.svg" width="100%" alt="VectorDB-Java architecture: text chunked and embedded via Ollama into an HNSW index for local question answering, separate from demo search algorithm comparisons." /></p>
</details>

---

## Technical Skills

| Category | Technologies |
|:---|:---|
| **Languages** | Java · Python · C · C++ · JavaScript · TypeScript · Kotlin · Dart |
| **Backend &amp; APIs** | Spring Boot · Spring Security · Spring Data JPA · Node.js · Express.js · FastAPI · REST APIs |
| **Databases &amp; Cache** | PostgreSQL · MySQL / TiDB · MongoDB · Redis · H2 · Supabase · Firebase |
| **Tools &amp; Platforms** | Git · GitHub · Docker · Maven · Flyway · JUnit 5 · IntelliJ IDEA · Android Studio · Ollama |
| **CS Fundamentals** | Data Structures &amp; Algorithms · OOP · DBMS · Operating Systems · Computer Networks |
| **Engineering Concepts** | Transactions · Concurrency · Idempotency · API Security (JWT/CSRF) · Caching · Database Consistency · System Design |

---

## GitHub Activity

<p align="center">
  <img src="https://ghchart.rshah.org/5c8db8/Rohitpatil990" width="100%" alt="GitHub contribution chart for Rohitpatil990" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Rohitpatil990&amp;theme=github-dark-blue&amp;hide_border=true&amp;background=0B1220&amp;ring=73B7FF&amp;fire=56D6E8&amp;currStreakLabel=C8D4E3" width="68%" alt="GitHub contribution streak stats for Rohitpatil990" />
</p>

<sub>Public activity checked 1–28 Dec 2026: 19 public contributions across 5 active days, focused on <code>CodeMitra-SpringBoot</code>, <code>JobWallah</code>, and this profile repository. External stats cards may be rate-limited; the authoritative source is my <a href="https://github.com/Rohitpatil990">GitHub profile</a>.</sub>

---

## Contact

For software engineering roles, internships, or technical conversations:

- **Email:** [rohitpa0417@gmail.com](mailto:rohitpa0417@gmail.com)
- **GitHub:** [github.com/Rohitpatil990](https://github.com/Rohitpatil990)
- **LeetCode:** [leetcode.com/u/rohit_patil_897](https://leetcode.com/u/rohit_patil_897/)
- **Codeforces:** [codeforces.com/profile/rohit_patil_897](https://codeforces.com/profile/rohit_patil_897)
