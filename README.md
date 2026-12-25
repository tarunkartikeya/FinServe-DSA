# FinServe-DSA

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.4-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![H2](https://img.shields.io/badge/Database-H2%20In--Memory-09476B)

FinServe-DSA is a full-stack academic banking analytics and fraud-monitoring web application paired with an interactive Data Structures and Algorithms (DSA) execution lab. Built with Spring Boot 3.3.4 (Java 17) and React 19 + TypeScript, it exposes 28 algorithm endpoints across six algorithmic domains alongside CRUD workflows for customers, accounts, transactions, fraud events, investigation cases, and documents.

---

## Key Features

### Banking Operations & Fraud Screening (Backend + H2)
- Full CRUD REST APIs for customers, accounts, transactions, fraud events, investigation cases, and financial documents backed by Spring Data JPA and an H2 in-memory database (`MODE=MySQL`).
- Automated startup seeding (`DataSeeder`) populating 6 analysts, 105 customers, ~140–160 accounts, 520 transactions, derived fraud events/cases, 4 documents, 4 algorithm execution logs, and 3 audit logs.
- Transaction risk screening in `TransactionService.processTransaction()` executing the **Aho-Corasick** multi-pattern automaton over transaction descriptions and payment codes against 8 fraud keywords (`fraud`, `otp`, `blocked`, `stolen`, `unauthorized`, `phishing`, `launder`, `bypass`), applying a `100,000.00` transaction limit, computing heuristic risk scores (0–100), auto-creating `FraudEvent` / `InvestigationCase` records on escalated or blocked transactions, and recording audit logs.

### Interactive DSA Lab (28 Backend Endpoints + 23 React Visualizers)
- Execution metrics (`System.nanoTime()` runtime and JVM heap delta proxy) persisted to H2 via `AlgorithmExecutionService` on every `/api/dsa/*` call.
- Uniform `AlgorithmResponse` + `AlgorithmStep` DTO trace format driving step-by-step React visualizers.

| Module | Implemented Algorithm Classes |
|---|---|
| String Matching (4) | `KMPAlgorithm`, `ZFunctionAlgorithm`, `RabinKarpAlgorithm`, `AhoCorasickAlgorithm` |
| Suffix Structures (5) | `SuffixArrayAlgorithm`, `SAISAlgorithm` *(see limitations)*, `LCPKasaiAlgorithm`, `SuffixTreeAlgorithm` *(see limitations)*, `SuffixAutomatonAlgorithm` *(see limitations)* |
| Dynamic Programming (5) | `LevenshteinAlgorithm`, `DamerauLevenshteinAlgorithm`, `WeightedEditDistanceAlgorithm`, `BitmaskDPAlgorithm`, `MatrixChainMultiplicationAlgorithm` |
| Graph & Network Flow (5) | `FordFulkersonAlgorithm`, `EdmondsKarpAlgorithm`, `DinicAlgorithm`, `BipartiteMatchingAlgorithm`, `MinCutAlgorithm` |
| NP & Approximation (3) | `SAT3SolverAlgorithm`, `ReductionVisualizerAlgorithm` *(educational static narrative)*, `VertexCoverApproximationAlgorithm` |
| Randomized & Parallel (6) | `RandomizedQuickSortAlgorithm`, `MillerRabinAlgorithm`, `ReservoirSamplingAlgorithm`, `BlellochScanAlgorithm` *(sequential simulation)*, `ParallelReduceAlgorithm` (`ExecutorService`), `BrentTheoremCalculator` |

---

## Technology Stack

| Layer | Technologies (from `pom.xml` & `package.json`) |
|---|---|
| Backend | Java 17 *(Maven compiler target)*, Spring Boot 3.3.4 (`web`, `data-jpa`, `validation`, `test`), Maven Wrapper |
| Database | H2 in-memory database (`jdbc:h2:mem:finservedb`, `MODE=MySQL`); `mysql-connector-j` is declared in `pom.xml` but unused in `application.properties` |
| Frontend | React 19, TypeScript 6.0, Vite 8.3, React Router DOM 7.18, Tailwind CSS 4.3, Recharts 3.10, Framer Motion 14, Lucide React, `jspdf` + `jspdf-autotable`, `canvas-confetti`, `oxlint` |

---

## System Architecture

```mermaid
flowchart LR
    UI["React 19 + TypeScript SPA (:5173)"]
    API["Spring Boot 3.3.4 REST API (:8088)"]
    SVC["9 Services + 28 Algorithm @Component Beans"]
    JPA["Spring Data JPA (9 Repositories)"]
    DB[("H2 In-Memory DB (finservedb)")]

    UI -->|Axios / fetch to localhost:8088/api| API
    API --> SVC
    SVC --> JPA
    JPA --> DB
```

### API Route Groups

| Controller | Prefix | Key Operations |
|---|---|---|
| `AuthController` | `/api/auth` | `GET /roles`, `POST /login` *(demo/mocked)* |
| `AnalyticsController` | `/api/analytics` | `GET /dashboard-stats`, `GET /audit-logs` |
| `CustomerController` | `/api/customers` | CRUD (`GET`, `GET /{id}`, `POST`, `PUT /{id}`, `DELETE /{id}`) |
| `AccountController` | `/api/accounts` | CRUD + `PATCH /{id}/status` |
| `TransactionController` | `/api/transactions` | List, recent, high-risk, `POST /process`, `POST /send-otp`, `POST /verify-otp`, `PATCH /{id}/status` |
| `FraudController` | `/api/fraud-events` | List, recent, get, `PATCH /{id}/status` |
| `InvestigationController` | `/api/investigations` | List, analysts, get, `PATCH /{id}` |
| `DocumentController` | `/api/documents` | List, get, `POST`, `DELETE /{id}` |
| `DsaController` | `/api/dsa` | `GET /executions` + 28 `POST` runner endpoints |

---

## Project Structure

```text
FinServe-DSA/
├── backend/
│   ├── src/main/java/com/finserve/
│   │   ├── FinServeApplication.java
│   │   ├── algorithm/         # dp/, graph/, np/, parallel/, randomized/, string/, suffix/
│   │   ├── config/            # CorsConfig, DataSeeder
│   │   ├── controller/        # 9 REST controllers
│   │   ├── dto/               # 8 request/response & step-trace DTOs
│   │   ├── model/             # 9 JPA entities
│   │   ├── repository/        # 9 Spring Data JPA repositories
│   │   └── service/           # 9 service classes
│   ├── src/main/resources/application.properties
│   ├── src/test/java/com/finserve/algorithm/AlgorithmTests.java
│   ├── mvnw / mvnw.cmd
│   └── pom.xml
├── frontend/
│   ├── src/
│   │   ├── components/        # common/, layout/, stream/, visualizers/ (23 visualizers)
│   │   ├── context/           # AuthContext, DemoContext
│   │   ├── pages/             # Dashboard, Login, analytics/, dsa/, financial/, system/
│   │   ├── services/api.ts
│   │   ├── types/index.ts
│   │   └── App.tsx
│   ├── package.json
│   └── vite.config.ts
└── README.md
```

---

## Prerequisites

- **JDK 17+** (note: `backend/pom.xml` targets Java 17, correcting the earlier README mention of Java 25)
- **Node.js 18+** and `npm`
- No external database installation required (H2 runs in memory and seeds automatically)

---

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/tarunkartikeya/FinServe-DSA.git
cd FinServe-DSA
```

### 2. Run the backend (`http://localhost:8088`)

```bash
cd backend
# Windows
.\mvnw.cmd spring-boot:run
# Linux / macOS
./mvnw spring-boot:run
```

### 3. Run the frontend (`http://localhost:5173`)

```bash
cd frontend
npm install
npm run dev
```

To create a production frontend bundle:

```bash
npm run build
```

---

## Environment Variables

No environment variables are currently read by the codebase. Backend settings are configured in `backend/src/main/resources/application.properties`, and the frontend API base URL is hardcoded to `http://localhost:8088/api` in `frontend/src/services/api.ts`.

---

## Testing and Validation

### Automated Tests (Execution-Verified)

Backend unit tests live in `backend/src/test/java/com/finserve/algorithm/AlgorithmTests.java` (12 JUnit 5 tests covering KMP, Z-Function, Rabin-Karp, Aho-Corasick, Suffix Array + Kasai LCP, Levenshtein/Damerau, Matrix Chain Multiplication, Network Flow, 3-SAT, Randomized QuickSort, Miller-Rabin, and Parallel Scan/Reduce).

Command executed during audit (`JDK 25.0.3`, Windows):

```bash
cd backend
.\mvnw.cmd test -q
```

Exact Maven Surefire result:

```text
Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.374 s -- in com.finserve.algorithm.AlgorithmTests
```

*Note: Several test assertions check only `assertNotNull(...)` rather than exact expected outputs, and there are currently no controller, service, integration, or frontend tests. Full server + frontend interactive runtime was not started during this audit.*

---

## Known Limitations and Simulated Components

To represent the implementation accurately, note the following academic/demo simplifications present in the source code:

1. **Mocked Authentication & RBAC:** There is no Spring Security dependency. `AuthController.login()` accepts any credentials, trusts the client-supplied role, and returns a random UUID-prefixed string. `AuthContext.tsx` defaults to a logged-in `ADMINISTRATOR` demo session in `localStorage`.
2. **Simulated OTP Flow:** `TransactionController` returns a hardcoded OTP value in the API response, and both controller and service validation accept `"123456"` or any 6-character string.
3. **Simulated Live Stream & Chart Series:** `LiveTransactionStream.tsx` and `StreamAnalyticsPage.tsx` generate synthetic events with `Math.random()` / `setInterval`. `ReportService.java` returns static arrays for hourly volume, DSA distribution, and risk distribution charts (scalar totals/volume/fraud rate come from H2).
4. **Algorithm Implementation Caveats:**
   - `SAISAlgorithm.java` classifies S/L types and LMS indices, then falls back to sorting suffix strings (`O(N² log N)`) rather than full linear-time induced sorting.
   - `SuffixTreeAlgorithm.java` uses a single-pass edge loop that does not re-traverse child edges when an edge matches completely, dropping deeper suffixes.
   - `SuffixAutomatonAlgorithm.java` estimates distinct substrings with `sz * (sz - 1) / 2` instead of summing `len[v] - len[link[v]]`.
   - `BlellochScanAlgorithm.java` simulates up-sweep/down-sweep sequentially on one thread; `ReductionVisualizerAlgorithm.java` outputs static educational reduction steps.
   - `ParallelReduceAlgorithm.java` spawns an `ExecutorService` thread pool but omits `try/finally` around `shutdown()` and swallows execution exceptions.
   - `DsaController.java` passes `null` (default demo inputs) for several graph/DP/NP endpoints (`bitmask-dp`, `ford-fulkerson`, `edmonds-karp`, `dinic`, `matching`, `min-cut`, `vertex-cover`).
   - Document search uses JPQL `LIKE` matching rather than suffix structures; `kmpAlgorithm` and `levenshteinAlgorithm` are injected in `TransactionService` but not called.
5. **Development Security Settings:** H2 console is enabled with `web-allow-others=true` and an empty password; CORS allows `*` origin patterns.
6. **Hardcoded API URL:** `frontend/src/services/api.ts` points directly to `http://localhost:8088/api`, bypassing the Vite dev proxy.

---

## Future Improvements

- Add Spring Security with BCrypt password hashing, signed JWT authentication, and server-side RBAC enforcement.
- Replace the simulated OTP check with a time-limited, cryptographically random, single-use OTP store.
- Complete full induced sorting in `SAISAlgorithm`, proper multi-level traversal (or Ukkonen's algorithm) in `SuffixTreeAlgorithm`, and exact substring counting in `SuffixAutomatonAlgorithm`.
- Wire request payloads into all graph/DP/NP endpoints and replace hardcoded dashboard chart arrays with database aggregation queries.
- Replace the hardcoded frontend API URL with `VITE_API_URL` and add Docker Compose plus PostgreSQL configuration.
- Expand test coverage to assert exact algorithmic invariants, REST controller contracts, and frontend components.

---

## Contributors

Per `frontend/src/pages/system/AboutPage.tsx`, FinServe-DSA was built as a 3-member B.Tech academic team project:

- **B. T. B. A. Kartikeya** (`2500030890` / `tarunkartikeya`)
- **M. Abhiram** (`2500030834`)
- **B. Abhiram Varma** *(note: `AboutPage.tsx` duplicates `2500030834` as the registration number for this entry; verify before publication)*

Git commit history records 2 commits uploaded under `klu-2500030890`.

---

## License

No `LICENSE` file is currently present in this repository. All rights reserved by the authors until a license is added.
