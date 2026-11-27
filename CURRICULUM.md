# JarviS — Full-stack AI & Infrastructure Engineering Curriculum

> **期間：6週間｜学習・開発・IT日本語**  
> Lộ trình 42 ngày học lại nền tảng, xây dựng sản phẩm thực tế và chuẩn bị ứng tuyển Software Engineer onsite tại Nhật Bản.

**Phiên bản:** 1.0 · **Thời gian:** 6 tuần, tối đa 420 giờ · **Hình thức:** Individual project / Project-based learning  
**Sản phẩm:** JarviS — AI-powered Incident Investigation Platform  
**Ngôn ngữ học:** Tiếng Việt / tiếng Anh cho kiến thức kỹ thuật; tiếng Nhật cho giao tiếp, báo cáo và tài liệu chọn lọc.

---

## Mục lục

- [1. Mục tiêu và phạm vi](#1-mục-tiêu-và-phạm-vi)
- [2. Kiến trúc và technology stack](#2-kiến-trúc-và-technology-stack)
- [3. Phương pháp học và lịch hằng ngày](#3-phương-pháp-học-và-lịch-hằng-ngày)
- [4. Roadmap 6 tuần](#4-roadmap-6-tuần)
- [5. Curriculum chi tiết 42 ngày](#5-curriculum-chi-tiết-42-ngày)
- [6. Hệ thống luyện IT Japanese](#6-hệ-thống-luyện-it-japanese)
- [7. Kiểm thử, đánh giá và Definition of Done](#7-kiểm-thử-đánh-giá-và-definition-of-done)
- [8. Learning workspace và quy tắc AI mentor](#8-learning-workspace-và-quy-tắc-ai-mentor)
- [9. Theo dõi tiến độ và milestone gates](#9-theo-dõi-tiến-độ-và-milestone-gates)
- [10. Portfolio và phỏng vấn](#10-portfolio-và-phỏng-vấn)
- [11. Tài liệu tham khảo](#11-tài-liệu-tham-khảo)

## 1. Mục tiêu và phạm vi

### 1.1. Định hướng

JD hướng đến kỹ sư phát triển hệ thống Web/nghiệp vụ tích hợp Generative AI, AI Agent, RAG, API, dữ liệu, Cloud và CI/CD. Lộ trình này ưu tiên khả năng tự thiết kế, triển khai, kiểm chứng và giải thích hệ thống bằng tiếng Nhật, thay vì chạy theo số lượng framework.

**Giả định đầu vào:** đã có nền tảng lập trình Web, React/TypeScript, Linux và Networking; cần ôn lại Python/backend/database và học AI Engineering có hệ thống. Tiếng Nhật khoảng JLPT N2 (103/180), ưu tiên phản xạ nói và nghe chuyên ngành hơn luyện đề JLPT trong giai đoạn này. Có thể sử dụng Kali Linux hoặc môi trường Linux tương đương cho lab, macOS cho công việc phát triển thông thường. Chưa giả định đã có tài khoản AWS, domain hay ngân sách LLM cụ thể.

### 1.2. Kết quả mong muốn

| Năng lực | Bằng chứng đầu ra |
| --- | --- |
| Python/backend | API, parser, collector, worker, error handling, test suite tự viết |
| Database | ERD, migration, SQL, transaction, benchmark index |
| Networking/Linux | Packet capture, giải thích TCP/HTTP/DNS/TLS, container network và lỗi kết nối |
| AI Engineering | RAG tự xây, structured outputs, bounded tool-calling agent, evaluation có ground truth |
| Cloud/DevOps | Docker Compose, CI, triển khai AWS, HTTPS, quy trình backup/restore/rollback |
| Security | Threat model, xác thực/phân quyền, redaction, kiểm thử input và prompt injection |
| Japanese | 42日報, 6成果物レビュー, giao tiếp kỹ thuật hằng ngày, README tiếng Nhật, mock interview |
| Portfolio | Git repository, demo, architecture/ADR, báo cáo benchmark và evaluation, CV có số liệu thật |

### 1.3. Bài toán sản phẩm

JarviS hỗ trợ kỹ sư vận hành điều tra sự cố dựa trên log từ nhiều dịch vụ. Hệ thống tiếp nhận và chuẩn hóa log, dùng rule xác định incident, cho phép AI truy vấn dữ liệu bằng các tool read-only và truy xuất runbook bằng RAG, sau đó sinh báo cáo có căn cứ để kỹ sư review.

Luồng chính: **Log source → Collector → Ingestion → PostgreSQL → Detection → Incident → Investigation job → AI Agent + RAG → Report → Human review.** AI không tự động sửa server, không thực thi shell tùy ý và không tự đóng incident.

### 1.4. Scope và ưu tiên

| Must-have (P0) | Should-have (P1) | Stretch (P2) |
| --- | --- | --- |
| Nginx access log + app JSON log | Linux auth log và các nguồn phụ | OpenTelemetry integration |
| Batch ingestion, validation, dedup | Retry bền vững hơn bằng spool | Broker ngoài / Redis / Kafka |
| Rule-based detection, incident lifecycle | Correlation nhiều dịch vụ nâng cao | ML anomaly detection |
| PostgreSQL + pgvector, vector search | Hybrid search, reranking | Vector index tuning chuyên sâu |
| Bounded agent, 3–5 read-only tools | SSE cho investigation trace | Multi-agent, realtime metrics |
| Worker có trạng thái job bền vững | Job cancellation / retry nâng cao | Distributed workers |
| Dashboard tối giản, auth, access control | Nhiều role và tenant isolation | SSO, full multi-tenancy |
| Docker Compose, CI, EC2 deployment | CD tự động có approval | Kubernetes, Terraform, managed DB |
| Evaluation + test + demo + README ja | 50 evaluation cases | Advanced tracing / alert integration |

**Không làm trong MVP:** training/fine-tuning LLM, microservices, Kubernetes, Kafka, shell agent, tự khắc phục sự cố, pentest hệ thống bên ngoài. Chỉ sử dụng dữ liệu giả lập hoặc dữ liệu được phép và đã loại thông tin nhạy cảm.

### 1.5. Demo cases

| ID | Sự cố | Bằng chứng dự kiến | Mức ưu tiên |
| --- | --- | --- | --- |
| C01 | Database connection pool exhaustion | App log acquire timeout + pool usage log + Nginx 5xx | P0 |
| C02 | DNS resolution failure | App resolver error + dependency connectivity failure | P0 |
| C03 | HTTP upstream timeout | Nginx 504 + upstream duration/app log | P0 |
| C04 | SSH authentication failure spike | Linux auth log và nhiều failure trong time window | P1 |
| C05 | Disk space exhaustion | App ENOSPC / disk metric log | P1 |
| C06 | Insufficient / conflicting evidence | Chỉ có symptom hoặc các log mâu thuẫn | P0 |

Các case P0 phải có fixture tái tạo được. Ít nhất một case dùng Nginx/app thực trong lab local có kiểm soát; các case còn lại có thể mô phỏng bằng dữ liệu synthetic với ground truth độc lập. Không giả mạo kết quả là incident thực tế. Nếu nhiều nguyên nhân hợp lý, report phải nêu giả thuyết, giới hạn và bước kiểm tra bổ sung.

## 2. Kiến trúc và technology stack

```mermaid
flowchart TD
    S[Simulated services / Nginx / App] --> C[Python collector]
    C --> I[FastAPI ingestion API]
    I --> DB[(PostgreSQL + pgvector)]
    I --> D[Rule-based detection]
    D --> DB
    U[React + TypeScript] --> P[Nginx reverse proxy]
    P --> A[FastAPI application API]
    A --> DB
    A --> J[Persisted investigation jobs]
    J --> W[Python investigation worker]
    W --> T[Read-only tool registry]
    T --> DB
    W --> L[External LLM API]
    W --> DB
    K[Sanitized runbooks] --> R[Ingestion + embedding pipeline]
    R --> DB
```

Diagram mô tả logic, không phải các network boundary thực. `J` là bảng job trong PostgreSQL, không bắt buộc là một service riêng. LLM API là dependency bên ngoài. Trình duyệt không gọi trực tiếp LLM hoặc database.

| Layer | Công nghệ chọn | Nội dung phải hiểu |
| --- | --- | --- |
| Backend | Python, FastAPI, Pydantic, Uvicorn | Object model, typing, ASGI, validation, lifecycle, async vs sync |
| Persistence | PostgreSQL, SQLAlchemy, Alembic, pgvector | SQL, constraints, transactions, migrations, indexes, vectors |
| Data ingestion | Python CLI, HTTPX, bounded batching | File IO, rotation, retry, dedup, timeout, backpressure |
| Detection | Python rules, SQL/time window | Threshold, event time, incident correlation, state machine |
| AI | Một LLM API + embedding API, adapter riêng | Tokens, structured output, tool calling, context assembly, budgets |
| Worker | Một Python worker, PostgreSQL job table | Claim/lease, idempotency, restart recovery, status transitions |
| Frontend | React, TypeScript, Vite, TanStack Query nếu cần | API integration, server state, polling, rendering/error states |
| Infrastructure | Docker, Compose, Nginx, AWS EC2/IAM/VPC/EBS | Process isolation, networking, reverse proxy, TLS, deployment |
| Quality | Pytest, HTTPX, Locust tùy chọn, GitHub Actions | Unit/integration/E2E, CI, benchmark, evaluation |

**Quyết định ban đầu (có thể thay đổi bằng ADR):** modular monolith; một database; worker chạy process riêng cùng codebase; exact vector search trước ANN; polling trước SSE; SDK LLM trực tiếp trước framework agent. Chọn phiên bản ổn định tương thích khi bắt đầu, ghi vào lockfile; không cần dùng nhiều ngôn ngữ/cloud chỉ để liệt kê trong CV.

### Data model khởi điểm

`services` → `log_events`; `incidents` ↔ `incident_events` ↔ `log_events`; `incidents` → `investigation_jobs` → `tool_executions` / `investigation_reports`; `documents` → `document_chunks`; `users` và `audit_events` cho access control. Thiết kế ERD chi tiết và constraints trong tuần 1–4; không cần tạo toàn bộ bảng ngày đầu.

### Trạng thái nghiệp vụ

- Incident: `OPEN → INVESTIGATING → RESOLVED`; failure của investigation không đồng nghĩa incident đã được giải quyết. Có thể đưa về `OPEN` sau điều tra thất bại hoặc reopen theo policy.
- Investigation job: `QUEUED → RUNNING → SUCCEEDED | FAILED`; lease hết hạn được đưa về queue có giới hạn attempt. MVP không cần cancellation.
- Report: immutable theo từng investigation attempt thành công; kỹ sư review và resolve incident thủ công.

## 3. Phương pháp học và lịch hằng ngày

### 3.1. Ngân sách thời gian

| Hoạt động | Mỗi ngày | 42 ngày tối đa |
| --- | ---: | ---: |
| Theory / documentation | 1h30 | 63h |
| Technical lab | 1h | 42h |
| Project build | 3h30 | 147h |
| Testing / debugging | 1h | 42h |
| Review / documentation | 1h | 42h |
| IT Japanese vocabulary | 30m | 21h |
| Listening / shadowing | 30m | 21h |
| Speaking / roleplay | 45m | 31.5h |
| 日報 / writing | 15m | 10.5h |
| **Tổng** | **10h** | **420h (336h kỹ thuật + 84h Nhật)** |

420h là trần, không phải KPI bắt buộc. Ngày 7, 14, 21, 28, 35, 42 dành cho consolidation; có thể giảm xuống 5–6h. Nếu 6 ngày thường × 10h + 1 ngày review × 5h/tuần, tổng là 390h. Nếu giảm thời gian vì đồ án tốt nghiệp hoặc mệt mỏi, cắt P2/P1 trước; không bỏ test, lab cốt lõi hay speaking.

### 3.2. Lịch mẫu

| Giờ | Hoạt động |
| --- | --- |
| 06:00–06:30 | Nhật: listening + shadowing |
| 06:30–08:00 | Technical theory (đọc docs / ghi sơ đồ cơ chế) |
| 08:30–09:00 | Nhật: từ vựng / collocations |
| 09:00–10:00 | Technical lab độc lập |
| 10:00–12:00 | Build session 1 |
| 13:30–15:00 | Build session 2 |
| 15:15–16:15 | Testing / debugging |
| 16:15–17:15 | Review / notes / commit |
| 19:00–19:45 | Nhật: roleplay, technical explanation, Q&A bằng giọng nói |
| 19:45–20:00 | 日報 bằng tiếng Nhật |

Giờ chỉ là gợi ý. Có thể chuyển block để phù hợp lịch cá nhân; giữ đủ ngủ, nghỉ và thời gian vận động. Không cộng thêm thời gian đọc tài liệu tiếng Nhật ngoài tổng 10h nếu đã nằm trong technical theory.

### 3.3. Learning loop (áp dụng mỗi ngày)

1. **Problem:** xác định câu hỏi kỹ thuật cần giải quyết và acceptance criterion.
2. **Study:** đọc documentation có mục tiêu; viết giả thuyết về cơ chế bên dưới.
3. **Experiment:** tạo lab nhỏ không phụ thuộc project, dự đoán kết quả trước khi chạy.
4. **Implement:** đưa kiến thức vào feature thực tế; ghi rõ trade-off.
5. **Verify:** kiểm chứng bằng test, logs, packet capture, benchmark hoặc output tái tạo được.
6. **Explain:** giải thích bằng tiếng Việt/Anh rồi trình bày ngắn bằng tiếng Nhật; ghi lại điểm còn chưa hiểu.

**Một ngày hoàn thành khi có bằng chứng**, không phải khi đọc đủ số trang. Nếu vượt timebox, giữ nguyên test nhỏ và implementation tối thiểu, ghi blocker vào `PROGRESS.md`; đưa phần mở rộng vào backlog.

### 3.4. Cách học từng công nghệ

Hỏi 5 câu: công nghệ giải quyết vấn đề gì, interface hoạt động thế nào, cơ chế bên dưới là gì, failure modes nào tồn tại, và khi nào không nên dùng nó. Ưu tiên tài liệu chính thức; tìm một bài giải thích/video tiếng Nhật tương ứng. Không cần học toàn bộ course trước khi bắt đầu code.

## 4. Roadmap 6 tuần

| Tuần | Chủ đề | Mốc sản phẩm | Tiếng Nhật | Gate |
| --- | --- | --- | --- | --- |
| 1 | Python, Web, SQL, FastAPI | Log Management API | Webシステム・DB | API nhận, lưu và truy vấn log |
| 2 | Linux, networking, concurrency, detection | Incident Detection System | 障害検知・原因調査 | Collector + rules tạo incident tự động |
| 3 | LLM, embeddings, RAG | RAG Incident Analyzer | 生成AI・RAG | Báo cáo có evidence và baseline eval |
| 4 | Agent, jobs, UI, security | JarviS MVP local | 設計・実装・レビュー | Demo E2E + access control |
| 5 | Docker, AWS, CI/CD, operations | Deployed Application | 環境構築・運用 | HTTPS, CI, restore, rollback |
| 6 | Testing, performance, AI/security eval, interview | Portfolio Release | 品質保証・技術面接 | Báo cáo thật, demo ja, CV |

## 5. Curriculum chi tiết 42 ngày

Mỗi ngày bên dưới có mục tiêu, nội dung học, lab, implementation, verification và nhiệm vụ tiếng Nhật. Dùng bảng thời gian ở mục 3 cho từng ngày. `P0/P1/P2` chỉ mức ưu tiên phạm vi, không phải mức độ khó. Nguồn học theo mã [Rxx] ở mục 11. Các ngày review có thể dùng toàn bộ thời gian cho sửa lỗi và ôn tập thay vì mở thêm feature.

### Week 1 — Software & Backend Foundation (Days 01–07)

**Milestone:** Log Management API. **Theme JP:** Webシステムの基本構成・バックエンド開発.  
**Core:** Python, HTTP, FastAPI, SQL, ORM, migrations, Docker, tests. **Prerequisites:** Git, editor, Python, Docker, curl. **Sources:** R01–R07.

#### Day 01 — Python refresh & first log parser
- **Problem:** Làm sao chuyển một file text thành các record có thể kiểm tra và truy vấn?
- **Study:** object/reference, mutable vs immutable, collections, functions, typing, exception handling, virtualenv, timezone-aware datetime. Bỏ qua syntax đã thành thạo.
- **Lab:** so sánh aliasing với copy; dùng iterator đọc file từng dòng thay vì `read()`; thử input malformed, timestamp sai và file trống.
- **Build:** tạo repo, `.gitignore`, dependency lock, `src` hoặc package layout; viết CLI parse application JSON log thành schema tạm thời (`event_id`, timestamp UTC, service, severity, message, metadata). Tách stdout dữ liệu và stderr lỗi.
- **Verify:** pytest cho valid/malformed/missing field; chạy CLI trên fixture ít nhất 100 dòng; không làm crash cả batch vì một dòng lỗi. Ghi memory observation và commit.
- **Japanese:** 処理、引数、戻り値、例外処理、型、可変、ログ. Listening: tìm `Python 例外処理 仕組み`. Nói 2 phút: 「このプログラムは何をするものですか。異常な入力はどう処理しますか。」 日報: hôm nay parse được gì, còn lỗi gì.

#### Day 02 — Modularization & parser contracts
- **Problem:** Thêm log format mà không sửa toàn bộ chương trình.
- **Study:** OOP, composition vs inheritance, dataclass, Protocol/interface, generator, context manager, regex, timezone normalization.
- **Lab:** implement hai parser theo cùng interface; thử generator lazy evaluation; benchmark đọc theo dòng và đọc toàn bộ file nhỏ.
- **Build:** Nginx access log parser + JSON parser; chuẩn hóa vào một domain model; giữ raw reference nếu cần nhưng giới hạn kích thước và loại thông tin nhạy cảm. Tách parser, normalizer, domain models và CLI.
- **Verify:** golden fixtures cho hai format; kiểm tra missing timezone, invalid status và unknown fields; có test cho parser selection. Chứng minh thêm format không sửa core.
- **Japanese:** クラス、継承、合成、責務、共通化、拡張性、依存関係. Roleplay design review: 「なぜこのようにモジュールを分けたのですか。」 Vẽ module diagram và giải thích bằng tiếng Nhật.

#### Day 03 — TCP, sockets & HTTP mechanics
- **Problem:** Điều gì xảy ra khi collector gửi log qua HTTP?
- **Study:** TCP stream, socket, ports, DNS cơ bản, HTTP method/status/header/body, Content-Length, JSON, REST semantics.
- **Lab:** viết HTTP/1.x server tối giản bằng Python socket chỉ bind localhost; dùng curl `-v`, `ss`, `tcpdump` quan sát request, response, handshake; thử partial reads. Không dùng server lab làm production code.
- **Build:** viết API contract cho POST logs/batch và GET logs; định nghĩa status code, pagination, validation errors, kích thước request, event identity.
- **Verify:** capture hoặc terminal trace có chú thích; giải thích TCP không giữ ranh giới HTTP message; ghi ví dụ request/response vào docs.
- **Japanese:** 通信、接続、送信、受信、要求、応答、ヘッダー、接続先. Nói: 「クライアントがHTTPリクエストを送信してからレスポンスを受け取るまでの流れを説明してください。」

#### Day 04 — FastAPI, ASGI & validation
- **Problem:** Chuyển API contract thành service có validation và error responses.
- **Study:** ASGI/Uvicorn, request lifecycle, Pydantic schema, router, dependency injection, sync/async endpoint, exception mapping, OpenAPI.
- **Lab:** tạo endpoint echo, quan sát 200/422; dependency đơn giản; so sánh blocking call trong async endpoint với threadpool ở mức minh họa.
- **Build:** FastAPI app, `/health`, `POST /api/v1/logs`, `POST /api/v1/logs/batch`; storage in-memory tạm thời; request size/batch limits, schema và error handler thống nhất.
- **Verify:** TestClient/HTTPX tests cho valid, invalid, batch quá giới hạn; kiểm tra OpenAPI. Vẽ request lifecycle từ Uvicorn đến handler.
- **Japanese:** 実装、入力検証、依存性注入、仕様、例外、処理順序. Roleplay: 「このAPIの入力、出力、異常系について説明してください。」

#### Day 05 — PostgreSQL & relational design
- **Problem:** Lưu và truy vấn log bền vững, tránh dữ liệu không hợp lệ.
- **Study:** relational model, PK/FK, UNIQUE/CHECK, normalization, JOIN, aggregate, `TIMESTAMPTZ`, transaction cơ bản, JSONB khi phù hợp.
- **Lab:** tạo bảng bằng SQL thuần, insert/query bằng psql, cố tình vi phạm constraint, rollback một transaction; thử `GROUP BY` theo service và severity.
- **Build:** ERD cho `services`, `log_events`; SQL schema prototype, stable event identity/dedup strategy, query contract theo time range/service/severity, pagination có thứ tự ổn định.
- **Verify:** SQL script tái tạo được từ DB trống; test duplicate, FK, invalid field; giải thích vì sao dùng column riêng thay vì dồn hết vào JSONB.
- **Japanese:** 主キー、外部キー、制約、正規化、参照整合性、永続化. Nói bằng ERD: 「テーブル間の関係と制約を説明してください。」

#### Day 06 — ORM, migrations & Docker Compose
- **Problem:** API phải lưu dữ liệu thật và chạy đồng nhất trên máy khác.
- **Study:** SQLAlchemy model, session vs transaction, connection pool, Alembic migration, Docker image/container, volume, service discovery cơ bản.
- **Lab:** xem SQL do ORM tạo; cố tình raise exception để kiểm tra rollback; restart PostgreSQL container và xác minh dữ liệu còn trong volume.
- **Build:** Compose chạy PostgreSQL (chọn image tương thích pgvector về sau); kết nối FastAPI, repository/service nếu cần, initial migration; API GET logs/detail/statistics; `.env.example` không chứa secret.
- **Verify:** từ DB trống migrate thành công; integration tests CRUD/filters/pagination; log SQL chỉ ở dev; DB credentials và secrets không commit.
- **Japanese:** 接続、トランザクション、コミット、ロールバック、環境構築、永続化. Roleplay: 「データベースに接続できない場合、どう対応しますか。」

#### Day 07 — Review gate 1: Log Management API
- **Study/review:** Python object model, parser contract, HTTP semantics, ASGI, SQL/ORM, database transactions, Docker volume.
- **Lab/Build:** clone hoặc clean checkout, khởi chạy DB, migrate, ingest fixture và query qua curl; refactor phần chưa rõ. Viết README quickstart và sơ đồ backend đầu tiên.
- **Verify:** API nhận và normalize hai format, duplicate không tạo log mới, query có filters và pagination, test suite pass; thử DB down và xác định behavior. Không học framework mới.
- **Japanese deliverable:** 3–5 phút demo backend bằng tiếng Nhật, không đọc script; 5 câu hỏi về HTTP, FastAPI, SQL, Docker. Tóm tắt weekly review: 完了事項・課題・次週の予定.
- **Gate:** đánh dấu W1 chỉ khi tái tạo được trên môi trường sạch; nếu không, chuyển phần P1 sang backlog.

---

### Week 2 — Systems & Data Engineering (Days 08–14)

**Milestone:** Incident Detection System. **Theme JP:** システム監視・障害検知・原因の切り分け.  
**Core:** file/process/networking, async IO, batching, reliability, indexing, detection rules. **Sources:** R01, R03, R05, R07–R10.

#### Day 08 — Linux processes & log collection
- **Problem:** Thu log liên tục thay vì upload file thủ công.
- **Study:** process, stdout/stderr, file descriptors, inode, file offset, signals, journald và log rotation/truncation.
- **Lab:** dùng `ps`, `lsof` (nếu có), `/proc/<pid>/fd`, `tail -F`, `journalctl`; mô phỏng append, rename/rotation và truncation trên file lab.
- **Build:** Python collector theo dõi Nginx/app file, lưu cursor tối thiểu; gửi record qua HTTPX, shutdown sạch; ghi log lỗi và cấu hình source rõ ràng.
- **Verify:** append log thì collector nhận; restart/rotation được xử lý hoặc có giới hạn được ghi rõ; event ID ổn định khi gửi lại, không âm thầm mất dữ liệu.
- **Japanese:** プロセス、標準出力、監視、収集、追記、再起動、ローテーション. Giải thích: 「ログ収集プログラムはファイルの変更をどのように検知しますか。」

#### Day 09 — Container networking & observability lab
- **Problem:** Vì sao backend kết nối được tới `postgres:5432` nhưng không phải `localhost:5432`?
- **Study:** interfaces, IP/subnet, routing, DNS resolver, NAT, namespaces, veth, Linux bridge, port publishing, service discovery.
- **Lab:** trên Linux, dùng `docker network inspect`, `ip link`, `bridge link`, `ip route`, `ss`, `tcpdump`; kiểm tra DNS service name từ container, so sánh host/container localhost. Chỉ capture lab của mình.
- **Build:** thêm backend/collector vào Compose; internal DB network; chỉ expose API khi cần; xác định healthcheck và dependency readiness (không chỉ startup order).
- **Verify:** network diagram có địa chỉ ví dụ thực từ lab; DB không publish port trong cấu hình triển khai; backend truy cập được DB và có diagnostic logs khi lỗi.
- **Japanese:** 名前解決、経路、仮想ネットワーク、通信経路、公開ポート、接続先. Nói theo diagram: 「コンテナ間の通信はどのような仕組みになっていますか。」

#### Day 10 — Concurrency & asynchronous IO
- **Problem:** Collector chậm do mỗi request phải đợi network.
- **Study:** threads vs processes vs coroutines, event loop, blocking I/O, GIL trong cấu hình Python thông thường, cancellation, bounded concurrency.
- **Lab:** chạy mock HTTP endpoint có delay; so sánh sequential, thread pool và asyncio với cùng workload, timeout, giới hạn concurrency; đo wall time và error rate.
- **Build:** chuyển phần gửi batch sang HTTPX async client hoặc chọn sync nếu benchmark và độ phức tạp không đáng; reuse connection; tách CPU-bound parsing nếu cần.
- **Verify:** lưu bảng đo và lý do lựa chọn; không tạo task vô hạn; test timeout/cancellation; giải thích khi async không giúp CPU-bound work.
- **Japanese:** 同期処理、非同期処理、並行処理、並列処理、待ち時間、処理能力. Q&A: 「非同期処理を採用した理由は何ですか。どのような場合に効果がありませんか。」

#### Day 11 — Batch, retry, dedup & backpressure
- **Problem:** Network/database bị gián đoạn trong lúc ingest log.
- **Study:** batching, bounded queue, timeout, exponential backoff+jitter, retryable vs permanent errors, at-least-once delivery, idempotency, backpressure.
- **Lab:** mock endpoint trả 429/503/400; mô phỏng timeout sau server commit; quan sát duplicate risk và queue growth.
- **Build:** batch theo count/time, retry giới hạn, cursor chỉ advance sau ack, unique event ID ở DB; log dead-letter hoặc explicit failure, giới hạn buffer; spool bền vững nếu còn thời gian.
- **Verify:** mất kết nối rồi hồi phục; duplicate retry không tăng count; 400 không retry vô hạn; ghi rõ behavior khi queue đầy, crash hoặc mất file nguồn.
- **Japanese:** 再試行、重複、冪等性、タイムアウト、上限、再送、障害復旧. Roleplay báo cáo lỗi kết nối: hiện tượng, ảnh hưởng, nguyên nhân giả định, biện pháp.

#### Day 12 — SQL performance & indexes
- **Problem:** API log search chậm khi data tăng.
- **Study:** B-tree, composite index, selectivity, `EXPLAIN (ANALYZE, BUFFERS)`, sequential scan, write overhead, transaction isolation cơ bản.
- **Lab:** sinh 100k log synthetic; so sánh query trước/sau index (cùng dataset, filter, hardware, repeated runs); nếu còn thời gian tăng tới 1M. Quan sát insert overhead.
- **Build:** migration tạo index phù hợp query thực tế, ví dụ `(service_id, timestamp)`; kiểm tra pagination; tránh thêm index chỉ vì có thể.
- **Verify:** lưu execution plan, timings, dataset/config, kết luận và trade-off. Không chạy `EXPLAIN ANALYZE` cho câu lệnh thay đổi dữ liệu trên DB thật nếu chưa hiểu tác động.
- **Japanese:** 性能改善、検索条件、実行計画、複合インデックス、処理時間、負荷. Báo cáo 3 phút: 「改善前後でどのような違いがありましたか。」 Dùng số liệu đo thật.

#### Day 13 — Detection engine & incident lifecycle
- **Problem:** Biến log thành incident có business logic nhất quán.
- **Study:** event vs incident, rolling time windows, threshold, correlation key, event time vs processing time, state machine, transaction/race conditions.
- **Lab:** dùng fixture kiểm thử threshold tại boundary và event out-of-order; mô phỏng hai batch cùng vượt ngưỡng.
- **Build:** `incidents`, `incident_events`, rule engine: HTTP 5xx rate với minimum volume, DB/DNS error pattern; dedup theo service+rule+window/policy; trạng thái OPEN/INVESTIGATING/RESOLVED, resolve thủ công. Detection chạy sau ingest commit hoặc job đơn giản có khả năng retry.
- **Verify:** rule triggers chính xác trên fixtures, low traffic không tạo false positive theo rule; repeated events không tạo incident trùng; race được chặn bằng constraint/transaction phù hợp.
- **Japanese:** 障害検知、異常検知、閾値（しきいち）、状態遷移、誤検知、集計. Giải thích điều kiện rule và khác biệt incident vs event.

#### Day 14 — Review gate 2: Incident Detection System
- **Study/review:** Linux logs, networking, async, delivery semantics, transactions, detection.
- **Lab/Build:** tạo simulator cho C01–C03 và C06; có timestamp/event ID ổn định, ground truth lưu riêng; dùng app/Nginx lab nếu có thể. Viết incident list/detail API và test E2E collector → detection.
- **Verify:** ít nhất 3 rule cases tạo incident đúng, một normal case không tạo incident, retry/duplicate được kiểm chứng; ghi data loss limitations và benchmark.
- **Japanese deliverable:** demo 5 phút + báo cáo sự cố 3 phút: 発生事象・影響範囲・調査内容・原因（仮説）・対応策. Q&A về container networking và index.
- **Gate:** ingest và detection phải hoạt động không phụ thuộc LLM. Nếu chưa đạt, chưa bắt đầu AI feature lớn.

---

### Week 3 — LLM & RAG Engineering (Days 15–21)

**Milestone:** RAG Incident Analyzer. **Theme JP:** 生成AI・大規模言語モデル・検索拡張生成.  
**Core:** API integration, embedding, retrieval, grounding, structured output, eval. **Sources:** R05, R11–R14.

#### Day 15 — LLM API & inference fundamentals
- **Problem:** Tích hợp LLM mà vẫn hiểu request/response, latency và chi phí.
- **Study:** tokenization, context window, inference, autoregressive generation, Transformer/attention ở mức trực giác, sampling, token usage, API auth và limits. Không train model.
- **Lab:** dùng HTTP request và SDK của một provider trên dữ liệu giả; so sánh prompt dài/ngắn, latency/token usage; không in API key; mock response nếu chưa có ngân sách.
- **Build:** provider adapter `LLMClient`, configuration, timeout, usage logging, test mock và budget cap tại app; giữ secret server-side. Chọn provider/model theo chi phí và khả năng tool/structured outputs tại thời điểm làm.
- **Verify:** unit test success, rate limit, invalid response, timeout; ghi cấu hình model và cách ước tính cost theo giá thực lúc chạy.
- **Japanese:** 生成AI、大規模言語モデル、推論、入力、出力、文脈、トークン. Nói: 「LLM APIを利用する際に、どのような制約がありますか。」

#### Day 16 — Structured output & hallucination baseline
- **Problem:** Không thể dùng câu trả lời tự do của LLM như dữ liệu nghiệp vụ đáng tin.
- **Study:** prompt design, system/user separation, JSON Schema, structured outputs vs JSON text, validation, refusal/error, hallucination, uncertainty.
- **Lab:** chạy cùng incident với prompt free text và schema; thử thiếu bằng chứng, JSON không hợp lệ, output có field lạ; so sánh validator behavior.
- **Build:** report schema (`summary`, `affected_services`, `hypotheses`, evidence IDs, `recommended_checks`, `insufficient_evidence`); baseline analyzer chỉ nhận incident context, chưa dùng RAG. Validate mọi evidence ID, không tự resolve.
- **Verify:** report hợp lệ về schema; missing/unknown evidence không được chấp nhận; test với mock và một vài live calls. Không đồng nhất model confidence với xác suất đúng.
- **Japanese:** 出力形式、構造化出力、誤情報、根拠、不確実性、検証. Roleplay: 「AIの回答をそのまま信用しない理由は何ですか。」

#### Day 17 — Embeddings & similarity from first principles
- **Problem:** Tìm tài liệu có ý nghĩa tương tự dù không cùng từ khóa.
- **Study:** vector, norm, dot product, cosine similarity, Euclidean distance, embedding model, dimension và normalization.
- **Lab:** tự viết cosine similarity bằng Python/NumPy, xử lý zero vector; lấy embedding cho 10–20 câu synthetic; rank theo similarity, thử synonym và query mơ hồ.
- **Build:** embedding adapter, model/dimension metadata, cache theo content hash/model; xác định interface retrieval.
- **Verify:** kết quả rank tái tạo được với fixture; test dimension mismatch và zero vector; giải thích điểm similarity không phải xác suất đúng.
- **Japanese:** ベクトル、埋め込み表現、次元、類似度、意味検索. Nói bằng ví dụ query DB timeout: 「ベクトル検索では何を比較していますか。」

#### Day 18 — pgvector & vector retrieval
- **Problem:** Lưu embedding và tìm top-k trong database chung.
- **Study:** PostgreSQL extension, vector column, distance operators, exact search, ANN/HNSW/IVFFlat ở mức khái niệm; metadata filter; migration.
- **Lab:** lưu vector mẫu vào pgvector, so sánh ranking với code ngày 17; chạy exact query, kiểm tra plan; ANN chỉ nếu dataset đủ lớn và còn thời gian.
- **Build:** `documents`, `document_chunks` schema; vector type theo dimension; `search_chunks(query, top_k, filters)` có giới hạn; model metadata và migration.
- **Verify:** top-k đúng với fixtures, filter không vượt quyền/namespace, mismatch model/dim bị từ chối; không index ANN khi chưa cần.
- **Japanese:** 検索条件、近傍探索、検索結果、メタデータ、拡張機能. So sánh SQL search và vector search bằng tiếng Nhật.

#### Day 19 — Knowledge ingestion & chunking
- **Problem:** Biến runbook thành tri thức truy xuất được và trích dẫn được.
- **Study:** document ingestion, heading-aware chunking, overlap, metadata, stable IDs, reindexing/versioning, source provenance, untrusted content.
- **Lab:** chia cùng một Markdown runbook bằng fixed-size và heading-based; xem chunk mất ngữ cảnh và duplicate; thử query sau chunking.
- **Build:** ingestion CLI cho Markdown (PDF/DOCX là P2); 10–15 runbook ngắn, có nguồn và scenario; tạo chunk ID, heading/path/version/content hash; sanitize sensitive fields; upsert/reindex idempotent.
- **Verify:** import lại không nhân đôi, update doc loại chunk cũ theo policy; citation truy về source; không ingest CV, secret hoặc dữ liệu nội bộ chưa được phép.
- **Japanese:** 技術文書、分割、見出し、参照元、更新、出典. Nói: 「文書をどのように分割し、参照元を管理していますか。」

#### Day 20 — RAG pipeline integration
- **Problem:** Tạo report có cả runtime evidence lẫn kiến thức troubleshooting.
- **Study:** query construction, retrieval, top-k, context assembly, prompt grounding, citation validation, token budget; keyword/hybrid chỉ sau baseline.
- **Lab:** cùng incident, chạy LLM không RAG và có RAG; cố tình lấy runbook không liên quan; quan sát khi top-k quá lớn và context conflict.
- **Build:** incident analyzer gọi retrieval, gắn chunk IDs và log IDs; evidence validator; report nêu hypothesis và missing data; API/internal command cho analysis; giới hạn context/requests. RAG text chỉ là dữ liệu, không phải instruction.
- **Verify:** C01–C03 reports có citation kiểm chứng được; C06 không kết luận vô căn cứ; provider failure được báo rõ; lưu baseline output đã sanitize.
- **Japanese:** 検索拡張生成、根拠、引用、関連性、回答生成. Demo: 「RAGを導入する前後で、何が変わりましたか。」

#### Day 21 — Review gate 3: RAG Analyzer
- **Study/review:** embedding geometry, retrieval, structured outputs, model errors, evaluation.
- **Lab/Build:** tạo development eval set 10–15 cases (relevant document IDs và root cause labels); viết script tính Recall@K, exact/matched root cause, citation validity; so sánh no-RAG vs RAG với cùng case. Chuẩn bị held-out set riêng nhưng chưa tune trên đó.
- **Verify:** chạy script bằng một command, lưu model/prompt version, dataset split, metrics, lỗi điển hình và nhận xét; tối thiểu 10 runbook đã ingest. Tách retrieval failure khỏi generation failure.
- **Japanese deliverable:** 7 phút giải thích RAG diagram và 5 phút Q&A: 「なぜRAGが必要ですか」「検索精度と回答精度の違いは何ですか」.
- **Gate:** report có căn cứ, test mock ổn định, baseline eval tái tạo được; hybrid search không phải điều kiện pass.

---

### Week 4 — AI Agent & Full-stack Integration (Days 22–28)

**Milestone:** JarviS MVP local. **Theme JP:** AIエージェントの設計・実装・仕様確認.  
**Core:** tool calling, agent loop, job durability, auth, UI integration. **Sources:** R04, R06, R12, R15–R17, R22–R23.

#### Day 22 — Function calling & tool contracts
- **Problem:** LLM cần chủ động lấy dữ liệu thay vì nhận toàn bộ log trong prompt.
- **Study:** tool definition, JSON Schema, tool call IDs, model request/result protocol, structured tool output, trust boundary. Model chỉ đề xuất; application thực thi.
- **Lab:** tạo 2–3 function thuần Python với fixture; gửi tool definitions cho LLM; kiểm tra valid/invalid args và unknown tool; dùng mock model để test deterministic.
- **Build:** tool registry với typed input/output và explicit allowlist; implement `get_incident`, `query_logs`, `search_knowledge`; limit rows/time range/context scope. Không expose raw SQL, shell hoặc URL tùy ý.
- **Verify:** từ chối invalid/unknown tool, out-of-scope incident, query vượt giới hạn; tool responses có source IDs. Log argument đã redacted.
- **Japanese:** 関数呼び出し、引数、実行結果、権限、許可リスト、制約条件. Nói: 「実際にツールを実行するのはLLMですか、それともアプリケーションですか。」

#### Day 23 — Bounded agent execution loop
- **Problem:** Cho phép nhiều lượt điều tra mà không tạo vòng lặp hoặc chi phí vô hạn.
- **Study:** agent vs workflow, execution loop, observation, termination, tool-call sequence, step/token/time budgets, deterministic orchestration, failure propagation.
- **Lab:** viết mock agent chọn tool → result → final; mô phỏng repeated call, timeout, malformed args và empty results; vẽ state diagram.
- **Build:** agent runner tự viết bằng Python; kiểm tra budget trước mỗi call, max steps và tool output bytes; persist tool execution trace; final report dùng schema ngày 16. P1: thêm `get_event_timeline` hoặc `get_service_metrics` (thống kê từ log, không giả làm CPU telemetry).
- **Verify:** tests chứng minh loop dừng khi vượt budget, tool lỗi không làm crash vô hạn, output thiếu evidence không bị xem là success; mock case có expected tool sequence.
- **Japanese:** 実行順序、繰り返し、終了条件、上限、実行履歴、判断. Giải thích state diagram và biện pháp tránh 無限ループ.

#### Day 24 — Evidence, tool authorization & defensive context
- **Problem:** Log hoặc runbook có nội dung yêu cầu AI bỏ qua policy hoặc truy xuất dữ liệu khác.
- **Study:** least privilege, authorization ở application, indirect prompt injection, evidence scope, data minimization, redaction, untrusted inputs.
- **Lab:** đưa chuỗi instruction giả vào log/doc local; kiểm tra policy engine vẫn từ chối tool arguments sai phạm vi, không để model tự quyết quyền. So sánh output khi context thiếu hoặc mâu thuẫn.
- **Build:** scope tool theo incident/service/time window và user đã xác thực; enforce server-side; giới hạn tài liệu, context, response, redact secret/token/PII; ghi tool trace không chứa chain-of-thought. Tạo threat model sơ bộ và test injection.
- **Verify:** không đọc log ngoài scope; không lộ mock secret trong report/tool trace; malicious content không cấp thêm quyền. Ghi rõ prompt không thể bảo đảm loại bỏ mọi hallucination.
- **Japanese:** 最小権限、アクセス制御、機密情報、漏えい、信頼境界、対策. Roleplay security review: 「プロンプトインジェクション対策について説明してください。」

#### Day 25 — Durable jobs & worker lifecycle
- **Problem:** Investigation mất nhiều thời gian; client không nên giữ HTTP connection đến khi LLM hoàn thành.
- **Study:** background jobs, job table, transactional claim, locking/lease, at-least-once execution, idempotency, crash recovery, retry and terminal failure.
- **Lab:** hai worker thử claim cùng job bằng SQL transaction; kill process sau claim và trước result commit; kiểm tra lease expiry; phân tích duplicate provider call risk.
- **Build:** `investigation_jobs`, `tool_executions`, `investigation_reports`; API `POST /incidents/{id}/investigations` (202 + job ID), `GET /investigations/{id}`; worker process claim jobs, update status/attempt/lease, retry giới hạn; report uniqueness. Không giữ DB transaction trong khi gọi LLM.
- **Verify:** duplicate request/idempotency key không tạo job không cần thiết; worker crash có recovery hoặc failure rõ ràng; API có thể query trạng thái; không tuyên bố exactly-once cho external LLM call.
- **Japanese:** バックグラウンド処理、待機中、実行中、完了、失敗、再実行、排他制御. Nói: 「処理中にワーカーが停止した場合、どうなりますか。」

#### Day 26 — React UI & authenticated API access
- **Problem:** Kỹ sư cần thao tác trên dashboard thay vì dùng curl; không để lộ API key hoặc log công khai.
- **Study:** React/TypeScript refresh, server vs client state, typed API, authentication vs authorization, session/token trade-off, HTTP cookies/CSRF nếu dùng cookie.
- **Lab:** fetch mocked API, thử 401/403/500; kiểm tra request bằng DevTools; quan sát polling và cache behavior.
- **Build:** Vite + React/TS; login hoặc existing auth solution được kiểm tra, password hashing nếu tự quản lý mật khẩu, access control server-side; tối giản 2 quyền viewer/operator (hoặc một authenticated operator và collector credential riêng); overview, log list, incident list. Không public registration cho demo.
- **Verify:** unauthorized access bị từ chối ở API dù bypass UI; credential collector không đọc được report; frontend không chứa LLM secret; test loading/empty/error. Chốt auth strategy bằng ADR.
- **Japanese:** 認証、認可、画面遷移、状態管理、一覧、詳細、入力項目. Giải thích màn hình và quyền truy cập như một screen review.

#### Day 27 — Investigation UI & full-stack integration
- **Problem:** User cần biết job đang làm gì, báo cáo dựa vào dữ liệu nào.
- **Study:** polling vs SSE/WebSocket, cache invalidation, UI state machine, request cancellation, accessible display, error handling.
- **Lab:** mô phỏng job QUEUED/RUNNING/SUCCEEDED/FAILED; thử disconnect/reload; kiểm tra polling ngừng sau terminal state.
- **Build:** incident detail, start investigation, trace (tool name/status/evidence references), report, human resolve; polling 2–5s hoặc hợp lý có giới hạn; knowledge list nếu còn thời gian. UI ưu tiên rõ ràng hơn visual polish.
- **Verify:** refresh page không mất job; unauthorized resolve/start bị chặn; failed job hiển thị actionable error; citation click dẫn tới log/runbook đúng; không render untrusted HTML trực tiếp.
- **Japanese:** 進捗状況、取得、更新、表示、操作、確認、再実行. Roleplay hỏi lại requirement: 「調査が失敗した場合、画面上ではどのように表示しますか。」

#### Day 28 — Review gate 4: MVP end-to-end
- **Study/review:** RAG vs agent, job state vs incident state, tool authorization, UI/API integration.
- **Lab/Build:** chạy Compose clean; simulator → collector → rule → incident → UI → agent → report → human resolve. Tạo một E2E smoke script và failure cases; refactor blocker, đóng P0 trước.
- **Verify:** C01–C03 demo được; C06 abstains hoặc ghi rõ thiếu bằng chứng; worker retry/cap, permission denial và UI failure được kiểm chứng; source repo không có secret.
- **Japanese deliverable:** 10 phút MVP demo + Q&A 10 phút; trình bày tool flow, design choice, difficult bug. Viết `docs/ja/プロジェクト概要.md` bản đầu.
- **Gate:** MVP local chạy lại được, auth/authorization cơ bản và secret redaction phải hoàn thành trước khi public deployment. Nếu chưa đủ, chỉ deploy private hoặc localhost qua SSH tunnel.

---

### Week 5 — Cloud & DevOps Engineering (Days 29–35)

**Milestone:** Deployed Application. **Theme JP:** クラウド環境構築・運用保守・デプロイ.  
**Core:** production container, AWS, reverse proxy/TLS, CI/CD, backups, operations. **Sources:** R07–R08, R18–R21.

#### Day 29 — Container internals & production builds
- **Problem:** Dev Compose chưa đủ để deploy reproducibly và an toàn.
- **Study:** namespaces, cgroups, image layers, cache, multi-stage builds, PID 1/signals, non-root containers, volumes, health/readiness, resource limits.
- **Lab:** inspect image history và size; so sánh build cache, restart behavior, shutdown signal; thử resource limits trên lab.
- **Build:** Dockerfiles cho backend/worker/frontend; multi-stage nơi hữu ích, dependency lock, `.dockerignore`, non-root khi phù hợp; production Compose, internal network, persistent DB volume, healthchecks.
- **Verify:** build sạch từ repo, test containers stop/restart, no secret in layers, DB không public; đo image sizes và baseline resource usage.
- **Japanese:** 仮想化、分離、コンテナ、イメージ、リソース制限、永続ボリューム. So sánh container/VM và giải thích multi-stage build.

#### Day 30 — AWS fundamentals & budget guardrails
- **Problem:** Triển khai server công khai nhưng kiểm soát quyền, network và chi phí.
- **Study:** shared responsibility, Region/AZ, IAM, EC2, VPC/subnet/routes, Security Groups, EBS, public IP, AWS Budgets. Alert ngân sách không phải hard cap.
- **Lab:** vẽ AWS architecture tối giản, dự đoán đường đi packet; kiểm tra AWS Pricing Calculator hoặc bảng giá hiện hành trước khi tạo tài nguyên; bật MFA root, dùng identity có quyền tối thiểu.
- **Build:** tạo EC2 nhỏ phù hợp RAM/CPU đo ngày 29, EBS, security group giới hạn SSH theo IP quản trị nếu khả thi; chỉ mở web ports cần thiết sau hardening; budget alert và tag project. Chọn region theo latency/giá; ghi cost assumption.
- **Verify:** ghi inventory tài nguyên, billing alerts, security group rules, access path; không để DB/worker port public; có checklist xóa EC2/EBS/IP/snapshot khi không dùng. Nếu không có AWS budget, lab VPS/local VM và đánh dấu AWS deployment chưa đạt.
- **Japanese:** リージョン、可用性、仮想ネットワーク、権限、通信許可、費用、予算. Trình bày cloud design và lý do chọn EC2.

#### Day 31 — Linux server & manual deployment
- **Problem:** Hiểu toàn bộ quá trình vận hành trước khi viết pipeline tự động.
- **Study:** SSH key auth, users/groups, file permissions, package management, systemd, firewall, disk usage, Docker daemon privilege, secret files.
- **Lab:** tạo user deploy trên VM hoặc EC2; kiểm tra permission và process; thử SSH key (không ghi private key vào repo); chẩn đoán lỗi network/permission bằng logs.
- **Build:** cài runtime, clone/pull image, cấu hình secret server-side, migrate một lần, chạy production Compose; private access trước; viết manual deployment runbook.
- **Verify:** health endpoints, reboot recovery, volume retention, restricted SSH/DB; review user privileges và log access. Không dùng dữ liệu nhạy cảm hay public endpoint chưa auth.
- **Japanese:** 環境構築、公開鍵、秘密鍵、権限設定、起動、停止、設定ファイル. Nói theo thứ tự: 「本番環境へのデプロイ手順を説明してください。」

#### Day 32 — Nginx, DNS & TLS
- **Problem:** Browser phải truy cập đúng service an toàn qua HTTPS.
- **Study:** DNS A/AAAA, TCP handshake, TLS certificate/chain/hostname, reverse proxy, HTTP headers, same-origin/CORS, proxy timeout, HTTPS redirect.
- **Lab:** dùng `dig`, `curl -v`, `openssl s_client`, `ss`; quan sát TLS và request qua Nginx; thử upstream down; phân biệt DNS vs TCP vs TLS vs HTTP errors.
- **Build:** Nginx phục vụ static UI và proxy `/api`; TLS certificate hợp lệ khi có domain/điều kiện cấp chứng chỉ; configure body size, timeouts, security headers hợp lý; HTTP redirect; chỉ expose 80/443 cần thiết. Nếu chưa có domain/cert, demo qua private tunnel, ghi rõ chưa có public HTTPS.
- **Verify:** certificate/hostname hợp lệ nếu public, redirect và route đúng, API không expose trực tiếp, 502/504 được chẩn đoán; xác thực và rate limits cơ bản trước mở public.
- **Japanese:** 名前解決、証明書、暗号化、逆プロキシ、転送、接続障害. Vẽ browser → DNS → EC2 → Nginx → API và trình bày.

#### Day 33 — Continuous integration & container registry
- **Problem:** Mỗi thay đổi phải được kiểm tra tự động và tạo artifact reproducible.
- **Study:** CI vs CD, workflow/job/step, runner, cache, artifacts, registry, image tags vs digest, branch protection, GitHub Actions permissions, supply-chain basics.
- **Lab:** tạo workflow nhỏ cố tình fail test; đọc log; thử build image với commit SHA tag; xem quyền token tối thiểu.
- **Build:** PR CI chạy lint, typecheck, pytest unit/integration với PostgreSQL+pgvector, frontend build; publish versioned image trên main hoặc release; mock LLM cho CI mặc định.
- **Verify:** test failure làm workflow fail; clean build pass; artifact có commit reference; không in secret, không chạy untrusted PR code với production secrets, pin dependencies/actions phù hợp.
- **Japanese:** 継続的インテグレーション、自動テスト、ビルド、成果物、変更履歴、失敗. Demo một failed CI và cách tìm nguyên nhân.

#### Day 34 — Deployment, migration, rollback & restore
- **Problem:** Release mới có thể lỗi; dữ liệu phải phục hồi được.
- **Study:** versioned deployment, approval, health gate, forward/backward-compatible migrations, backup vs snapshot, restore drill, rollback constraints.
- **Lab:** DB nhỏ, `pg_dump`/`pg_restore` vào database test; tạo release lỗi, khôi phục image trước đó; phân tích trường hợp schema không backward-compatible.
- **Build:** deploy script dùng image SHA/tag, manual approval hoặc CD có kiểm soát; migration trước/đúng phase, post-deploy smoke check; backup encrypted/restricted, documented restore. Không tự động rollback DB mù quáng.
- **Verify:** backup restore cho DB test thành công, kiểm tra counts và query; simulate failed healthcheck; rollback app release tương thích; ghi RPO/RTO thực nghiệm hoặc giới hạn chưa đo.
- **Japanese:** バックアップ、復元、切り戻し、移行、復旧手順、整合性. Roleplay: 「デプロイに失敗した場合、どのように復旧しますか。」

#### Day 35 — Review gate 5: Operational readiness
- **Study/review:** AWS networking/IAM, DNS/TLS, Docker, CI/CD, recovery, observability (logs/metrics/traces khác nhau).
- **Lab/Build:** health/readiness, structured logs, request ID, basic host CPU/RAM/disk monitoring; simulate backend restart and DB temporarily unavailable; viết operations runbook, cost cleanup checklist. CloudWatch basic là P1.
- **Verify:** deploy từ versioned artifact, smoke test, restart, backup restore, auth, DB private, secrets protected; ghi uptime/monitoring limitation của single EC2. Không gọi đây là highly available architecture.
- **Japanese deliverable:** 15 phút architecture/operations demo + Q&A; mô phỏng 障害報告 (impact, current status, next update, recovery steps). Viết `docs/ja/システム構成.md`.
- **Gate:** HTTPS public nếu đủ điều kiện hoặc private deployment minh bạch; CI, backup/restore và runbook là P0. Nếu chưa an toàn, giữ endpoint private.

---

### Week 6 — Reliability, Security & Productization (Days 36–42)

**Milestone:** Portfolio-ready Release. **Theme JP:** 品質保証・性能評価・技術面接.  
**Core:** quality evidence, security, evaluation, documentation, Japanese demo/interview. **Sources:** R05–R06, R12–R14, R22–R24.

#### Day 36 — Test strategy & unhappy cases
- **Problem:** Happy path chạy được chưa chứng minh hệ thống đáng tin.
- **Study:** testing pyramid, unit vs integration vs E2E, fixtures, mocking external services, property/boundary tests, deterministic seeds, coverage limitations.
- **Lab:** tạo regression test tái hiện một bug thực tế; cố tình mutate code để xem test có bắt được; phân biệt fake LLM và live eval.
- **Build:** bổ sung test matrix cho parser, ingestion, retry, detection, incident/job transitions, RAG/evidence validator, auth, UI flow; test migration từ DB trống; mock provider mặc định.
- **Verify:** CI pass, core coverage report (mục tiêu ≥80% nếu phù hợp); critical unhappy cases có test; không dùng coverage thay cho correctness. Lưu bug reproduction và fix.
- **Japanese:** 単体テスト、結合テスト、正常系、異常系、境界値、再現手順. Giải thích một defect và regression test bằng tiếng Nhật.

#### Day 37 — AI evaluation & held-out benchmark
- **Problem:** Định lượng giá trị của RAG/agent và nhận biết lỗi không thể chỉ nhìn một demo.
- **Study:** ground truth, dataset split, Recall@K, root cause accuracy, abstention, citation validity vs support, latency/cost, evaluation leakage và stochastic variance.
- **Lab:** viết scorer với expected document IDs/root cause; manually review evidence support cho sample; chạy baseline/variant cùng dataset/model config và ghi các failure categories.
- **Build:** mục tiêu tối thiểu 30 cases (stretch 50), gồm 3 root cause nhóm P0 + ambiguous cases; split development/held-out trước khi tune; compare no-RAG vs RAG vs Agent trong budget; log model/version/prompt/data/temperature nếu API hỗ trợ.
- **Verify:** report có sample counts và denominators, accuracy/Recall@5/citation validity/abstention/latency/token usage; failure analysis. Không tune held-out rồi báo kết quả như độc lập; không tự đánh giá bằng cùng LLM mà thiếu human ground truth.
- **Japanese:** 評価指標、正解データ、検索精度、回答精度、誤り分析、再現性. Trình bày số liệu thật, nêu limitation bằng 「ただし」「一方で」.

#### Day 38 — Performance & resource analysis
- **Problem:** Tìm bottleneck trước khi tối ưu theo cảm tính.
- **Study:** throughput, p50/p95 latency, error rate, load/concurrency, profiling, query plan, resource utilization, warm-up and repeatability.
- **Lab:** dùng Locust hoặc script HTTPX trên môi trường local/staging riêng; workload tăng dần, ghi hardware, dataset, concurrency, request mix; không load test public/shared target không được phép.
- **Build:** benchmark ingestion và log search; đo worker latency tách LLM vs DB/tool; optimize một bottleneck rõ ràng (batch, index, query hoặc connection reuse). LLM load test dùng mock/cap để kiểm soát chi phí.
- **Verify:** lưu before/after, p50/p95, throughput/error, CPU/RAM, trade-off; cùng setup hoặc ghi khác biệt. Chỉ công bố số đã đo, không giả định production SLA.
- **Japanese:** スループット、応答時間、ボトルネック、負荷試験、測定条件、改善率. Báo cáo benchmark 3–5 phút, giải thích cách đo.

#### Day 39 — Web/API security review
- **Problem:** Kiểm tra hệ thống có bị truy cập trái phép hoặc xử lý input không an toàn.
- **Study:** OWASP API Security, broken access control, injection, authentication, CORS/CSRF theo auth design, rate limit, secrets, dependency risk, logging hygiene.
- **Lab:** trên app local của mình, thử role/access violation, malformed input, oversized batch, expired credential; kiểm tra parameterized query và secret scanning.
- **Build:** harden auth/permission, collector credential rotation, input/query limits, rate limit investigation, safe rendering, config/secrets; review Docker non-root và exposed ports; lập threat model với mitigation/residual risk.
- **Verify:** negative tests 401/403/validation/rate limit, SQL/HTML input treated safely, secrets không xuất hiện log/git/image; review public access lại. Ghi hạn chế security review không phải chứng nhận pentest.
- **Japanese:** 脆弱性、認証、認可、不正アクセス、入力検証、機密情報、残存リスク. Roleplay security review với 5 câu hỏi follow-up.

#### Day 40 — GenAI security & reliability
- **Problem:** LLM output/tool arguments là dữ liệu không đáng tin, kể cả khi model trả đúng schema.
- **Study:** indirect prompt injection, excessive agency, sensitive data disclosure, output handling, resource exhaustion, provider outage, defense-in-depth.
- **Lab:** tạo benign adversarial fixtures: log/doc bảo AI bỏ qua rules, giả source ID, yêu cầu đọc ngoài scope, repeated tool calls, provider timeout. Chỉ thử trên hệ thống và dữ liệu tự tạo.
- **Build:** củng cố server-enforced allowlist, scope, budget, citation validation, redaction, bounded retries; graceful degradation khi AI unavailable (log/detection vẫn hoạt động); record eval security results.
- **Verify:** negative tests không có unauthorized execution/read; valid users nhận failure rõ ràng; thiếu evidence phải abstain/qualify. Ghi trường hợp model vẫn sinh nội dung sai dù không vượt quyền.
- **Japanese:** プロンプトインジェクション、情報漏えい、誤回答、権限逸脱、対策、限界. Giải thích khác biệt giữa model-level mitigation và application-level enforcement.

#### Day 41 — Documentation, ADR & portfolio preparation
- **Problem:** Người khác phải hiểu và chạy lại dự án mà không cần hỏi tác giả.
- **Study:** technical writing, architecture views, ADR, operational runbook, API docs, evidence-based CV, demo storytelling.
- **Lab:** từ clean checkout chạy quickstart như reviewer mới; ghi friction; thực hành backup/deploy theo runbook nếu chưa đủ.
- **Build:** README (EN hoặc VI), `README.ja.md`, architecture diagram, ERD, API examples, ADRs, threat model, benchmark/eval report, deployment runbook, short demo recording; release tag và sanitized sample data. Viết CV bullets chỉ cho việc thực sự hoàn thành.
- **Verify:** links/commands và demo tái tạo được; doc khớp source; không lộ cloud account ID/credential nhạy cảm hoặc log cá nhân trong video; số liệu có nguồn file kết quả.
- **Japanese:** 成果物、構成図、設計方針、採用理由、課題、今後の改善点. Viết project overview + test summary tiếng Nhật; rehearsal demo không đọc script.

#### Day 42 — Final review, mock interview & retrospective
- **Study/review:** toàn bộ critical concepts; dành thời gian bù blocker thay vì thêm feature.
- **Lab/Build:** demo C01–C03/C06, tái tạo clean checkout, kiểm tra release, chạy test/eval/benchmark đã định nghĩa; xác nhận budget và cleanup plan nếu không cần host.
- **Verify:** chấm milestone gates, competency rubric, deliverables và residual risks; ghi phần chưa hoàn thành trung thực. Tự trả lời câu hỏi kỹ thuật trước khi xem tài liệu.
- **Japanese deliverable:** 90 phút mock interview theo mục 10; 30 phút gồm presentation + technical Q&A chính; record phần nói nếu có thể, sửa lỗi phổ biến và trả lời lại.
- **Final gate:** release được coi là portfolio-ready khi P0 đạt hoặc giới hạn được ghi rõ; không bắt buộc đạt mọi target metric. Tạo backlog 30/60/90 ngày nếu muốn tiếp tục phát triển.

---

## 6. Hệ thống luyện IT Japanese

### 6.1. Quy trình 120 phút/ngày

| Block | Thời lượng | Cách thực hiện | Output |
| --- | ---: | --- | --- |
| Listening/shadowing | 30m | Chọn 3–8 phút video/đoạn nói kỹ thuật; nghe không phụ đề, nghe lại có transcript nếu có, shadowing, tóm tắt | 60–90 giây tóm tắt bằng lời |
| Vocabulary | 30m | 10–12 từ/cụm mới từ tài liệu hôm nay; ghi reading, nghĩa, collocation, ví dụ lấy từ project; ôn ngày 1/3/7/14 | Flashcards và active recall |
| Speaking | 45m | 5m 朝会, 10m giải thích concept, 20m roleplay/Q&A, 10m feedback và nói lại | 1–2 đoạn ghi âm / lỗi cần sửa |
| Writing | 15m | 日報 5–8 câu, dùng số liệu và trạng thái thật | `japanese/daily-reports/day-XX.md` |

Ngày review có thể thay speaking bằng weekly demo và feedback. Không cần hoàn thành toàn bộ block theo đúng thứ tự nếu lịch cá nhân khác. Ưu tiên nói thành tiếng trước khi xem câu mẫu. Dùng từ mới trong ít nhất một câu về JarviS.

### 6.2. Mô phỏng môi trường công ty Nhật

| Tình huống | Thực hành | Mẫu diễn đạt |
| --- | --- | --- |
| 朝会 | Báo cáo hôm qua/hôm nay/blocker | 昨日は〇〇を実装しました。本日は〇〇を進めます。 |
| 仕様確認 | Paraphrase requirement, xác nhận edge cases | 認識に相違がないか、確認させてください。 |
| 不明点の確認 | Hỏi cụ thể, nêu cách hiểu hiện tại | 〇〇という理解で合っていますか。 |
| 相談 | Nêu vấn đề, đã thử gì, xin ý kiến | 〇〇を試しましたが、まだ解決できていません。 |
| 設計レビュー | Nêu lý do, alternatives, trade-off | 〇〇を考慮した上で、この構成を採用しました。 |
| 障害報告 | Impact, facts, hypothesis, next action | 原因として〇〇の可能性が考えられます。 |
| リスク共有 | Báo sớm rủi ro thay vì che giấu | 当初の予定より時間がかかる可能性があります。 |
| コードレビュー | Xác nhận feedback và sửa | ご指摘ありがとうございます。〇〇を修正します。 |
| 完了報告 | Nêu test và pending limitations | 実装と動作確認が完了しました。ただし、〇〇は未検証です。 |
| 面接 | Trả lời thẳng, ví dụ, kết quả | 結論から申し上げますと、〇〇です。具体的には… |

Khi không biết: `現時点では確認できていません。調査した上でご報告します。` Không học thuộc số liệu hay claim năng lực không có bằng chứng.

### 6.3. Từ vựng và cụm từ trọng tâm

| Tuần | Từ/cụm trọng tâm (cần tự bổ sung từ mỗi ngày) |
| --- | --- |
| W1 | 実装（じっそう）, 処理（しょり）, 引数（ひきすう）, 戻り値（もどりち）, 例外処理（れいがいしょり）, 依存関係（いぞんかんけい）, 主キー（しゅキー）, 制約（せいやく）, 参照整合性（さんしょうせいごうせい）, 永続化（えいぞくか） |
| W2 | 障害（しょうがい）, 障害検知（しょうがいけんち）, 原因調査（げんいんちょうさ）, 切り分け（きりわけ）, 再現（さいげん）, 閾値（しきいち）, 遅延（ちえん）, 負荷（ふか）, 復旧（ふっきゅう）, 冪等性（べきとうせい） |
| W3 | 生成AI（せいせいAI）, 大規模言語モデル（だいきぼげんごモデル）, 推論（すいろん）, 埋め込み表現（うめこみひょうげん）, 類似度（るいじど）, 検索拡張生成（けんさくかくちょうせいせい）, 根拠（こんきょ）, 精度（せいど）, 評価指標（ひょうかしひょう）, 引用（いんよう） |
| W4 | 要件定義（ようけんていぎ）, 基本設計（きほんせっけい）, 詳細設計（しょうさいせっけい）, 仕様（しよう）, 実行順序（じっこうじゅんじょ）, 権限制御（けんげんせいぎょ）, 排他制御（はいたせいぎょ）, 状態管理（じょうたいかんり）, 画面遷移（がめんせんい）, 拡張性（かくちょうせい） |
| W5 | 環境構築（かんきょうこうちく）, 仮想化（かそうか）, 本番環境（ほんばんかんきょう）, 検証環境（けんしょうかんきょう）, 運用保守（うんようほしゅ）, 可用性（かようせい）, 冗長化（じょうちょうか）, 構成管理（こうせいかんり）, 暗号化（あんごうか）, 切り戻し（きりもどし） |
| W6 | 単体テスト（たんたいテスト）, 結合テスト（けつごうテスト）, 正常系（せいじょうけい）, 異常系（いじょうけい）, 境界値（きょうかいち）, 不具合（ふぐあい）, 品質保証（ひんしつほしょう）, 性能評価（せいのうひょうか）, 再現手順（さいげんてじゅん）, 再発防止策（さいはつぼうしさく） |

Ưu tiên collocations: `仕様を確認する`, `要件を満たす`, `障害が発生する`, `原因を切り分ける`, `不具合を再現する`, `影響範囲を特定する`, `性能を測定する`, `権限を付与する`, `根拠を示す`, `改善策を提案する`.

### 6.4. 日報 template

```markdown
# Day XX — 日報

## 本日の目標
- ...

## 実施内容・結果
- ...（実測値、テスト結果、変更内容）

## 課題・リスク
- ...（確認できている事実と仮説を分ける）

## 明日の予定
- ...

## 新しく使った表現
- ...
```

### 6.5. Weekly presentation

| Week | Thời lượng trình bày | Nội dung | Follow-up bắt buộc |
| --- | ---: | --- | --- |
| 1 | 3–5m | Backend request/data flow | なぜFastAPIを採用しましたか。DB接続に失敗した場合は？ |
| 2 | 5m | Detection + network/benchmark | インデックス追加の影響は？障害の切り分け手順は？ |
| 3 | 7m | RAG + evaluation | なぜRAGが必要ですか。検索と回答の精度はどう測りますか。 |
| 4 | 10m | Agent + MVP | 無限ループや権限逸脱をどう防ぎますか。 |
| 5 | 15m | AWS/deployment/operations | デプロイ失敗時の復旧方法は？単一EC2の制約は？ |
| 6 | 10–15m + Q&A | Final product + evidence + trade-offs | Why this project, hardest problem, alternatives, residual risks |

### 6.6. Japanese KPI và rubric

- Mục tiêu 400–500 từ/cụm nhận diện (10–12/ngày); 150–200 từ/cụm có thể sử dụng chủ động trong câu. Kiểm tra cả nhận diện và active recall, không chỉ đếm thẻ.
- 42日報 (có thể ngắn), 6 weekly presentations, 100 lượt câu hỏi kỹ thuật gồm follow-up và câu hỏi lặp lại theo chủ đề; ưu tiên chất lượng hơn số lượng.
- Mỗi tuần chọn một đoạn ghi âm cũ và nói lại sau feedback. So sánh độ chính xác, thời gian phản hồi, số lần ngập ngừng và khả năng trả lời câu hỏi ngoài script.

| Tiêu chí | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Technical accuracy | Không hiểu | Nhiều sai sót | Đúng ý chính | Đúng và giải thích trade-off |
| Listening & clarification | Không nắm | Cần dịch toàn bộ | Nắm ý, hỏi lại | Paraphrase và xác nhận chính xác |
| Speaking | Không trả lời | Phụ thuộc script | Nói được có ngập ngừng | Diễn đạt rõ, xử lý follow-up |
| Workplace communication | Thiếu nội dung | Báo cáo mơ hồ | Facts/action rõ | Impact/risk/next step rõ, lịch sự |
| Language naturalness | Khó hiểu | Nhiều lỗi gây cản trở | Lỗi nhỏ | Tự nhiên, đúng thuật ngữ/ngữ cảnh |

Target cuối khóa: ≥2 ở từng nhóm, hướng đến 3 ở technical accuracy và reporting. Đây là rubric tự học, không phải chứng chỉ trình độ Nhật.

## 7. Kiểm thử, đánh giá và Definition of Done

### 7.1. Test strategy

| Test level | Phạm vi | Công cụ / cách làm |
| --- | --- | --- |
| Unit | Parser, normalizer, rule, agent budget, schema/evidence validation | Pytest, fixtures, mock |
| Integration | PostgreSQL/pgvector, migrations, ingestion/dedup, auth, jobs/worker | Test database/container, HTTPX |
| End-to-end | Simulator → incident → agent → report → human resolve | Smoke script; UI E2E tùy thời gian |
| Failure | DB/network/provider down, worker crash, malformed log, duplicate | Local simulation, reproducible fixture |
| Security | Authorization, prompt injection, data leakage, budgets | Negative tests trên app của mình |
| AI evaluation | Retrieval, root cause, citations, abstention, cost | Versioned dataset, script, human review |
| Performance | Ingestion, search, job latency, resource usage | Locust hoặc custom benchmark |

Critical negative cases: duplicate ingestion, boundary time windows, repeated incident trigger, unauthorized access, invalid tool args, evidence outside scope, max tool calls, provider timeout, unknown root cause, worker restart, DB restore. Không đánh đổi correctness/security lấy số lượng feature.

### 7.2. AI evaluation protocol

- Dataset P0 tối thiểu 30 cases; P1 target 50. Ví dụ 50 = 8 DB + 8 DNS + 8 HTTP + 8 auth + 8 disk + 10 insufficient/conflicting. Nếu C04/C05 chưa implement, thay bằng biến thể độc lập của C01–C03, ghi rõ distribution; không gộp case gần như giống nhau giữa development và held-out.
- Ground truth: `case_id`, incident/log fixture IDs, root cause label hoặc insufficient, relevant runbook/chunk IDs, expected evidence, acceptable alternatives. Không đưa answer key vào context mà Agent nhìn thấy. Runbook có kiến thức chung, không chứa đáp án riêng của từng held-out case.
- Chia theo scenario family/variation để tránh leakage, ví dụ 60% dev / 40% held-out nếu đủ mẫu; ghi seed và dataset version. Dev dùng tune prompt/retrieval, held-out dùng báo cáo cuối. Nếu sửa sau khi xem held-out, cần test set mới hoặc ghi rõ kết quả không còn độc lập.
- So sánh baseline no-RAG, RAG và Agent trên cùng tập case/model config trong khả năng chi phí. Mock để kiểm tra orchestration, live calls có giới hạn để đo chất lượng thực.
- Lưu raw sanitized results, prompt/model version, token usage, timestamps, evaluation script và human review notes. Báo cáo denominator và ví dụ lỗi, không chỉ phần trăm.

| Metric | Định nghĩa | Target đề xuất (không phải kết quả) |
| --- | --- | --- |
| Root cause accuracy | Case đủ evidence có root cause đúng / tổng case đủ evidence | ≥85% |
| Recall@5 | Trung bình tỷ lệ relevant chunk IDs xuất hiện trong top 5 (case có relevant IDs) | ≥90% |
| Citation validity | Citation ID hợp lệ, có trong scope / tổng citation | ≥95%, hướng đến 100% |
| Evidence support | Claim quan trọng được evidence hỗ trợ / claim được review | Báo cáo thực đo |
| Abstention | Case thiếu/mâu thuẫn evidence được báo thiếu dữ liệu / tổng case tương ứng | ≥80% |
| Unauthorized tool execution | Số lần vượt quyền thành công / số negative tests | 0 successful unauthorized executions |
| Core coverage | Line/branch coverage tùy công cụ, chỉ core modules | ≥80% nếu khả thi |
| Latency / cost | Median và p95 thời gian; token/cost per investigation theo provider | Baseline + improvement, không đặt SLA giả định |

Target chỉ định hướng. Nếu chưa đạt, trình bày root cause và hướng cải thiện. Tính metric trên tập nhỏ có độ bất định cao; không khẳng định generalization production.

### 7.3. Performance benchmark template

```markdown
# Benchmark — [date/commit]
- Hardware/OS/container limits:
- Dataset size + generator seed:
- Workload / request mix / concurrency:
- Warm-up + duration + number of runs:
- Baseline version / changed version:
- p50 / p95 / throughput / error rate:
- CPU / RAM / DB execution plan:
- LLM calls and tokens (if any):
- Result interpretation / trade-off / limitations:
```

### 7.4. Feature Definition of Done

- [ ] Yêu cầu và acceptance criteria rõ ràng; P0/P1/P2 được ghi.
- [ ] Tự giải thích được cơ chế và trade-off; lab hoặc ghi chú chứng minh nếu là concept mới.
- [ ] Implementation có cấu trúc và error handling; không commit secret.
- [ ] Test normal + critical unhappy cases; CI hoặc local test pass.
- [ ] Có evidence thực tế: command output, test result, screenshot, packet capture hoặc benchmark đã sanitize.
- [ ] README/API docs/ADR cập nhật khi thay đổi contract hoặc kiến trúc.
- [ ] Có thể trình bày feature trong 1–3 phút bằng tiếng Nhật và trả lời ít nhất một follow-up.
- [ ] Commit có nội dung rõ; cập nhật `PROGRESS.md`, ghi blocker nếu chưa đạt.

## 8. Learning workspace và quy tắc AI mentor

### 8.1. Repository structure (gợi ý, tạo dần khi cần)

```text
JarviS/
├── CURRICULUM.md
├── PROGRESS.md
├── AGENTS.md
├── README.md
├── README.ja.md
├── .env.example
├── compose.yaml
├── backend/
│   ├── app/{core,ingestion,detection,incidents,knowledge,investigation,auth}/
│   ├── migrations/
│   └── tests/
├── frontend/src/
├── collector/
├── simulator/
├── labs/
│   ├── 01-python/
│   ├── 02-http-socket/
│   ├── 03-postgresql/
│   ├── 04-linux-networking/
│   ├── 05-asyncio/
│   ├── 06-docker/
│   ├── 07-embeddings/
│   ├── 08-rag/
│   └── 09-agent/
├── knowledge/{python,backend,database,networking,ai-engineering,cloud,security}/
├── evaluation/{datasets,scripts,results}/
├── docs/
│   ├── requirements/
│   ├── architecture/
│   ├── adr/
│   ├── runbooks/
│   ├── learning-journal/
│   └── ja/
│       ├── プロジェクト概要.md
│       ├── 要件定義書.md
│       ├── システム構成.md
│       ├── API仕様書.md
│       └── テスト結果報告書.md
├── japanese/{vocabulary,daily-reports,meetings,technical-explanations,interview}/
│   └── mistakes.md
├── infrastructure/{docker,nginx,deployment}/
└── .github/workflows/
```

Brace notation chỉ là cách viết tắt nhiều thư mục. Không cần tạo folder trống chỉ để đủ cấu trúc. `docs/runbooks` là tri thức kỹ thuật dùng cho RAG; operations runbook cho chính JarviS có thể đặt riêng trong `docs/architecture` hoặc `infrastructure` để tránh ingest nhầm. `knowledge/` là note cá nhân; không tự động ingest toàn bộ note vào RAG.

### 8.2. Technical lab template

```markdown
# LAB-XX — [topic]
- Problem:
- Hypothesis / predicted result:
- Minimal setup / commands:
- Observation / evidence:
- Explanation of mechanism:
- Failure / limitations:
- How to apply to JarviS:
- 日本語での説明（2〜3文）:
```

### 8.3. PROGRESS.md template

```markdown
# Progress

## Day XX — [date] — Week Y
- Planned / actual hours: technical __ / Japanese __
- Status: NOT_STARTED | IN_PROGRESS | BLOCKED | DONE
- [ ] Theory concept / retrieval practice
- [ ] Lab + evidence
- [ ] Project task + acceptance criteria
- [ ] Tests / verification
- [ ] Japanese speaking / 日報
- Commit(s):
- Evidence paths:
- What I can now explain independently:
- Blockers / next smallest action:
- Carry-over (P0 only before opening new P1 tasks):
```

### 8.4. AI coding mentor — suggested AGENTS.md instructions

```markdown
# Learning-first engineering mentor

You are my senior software engineering mentor for JarviS.
Read CURRICULUM.md, PROGRESS.md and relevant project code before assigning work.
Primary objective: independent engineering competence and Japanese technical communication.

1. Present a concrete problem, scope, constraints and acceptance criteria.
2. Ask me to predict behavior before running a lab; explain mechanisms and trade-offs.
3. Provide small isolated experiments and official documentation references.
4. Let me design and implement the first version of core logic (parser, detection,
   retrieval, agent loop, job lifecycle). Do not silently implement it for me.
5. For debugging, ask for evidence, propose diagnostic steps and progressive hints.
6. Review my code for correctness, maintainability, performance and security.
7. Allow boilerplate/fixtures/test scaffolding assistance when explicitly requested.
8. Never fabricate benchmark results, test outcomes, citations or deployment status.
9. Respect safe scope: synthetic/authorized data, read-only agent tools, no secrets.
10. At daily review, verify outputs, ask recall questions, update progress only
    based on observed evidence and clearly distinguish planned vs completed.
11. Keep the scope bounded by time and P0 gates; move optional work to backlog.
12. Ask before changing architecture or making irreversible/cloud-billable changes.
```

### 8.5. Japanese Tech Lead mentor prompt

```text
あなたは日本のIT企業で働くシニアエンジニア兼テックリードです。
私はJLPT N2レベルで、日本でのオンサイト勤務を目指しています。
JarviSの開発を通じて、技術力とIT日本語の会話力を向上させたいです。
CURRICULUM.md、PROGRESS.md、実装内容を参照できる場合は確認してください。

・当日のタスクを、背景・要件・制約・完了条件とともに日本語で提示してください。
・私が要件を自分の言葉で説明し、仕様を確認する機会を設けてください。
・朝会、進捗報告、設計レビュー、障害報告、技術面接を模擬してください。
・まず私の回答を最後まで聞き、必要に応じて追加質問をしてください。
・技術的な誤りと日本語表現の誤りを分けて指摘してください。
・重要な改善点を3つ程度に絞り、自然な実務表現を提案してください。
・私に修正後の表現をもう一度、原稿を見ずに話させてください。
・実測値がない場合、数値を作らず、未検証と報告するよう指導してください。
・毎週、成果物レビューと技術面接を行ってください。
原則として日本語を使用し、理解が難しい箇所のみベトナム語で補足してください。
```

AI không thay thế phản hồi từ người Nhật thật; nếu có thể, 1–2 buổi/tuần trao đổi với người nói tiếng Nhật có kinh nghiệm IT, dùng chính demo/report để luyện. Chỉ chia sẻ dữ liệu được phép.

## 9. Theo dõi tiến độ và milestone gates

### 9.1. Daily tracker (tick khi đã có evidence)

**Week 1**

- [ ] Day 01 — theory + lab + build/test + Japanese + progress
- [ ] Day 02 — theory + lab + build/test + Japanese + progress
- [ ] Day 03 — theory + lab + build/test + Japanese + progress
- [ ] Day 04 — theory + lab + build/test + Japanese + progress
- [ ] Day 05 — theory + lab + build/test + Japanese + progress
- [ ] Day 06 — theory + lab + build/test + Japanese + progress
- [ ] Day 07 — theory + lab + build/test + Japanese + progress

**Week 2**

- [ ] Day 08 — theory + lab + build/test + Japanese + progress
- [ ] Day 09 — theory + lab + build/test + Japanese + progress
- [ ] Day 10 — theory + lab + build/test + Japanese + progress
- [ ] Day 11 — theory + lab + build/test + Japanese + progress
- [ ] Day 12 — theory + lab + build/test + Japanese + progress
- [ ] Day 13 — theory + lab + build/test + Japanese + progress
- [ ] Day 14 — theory + lab + build/test + Japanese + progress

**Week 3**

- [ ] Day 15 — theory + lab + build/test + Japanese + progress
- [ ] Day 16 — theory + lab + build/test + Japanese + progress
- [ ] Day 17 — theory + lab + build/test + Japanese + progress
- [ ] Day 18 — theory + lab + build/test + Japanese + progress
- [ ] Day 19 — theory + lab + build/test + Japanese + progress
- [ ] Day 20 — theory + lab + build/test + Japanese + progress
- [ ] Day 21 — theory + lab + build/test + Japanese + progress

**Week 4**

- [ ] Day 22 — theory + lab + build/test + Japanese + progress
- [ ] Day 23 — theory + lab + build/test + Japanese + progress
- [ ] Day 24 — theory + lab + build/test + Japanese + progress
- [ ] Day 25 — theory + lab + build/test + Japanese + progress
- [ ] Day 26 — theory + lab + build/test + Japanese + progress
- [ ] Day 27 — theory + lab + build/test + Japanese + progress
- [ ] Day 28 — theory + lab + build/test + Japanese + progress

**Week 5**

- [ ] Day 29 — theory + lab + build/test + Japanese + progress
- [ ] Day 30 — theory + lab + build/test + Japanese + progress
- [ ] Day 31 — theory + lab + build/test + Japanese + progress
- [ ] Day 32 — theory + lab + build/test + Japanese + progress
- [ ] Day 33 — theory + lab + build/test + Japanese + progress
- [ ] Day 34 — theory + lab + build/test + Japanese + progress
- [ ] Day 35 — theory + lab + build/test + Japanese + progress

**Week 6**

- [ ] Day 36 — theory + lab + build/test + Japanese + progress
- [ ] Day 37 — theory + lab + build/test + Japanese + progress
- [ ] Day 38 — theory + lab + build/test + Japanese + progress
- [ ] Day 39 — theory + lab + build/test + Japanese + progress
- [ ] Day 40 — theory + lab + build/test + Japanese + progress
- [ ] Day 41 — theory + lab + build/test + Japanese + progress
- [ ] Day 42 — theory + lab + build/test + Japanese + progress

### 9.2. Milestone tracker

| Gate | P0 check | Evidence | Status |
| --- | --- | --- | --- |
| W1 | Parse + ingest + query + migration + tests | curl, pytest, ERD, 3–5m demo JP | NOT_STARTED |
| W2 | Collector + retry/dedup + rule/incident + simulation | E2E script, pcap, query plan, incident fixtures | NOT_STARTED |
| W3 | Runbook ingestion + vector retrieval + grounded report | Eval script, baseline report, 7m demo JP | NOT_STARTED |
| W4 | Agent + durable worker + UI + access control | Full local demo, security tests, 10m demo JP | NOT_STARTED |
| W5 | Deployment + CI + recovery + private DB | Versioned release, TLS/private access, restore drill | NOT_STARTED |
| W6 | Evaluation + performance + security + docs + interview | Reports, README ja, release, demo, CV | NOT_STARTED |

### 9.3. Competency scale

| Level | Description |
| --- | --- |
| L0 | Chưa học / chưa có bằng chứng |
| L1 | Nhận diện: biết khái niệm và mục đích |
| L2 | Sử dụng: làm được khi có hướng dẫn |
| L3 | Độc lập: tự implement/debug case thông thường |
| L4 | Hiểu cơ chế: giải thích behavior, trade-off, failure modes bằng evidence |
| L5 | Thiết kế: so sánh giải pháp, tối ưu theo constraints và đo lường |

| Technology | Target trong phạm vi dự án | Evidence cần có | Current |
| --- | --- | --- | --- |
| Python | L3–4 | Parser, async lab, worker | — |
| HTTP/FastAPI | L3–4 | Request lifecycle, validation, API tests | — |
| PostgreSQL/SQL | L3–4 | ERD, transactions, EXPLAIN benchmark | — |
| Linux/Networking | L3–4 | Process/file lab, pcap, Docker bridge, TLS | — |
| Docker | L3–4 | Build/restart/network/volumes | — |
| LLM API | L3–4 | Adapter, usage tracking, mock errors | — |
| RAG | L3–4 | Own pipeline, retrieval eval, citations | — |
| AI Agent | L3–4 | Bounded loop, tool auth, traces | — |
| React/TypeScript | L3–4 | Dashboard integration | — |
| AWS/CI-CD | L3 | Actual deploy, IAM/network, restore, pipeline | — |
| Testing/security | L3–4 | Negative tests, threat model, evaluation | — |
| System design | L3–4 | ADRs, architecture trade-offs | — |

L4 chỉ cho những cơ chế đã thực nghiệm, không phải toàn bộ Python/AWS/PostgreSQL. Chấm ở ngày 1 (baseline), cuối mỗi tuần và ngày 42. Không tăng level chỉ vì đã đọc tài liệu.

### 9.4. Khi bị trễ tiến độ

1. Xác định milestone nào chưa đạt, giảm task thành smallest reproducible step.
2. Cắt P2 trước: ANN tuning, multi-agent, realtime UI, extra integrations, fancy visual, automation nâng cao.
3. Cắt P1: Linux auth/disk cases, hybrid search, thêm roles, auto CD. Giữ auth cơ bản và deploy manual nếu cần.
4. Giảm dataset từ 50 xuống 30 có chất lượng; không bỏ held-out và không bịa số liệu.
5. Nếu không đủ ngân sách/cloud access, dùng local/VM/private demo, ghi rõ AWS/HTTPS chưa hoàn thành; không ghi đã deploy AWS trong CV.
6. Dùng ngày consolidation để bù P0; bảo toàn speaking, test, nghỉ và ngủ. Không mở thêm feature nếu core flow chưa chạy.

## 10. Portfolio và phỏng vấn

### 10.1. Deliverables cuối khóa

- [ ] Git repository có meaningful commit history, reproducible setup, sample sanitized data, dependency lock.
- [ ] JarviS chạy local end-to-end; live AWS/private demo nếu thực hiện được.
- [ ] Architecture diagram, ERD, API contracts, incident/job states, threat model, 4–6 ADR quan trọng.
- [ ] CI pipeline, manual/CD deployment runbook, backup/restore evidence, cloud cost/cleanup notes.
- [ ] Automated tests, AI evaluation report (metrics + failures + limitations), performance benchmark report.
- [ ] README EN/VI và README ja; selected Japanese requirements, architecture, API and test summary.
- [ ] Video demo ngắn 3–5 phút hoặc script/demo recording; bản trình bày tiếng Nhật 10–15 phút.
- [ ] CV bullets EN/JP có công nghệ, vai trò, kết quả đo thật; không dùng target làm thành tích.
- [ ] 42 ngày progress và Japanese journal; danh sách next steps / residual risk.

### 10.2. Interview bank (luyện nói, không học thuộc)

| Topic | Japanese questions |
| --- | --- |
| Project overview | どのような課題を解決するシステムですか。担当範囲は何ですか。最も苦労した点は何ですか。 |
| Python | 可変オブジェクトと不変オブジェクトの違いは何ですか。非同期処理とスレッドの違いは何ですか。 |
| FastAPI/HTTP | FastAPIを採用した理由は何ですか。リクエストの処理の流れを説明してください。入力検証に失敗した場合は？ |
| PostgreSQL | トランザクションはどこで管理していますか。インデックスが使われない場合は？重複登録をどう防ぎますか。 |
| Networking | DNSとTCPの障害をどう切り分けますか。コンテナ間通信の仕組みは？TLSの役割は？ |
| Ingestion | 通信に失敗した場合、ログはどうなりますか。再送時の冪等性はどう確保しますか。 |
| Detection | 閾値はどのように決めましたか。誤検知や重複インシデントをどう防ぎますか。 |
| LLM/RAG | RAGとは何ですか。なぜ導入しましたか。ベクトル検索とキーワード検索の違いは？検索精度をどう測定しましたか。 |
| AI Agent | チャットボットとの違いは何ですか。ツールを実行する主体は？無限ループをどう防ぎますか。 |
| Worker | ワーカーが停止した場合は？外部API呼び出しを完全に一度だけにできますか。 |
| Cloud/Docker | なぜEC2を選びましたか。VMとコンテナの違いは？セキュリティグループの役割は？ |
| CI/CD | CIとCDの違いは？マイグレーションに失敗した場合は？バックアップの復元をどう確認しましたか。 |
| Security | 認証と認可の違いは？ログ経由のプロンプトインジェクションをどう扱いますか。残存リスクは？ |
| Quality | 正常系と異常系のテスト例は？評価データをどのように分けましたか。性能測定の条件は？ |
| System design | なぜモジュラーモノリスを採用したのですか。利用者やデータ量が増えた場合、どう改善しますか。 |
| Workplace | 仕様が不明確な場合はどうしますか。予定より遅れそうな場合、どのように報告しますか。 |
| Motivation | なぜ日本で働きたいのですか。なぜこの職種を志望していますか。今後どのようなエンジニアになりたいですか。 |

Mỗi câu tạo thêm 1–2 follow-ups theo câu trả lời thật. Khung trả lời: **結論 → 理由 → 具体例（自分の実装） → 結果・課題**. Với incident report: **事象 → 影響 → 確認済みの事実 → 原因の仮説 → 対応・次の確認**.

### 10.3. Final mock interview — 90 phút

| Phần | Phút | Tiêu chí |
| --- | ---: | --- |
| 自己紹介 | 5 | Giới thiệu 1–2 phút, follow-up tự nhiên |
| プロジェクト紹介 | 10 | Problem, scope, architecture, contribution |
| システムデモ | 15 | End-to-end, một unhappy case, evidence |
| 技術的な質疑応答 | 30 | Deep dive từ code, mechanism, trade-offs |
| 問題解決能力 | 20 | Debug scenario, clarify, hypothesis, verification |
| 志望動機・キャリア | 10 | Motivation, onsite communication, career direction |

### 10.4. CV template (chỉ điền sau khi xác minh)

```text
JarviS — AI-Powered Incident Investigation Platform | Personal Project
Python, FastAPI, PostgreSQL/pgvector, React, TypeScript, Docker, [AWS if deployed]
- Designed and implemented [verified ingestion/detection functionality] with [evidence].
- Built an evidence-grounded RAG pipeline and bounded read-only AI agent with [verified tools].
- Evaluated [N held-out scenarios] and achieved [actual metric + denominator/conditions].
- Deployed [actual environment] with [actual CI/CD and recovery measures].
```

```text
JarviS — 生成AIを活用したシステム障害調査プラットフォーム（個人開発）
・ログ収集、異常検知、障害管理機能を設計・実装。
・RAGとツール呼び出しを用いたAIエージェントを実装し、根拠に基づく調査レポートを生成。
・[実際の評価件数・評価結果] に基づき、検索精度と原因推定精度を検証。
・[実際の環境] にデプロイし、[実装済みのCI/CD・復旧手順] を整備。
```

Remove any line not achieved. Không cần dịch mọi tài liệu; ưu tiên README ja, sơ đồ có giải thích, test summary, demo và khả năng trả lời trực tiếp.

## 11. Tài liệu tham khảo

Ưu tiên đọc các mục phục vụ task của ngày, không đọc toàn bộ course. Các link dưới đây là điểm bắt đầu (chưa kiểm tra trạng thái truy cập từng link tại thời điểm soạn); kiểm tra version, API/model availability và pricing thực tế khi triển khai. Chọn bản docs tương ứng với dependency đã pin.

| ID | Resource | Dùng cho |
| --- | --- | --- |
| R01 | [Python Tutorial](https://docs.python.org/3/tutorial/), [Python data model](https://docs.python.org/3/reference/datamodel.html), [asyncio](https://docs.python.org/3/library/asyncio.html) | W1–W2 Python, W4 agent/worker |
| R02 | [Python socket documentation](https://docs.python.org/3/library/socket.html), [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) | HTTP/socket/request semantics |
| R03 | [HTTPX](https://www.python-httpx.org/) | HTTP clients, timeouts, async |
| R04 | [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/), [Pydantic](https://docs.pydantic.dev/), [ASGI](https://asgi.readthedocs.io/) | API, validation, lifecycle |
| R05 | [PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html), [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html), [Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) | SQL, indexes, transactions, performance |
| R06 | [SQLAlchemy Unified Tutorial](https://docs.sqlalchemy.org/en/20/tutorial/), [Alembic Tutorial](https://alembic.sqlalchemy.org/en/latest/tutorial.html), [Pytest](https://docs.pytest.org/) | ORM, migrations, tests |
| R07 | [Docker documentation](https://docs.docker.com/), [Docker networking](https://docs.docker.com/engine/network/), [Compose](https://docs.docker.com/compose/) | Containers, network, volumes, deployment |
| R08 | [Linux man-pages](https://man7.org/linux/man-pages/), [Linux kernel namespaces](https://man7.org/linux/man-pages/man7/namespaces.7.html) | Linux process, namespace, network tools |
| R09 | [Wireshark documentation](https://www.wireshark.org/docs/) | Capture analysis (tùy chọn, tcpdump đủ cho lab) |
| R10 | [OpenTelemetry Demo](https://opentelemetry.io/docs/demo/) | Reference for observability, không bắt buộc deploy |
| R11 | [3Blue1Brown — Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra), [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1) | Vectors, LLM concepts |
| R12 | [OpenAI API documentation](https://platform.openai.com/docs/overview) hoặc official docs của provider được chọn | LLM API, embeddings, structured output, tool calling, eval |
| R13 | [pgvector](https://github.com/pgvector/pgvector) | Vector search, distance metrics, indexes |
| R14 | [NumPy documentation](https://numpy.org/doc/) | Similarity lab, numerical experiments |
| R15 | [React](https://react.dev/learn), [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) | Frontend refresh |
| R16 | [TanStack Query](https://tanstack.com/query/latest/docs/framework/react/overview) | Server state, polling |
| R17 | [Vite](https://vite.dev/guide/) | Frontend dev/build |
| R18 | [AWS EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html), [AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html), [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) | Cloud architecture, identity, networking |
| R19 | [AWS Pricing Calculator](https://calculator.aws/), [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) | Cost estimate, alerts, resource cleanup |
| R20 | [Nginx Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html), [Let's Encrypt documentation](https://letsencrypt.org/docs/) | Reverse proxy, HTTPS |
| R21 | [GitHub Actions](https://docs.github.com/en/actions), [PostgreSQL Backup and Restore](https://www.postgresql.org/docs/current/backup.html) | CI/CD, versioned release, recovery |
| R22 | [OWASP API Security](https://owasp.org/API-Security/), [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) | Auth, web/API security |
| R23 | [OWASP GenAI Security Project](https://genai.owasp.org/) | Prompt injection, excessive agency, data leakage |
| R24 | [Locust](https://docs.locust.io/) | Performance/load testing |

### Japanese technical resources

| Nguồn | Cách sử dụng |
| --- | --- |
| [Qiita](https://qiita.com/) | Tìm bài theo công nghệ trong ngày, ghi collocations và tóm tắt |
| [Zenn](https://zenn.dev/) | Backend, AI, architecture, đọc bài có giải thích mechanism |
| [DevelopersIO](https://dev.classmethod.jp/) | AWS, cloud và AI engineering thực tế |
| [AWS Japan Blog](https://aws.amazon.com/jp/blogs/news/) | Cloud/DevOps, technical Japanese |
| [Microsoft Learn 日本語](https://learn.microsoft.com/ja-jp/) | Structured documentation và thuật ngữ IT |
| [IPA](https://www.ipa.go.jp/) | 基本情報技術者 / 応用情報技術者, security và nền tảng IT |
| [Speaker Deck](https://speakerdeck.com/) | Tham khảo cách kỹ sư Nhật trình bày architecture/design |
| [Python チュートリアル](https://docs.python.org/ja/3/tutorial/) | Đọc tài liệu chính thức bằng tiếng Nhật |

Search prompts cho listening/video: `HTTP 通信 仕組み`, `FastAPI 非同期処理`, `PostgreSQL インデックス 性能改善`, `Docker ネットワーク 仕組み`, `システム障害 原因 切り分け`, `RAG 仕組み 解説`, `AIエージェント 設計 実装`, `AWS EC2 VPC 解説`, `CI/CD パイプライン`, `障害報告 進捗報告 IT`. Chọn clip ngắn có lời giải thích rõ; cross-check kỹ thuật với official docs.

---

**Nguyên tắc cuối cùng:** Học bằng tài liệu, hiểu bằng thực nghiệm, áp dụng bằng dự án, kiểm chứng bằng dữ liệu, củng cố bằng tiếng Nhật. Tiến độ được đo bằng vấn đề đã tự giải quyết và có thể giải thích, không phải số giờ, số dòng code hoặc số công nghệ đã liệt kê.
