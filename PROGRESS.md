# JarviS — PROGRESS.md

> Nhật ký tiến độ thực tế cho chương trình 6 tuần: Full-stack AI & Infrastructure Engineering + IT日本語.
> Kế hoạch gốc: [CURRICULUM.md](./CURRICULUM.md). File này ghi **trạng thái và bằng chứng thực tế**, không thay thế curriculum.

## 1. Current state — cập nhật đầu/cuối mỗi buổi

| Field | Current value |
| --- | --- |
| Program status | NOT_STARTED |
| Start date (YYYY-MM-DD) | — |
| Last updated (Asia/Ho_Chi_Minh) | — |
| Current week / day | W1 / Day 01 (planned) |
| Current milestone | Log Management API |
| Current focus | Python refresh & first log parser |
| Next smallest action | Mở CURRICULUM.md → Day 01; đánh giá baseline, chuẩn bị repo và lab Python |
| Current blocker | Chưa đánh giá |
| Latest verified commit | — |
| Next review gate | W1 / Day 07 |

### Dashboard

| Metric | Actual | Target / budget |
| --- | ---: | ---: |
| Days DONE | 0 | 42 |
| Milestones passed | 0 | 6 |
| Engineering hours logged | 0 | 336h max |
| Japanese hours logged | 0 | 84h max |
| Total hours logged | 0 | 420h max |
| Japanese daily reports | 0 | 42 |
| Japanese weekly presentations | 0 | 6 |
| Technical Q&A attempts | 0 | 100 |
| Vocabulary recognized (unique, tested) | — | 400–500 |
| Vocabulary actively used (unique, tested) | — | 150–200 |

**Initialization:** các số 0 chỉ là lượng tiến độ đã ghi vào file này, không khẳng định người học chưa có kiến thức hoặc chưa làm việc trước đó. Không có ngày bắt đầu cố định; điền khi bắt đầu thực tế. `—` = chưa ghi/chưa đo. 420h là trần, không phải mục tiêu phải sử dụng hết.

## 2. Quy tắc cập nhật

- `NOT_STARTED`: chưa bắt đầu; `IN_PROGRESS`: đang làm/chưa đủ evidence; `BLOCKED`: bị chặn và đã ghi nguyên nhân; `DONE`: đã đạt acceptance criteria bắt buộc của ngày và ghi evidence.
- Gate dùng `NOT_STARTED`, `IN_PROGRESS`, `BLOCKED`, `PASS`, `PARTIAL`. `PARTIAL` không được đếm là gate passed. Nếu gate chưa đạt, ghi điều kiện còn thiếu và hành động khắc phục.
- Mỗi ngày: cập nhật đúng một dòng tracker, thêm/cập nhật nhật ký tương ứng ở mục 5; ghi giờ thực tế theo phút hoặc giờ thập phân (không cộng trùng thời gian đọc docs Nhật vào hai nhóm).
- Chỉ đánh dấu DONE khi có lab/review, build hoặc deliverable theo curriculum, verification và speaking/日報 đã thực hiện. Ngày review không bắt buộc lab mới. Nếu bỏ task P1/P2, ghi quyết định; không bỏ P0 âm thầm.
- Evidence là đường dẫn file, commit hash đã kiểm tra, kết quả test, benchmark, pcap đã sanitize hoặc ghi chú có thể tái tạo. Không đưa API key, thông tin khách hàng, credential hoặc log nhạy cảm vào repo.
- Dashboard là bản tổng hợp thủ công, đối chiếu tracker và nhật ký; không cộng số lần sửa cùng một mục. Nếu tiếp tục một ngày cũ, cập nhật tổng giờ tích lũy của ngày đó.
- Khi đổi scope, giữ curriculum gốc, ghi decision log và cập nhật backlog; không tự đánh dấu thành công. Nếu làm song song nhiều ngày, ưu tiên gate/P0 chưa đạt.

## 3. Daily tracker — 42 ngày

Cột E/JP là **giờ thực tế tích lũy** (Engineering/Japanese), không phải số giờ kế hoạch. Mỗi ngày thường dự kiến 8h/2h; ngày review có thể giảm thời lượng để phục hồi. Cột Evidence trỏ đến nhật ký ngày hoặc artifact chính. Chi tiết nhiệm vụ, lab, verification và Japanese nằm ở mục 5 của curriculum.

### Week 1 — Software & Backend Foundation

| Day | Focus | Date | Status | E (h) | JP (h) | Evidence |
| --- | --- | --- | --- | ---: | ---: | --- |

| 01 | Python refresh & first log parser | — | NOT_STARTED | — | — | — |

| 02 | Modularization & parser contracts | — | NOT_STARTED | — | — | — |

| 03 | TCP, sockets & HTTP mechanics | — | NOT_STARTED | — | — | — |

| 04 | FastAPI, ASGI & validation | — | NOT_STARTED | — | — | — |

| 05 | PostgreSQL & relational design | — | NOT_STARTED | — | — | — |

| 06 | ORM, migrations & Docker Compose | — | NOT_STARTED | — | — | — |

| 07 | Review gate 1: Log Management API | — | NOT_STARTED | — | — | — |



### Week 2 — Systems & Data Engineering

| Day | Focus | Date | Status | E (h) | JP (h) | Evidence |
| --- | --- | --- | --- | ---: | ---: | --- |

| 08 | Linux processes & log collection | — | NOT_STARTED | — | — | — |

| 09 | Container networking & observability lab | — | NOT_STARTED | — | — | — |

| 10 | Concurrency & asynchronous IO | — | NOT_STARTED | — | — | — |

| 11 | Batch, retry, dedup & backpressure | — | NOT_STARTED | — | — | — |

| 12 | SQL performance & indexes | — | NOT_STARTED | — | — | — |

| 13 | Detection engine & incident lifecycle | — | NOT_STARTED | — | — | — |

| 14 | Review gate 2: Incident Detection System | — | NOT_STARTED | — | — | — |



### Week 3 — LLM & RAG Engineering

| Day | Focus | Date | Status | E (h) | JP (h) | Evidence |
| --- | --- | --- | --- | ---: | ---: | --- |

| 15 | LLM API & inference fundamentals | — | NOT_STARTED | — | — | — |

| 16 | Structured output & hallucination baseline | — | NOT_STARTED | — | — | — |

| 17 | Embeddings & similarity from first principles | — | NOT_STARTED | — | — | — |

| 18 | pgvector & vector retrieval | — | NOT_STARTED | — | — | — |

| 19 | Knowledge ingestion & chunking | — | NOT_STARTED | — | — | — |

| 20 | RAG pipeline integration | — | NOT_STARTED | — | — | — |

| 21 | Review gate 3: RAG Analyzer | — | NOT_STARTED | — | — | — |



### Week 4 — AI Agent & Full-stack Integration

| Day | Focus | Date | Status | E (h) | JP (h) | Evidence |
| --- | --- | --- | --- | ---: | ---: | --- |

| 22 | Function calling & tool contracts | — | NOT_STARTED | — | — | — |

| 23 | Bounded agent execution loop | — | NOT_STARTED | — | — | — |

| 24 | Evidence, tool authorization & defensive context | — | NOT_STARTED | — | — | — |

| 25 | Durable jobs & worker lifecycle | — | NOT_STARTED | — | — | — |

| 26 | React UI & authenticated API access | — | NOT_STARTED | — | — | — |

| 27 | Investigation UI & full-stack integration | — | NOT_STARTED | — | — | — |

| 28 | Review gate 4: MVP end-to-end | — | NOT_STARTED | — | — | — |



### Week 5 — Cloud & DevOps Engineering

| Day | Focus | Date | Status | E (h) | JP (h) | Evidence |
| --- | --- | --- | --- | ---: | ---: | --- |

| 29 | Container internals & production builds | — | NOT_STARTED | — | — | — |

| 30 | AWS fundamentals & budget guardrails | — | NOT_STARTED | — | — | — |

| 31 | Linux server & manual deployment | — | NOT_STARTED | — | — | — |

| 32 | Nginx, DNS & TLS | — | NOT_STARTED | — | — | — |

| 33 | Continuous integration & container registry | — | NOT_STARTED | — | — | — |

| 34 | Deployment, migration, rollback & restore | — | NOT_STARTED | — | — | — |

| 35 | Review gate 5: Operational readiness | — | NOT_STARTED | — | — | — |



### Week 6 — Reliability, Security & Productization

| Day | Focus | Date | Status | E (h) | JP (h) | Evidence |
| --- | --- | --- | --- | ---: | ---: | --- |

| 36 | Test strategy & unhappy cases | — | NOT_STARTED | — | — | — |

| 37 | AI evaluation & held-out benchmark | — | NOT_STARTED | — | — | — |

| 38 | Performance & resource analysis | — | NOT_STARTED | — | — | — |

| 39 | Web/API security review | — | NOT_STARTED | — | — | — |

| 40 | GenAI security & reliability | — | NOT_STARTED | — | — | — |

| 41 | Documentation, ADR & portfolio preparation | — | NOT_STARTED | — | — | — |

| 42 | Final review, mock interview & retrospective | — | NOT_STARTED | — | — | — |



## 4. Weekly review & milestone gates

| Gate | P0 acceptance summary | Evidence cần thu thập | Status | Review date / evidence |
| --- | --- | --- | --- | --- |
| W1 | Parse hai format; ingest/query/dedup; migration; clean checkout & tests | curl, pytest, ERD, demo Nhật 3–5m | NOT_STARTED | — |
| W2 | Collector, retry/dedup, 3 rule cases + normal case, incident lifecycle không phụ thuộc LLM | E2E script, pcap, EXPLAIN, fixtures, demo Nhật 5m + report | NOT_STARTED | — |
| W3 | ≥10 runbook; vector retrieval; grounded report; reproducible dev eval & mock tests | Eval script, baseline, model/prompt version, demo Nhật 7m | NOT_STARTED | — |
| W4 | E2E C01–C03/C06; bounded agent, durable worker, UI, auth/authorization, redaction | Compose smoke test, permission/failure tests, demo Nhật 10m | NOT_STARTED | — |
| W5 | Versioned deployment, CI, private DB, protected secrets, backup/restore, operations runbook | Release, smoke test, TLS/private deployment evidence, recovery drill, demo Nhật 15m | NOT_STARTED | — |
| W6 | Evaluation, benchmark, security tests, docs, reproducible demo và interview; giới hạn được ghi rõ | Reports, release, README ja, CV, mock interview 90m | NOT_STARTED | — |

Chi tiết gate lấy từ từng ngày review trong curriculum. Public deployment chỉ được thực hiện sau khi auth/authorization và secret protection đạt; private demo là phương án minh bạch nếu chưa đủ điều kiện.

### Weekly time summary

| Week | Engineering actual | Japanese actual | Total | DONE days / 7 | Gate | Main blocker / adjustment |
| --- | ---: | ---: | ---: | --- | --- | --- |

| W1 | — | — | — | 0/7 | NOT_STARTED | — |

| W2 | — | — | — | 0/7 | NOT_STARTED | — |

| W3 | — | — | — | 0/7 | NOT_STARTED | — |

| W4 | — | — | — | 0/7 | NOT_STARTED | — |

| W5 | — | — | — | 0/7 | NOT_STARTED | — |

| W6 | — | — | — | 0/7 | NOT_STARTED | — |

### Weekly review template — sao chép cho mỗi lần review

```markdown
#### WXX — Review (YYYY-MM-DD)
- Gate result: PASS | PARTIAL | BLOCKED
- Hours: E __ / JP __ / total __; DONE days __/7
- P0 acceptance criteria passed / missing:
- Product demo & evidence paths:
- Concepts I can explain without AI:
- Concepts requiring remediation:
- Japanese presentation / Q&A / rubric (see section 7):
- Best improvement / biggest mistake:
- Blockers and P0 carry-over:
- Scope adjustments (P1/P2 deferred):
- Next week focus and first action:
```

## 5. Daily learning journal

Chỉ tạo entry khi bắt đầu ngày tương ứng. Giữ mỗi ngày một entry, dùng checklist và evidence thay vì chép lại bài học. Lưu bài lab dài ở `labs/`, kiến thức ở `knowledge/`, 日報 ở `japanese/daily-reports/`; liên kết từ đây.

### Day 01 — Python refresh & first log parser

- Date: —
- Status: NOT_STARTED
- Planned: E 8h / JP 2h; actual E — / JP —
- Focus: Python object/reference, typing, exceptions, iteration, log parsing
- [ ] Problem + hypothesis: giải thích cách chuyển file text thành records có thể truy vấn.
- [ ] Study: ôn object/reference, mutability, collections, typing, exceptions, timezone-aware datetime.
- [ ] Lab: aliasing vs copy, đọc từng dòng, input lỗi / file trống; lưu kết quả thực nghiệm.
- [ ] Build: khởi tạo repo và CLI parse application JSON log theo schema tạm thời của curriculum.
- [ ] Verify: pytest valid/malformed/missing field; fixture ≥100 dòng; batch không crash vì một dòng lỗi.
- [ ] Japanese: luyện từ vựng, listening, nói 2 phút về chương trình và input lỗi, viết 日報.
- [ ] Explain & review: tự giải thích, ghi evidence và commit nếu có.
- Actual results / observations: —
- Commands / test results: —
- Commit(s) / evidence paths: —
- What I can explain independently: —
- Japanese feedback / report link: —
- Blocker / next smallest action: —
- Carry-over / scope change: —

### Daily entry template — Day 02 trở đi

```markdown
### Day XX — [title from curriculum]
- Date: YYYY-MM-DD
- Status: NOT_STARTED | IN_PROGRESS | BLOCKED | DONE
- Planned: E __h / JP __h; actual E __h / JP __h
- Focus / acceptance criteria:
- [ ] Problem + hypothesis
- [ ] Study / active recall
- [ ] Lab or review + evidence
- [ ] Build / project deliverable
- [ ] Verify (normal + relevant failure cases)
- [ ] Japanese (vocab, listening, speaking, 日報)
- [ ] Explain independently / update docs & progress
- Actual results / observations:
- Commands / test results:
- Commit(s) / evidence paths:
- What I can explain independently:
- Japanese feedback / report link:
- Blocker / next smallest action:
- Carry-over / scope change:
```

## 6. Technical competency — L0–L5

L0 chưa có evidence; L1 nhận diện; L2 làm được với hướng dẫn; L3 tự implement/debug; L4 giải thích cơ chế, trade-off và failure modes dựa trên evidence; L5 thiết kế/so sánh/tối ưu có đo lường. Baseline ghi ở Day 01; cập nhật ở mỗi gate. `—` không có nghĩa là L0.

| Competency | Target (project scope) | Baseline | Current | Evidence / next gap |
| --- | --- | --- | --- | --- |
| Python | L3–4 | — | — | — |
| HTTP / FastAPI | L3–4 | — | — | — |
| PostgreSQL / SQL | L3–4 | — | — | — |
| Linux / Networking | L3–4 | — | — | — |
| Docker | L3–4 | — | — | — |
| LLM API | L3–4 | — | — | — |
| RAG | L3–4 | — | — | — |
| AI Agent | L3–4 | — | — | — |
| React / TypeScript | L3–4 | — | — | — |
| AWS / CI-CD | L3 | — | — | — |
| Testing / Security | L3–4 | — | — | — |
| System design | L3–4 | — | — | — |

## 7. IT日本語 — Japanese progress

### Weekly KPI

| Week | 日報 count | Speaking time (h) | Q&A attempts | Presentation | Recording / feedback |
| --- | ---: | ---: | ---: | --- | --- |

| W1 | 0 | — | 0 | NOT_STARTED | — |

| W2 | 0 | — | 0 | NOT_STARTED | — |

| W3 | 0 | — | 0 | NOT_STARTED | — |

| W4 | 0 | — | 0 | NOT_STARTED | — |

| W5 | 0 | — | 0 | NOT_STARTED | — |

| W6 | 0 | — | 0 | NOT_STARTED | — |

Speaking time là một phần của Japanese hours, không cộng thêm vào dashboard. Đếm từ vựng theo từ/cụm duy nhất đã kiểm tra, không đếm lại khi ôn.

### Japanese rubric — 0–3 (CURRICULUM §6.6)

| Criterion | Baseline | W1 | W2 | W3 | W4 | W5 | W6 | Final target |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Technical accuracy | — | — | — | — | — | — | — | ≥2, aim 3 |
| Listening & clarification | — | — | — | — | — | — | — | ≥2 |
| Speaking / follow-up | — | — | — | — | — | — | — | ≥2 |
| Workplace communication / 報連相 | — | — | — | — | — | — | — | ≥2, aim 3 |
| Language naturalness | — | — | — | — | — | — | — | ≥2 |

0 = không thực hiện được; 1 = cần nhiều hỗ trợ; 2 = đạt ý chính, còn lỗi/hesitation; 3 = rõ, chính xác, chủ động. Dùng rubric chi tiết của curriculum để chấm từng nhóm, lưu feedback và ví dụ thực tế.

### Japanese improvement queue

| Date | Original expression / difficulty | Natural correction / practice task | Retest date / result |
| --- | --- | --- | --- |
| — | — | — | — |

Chi tiết có thể lưu ở `japanese/mistakes.md`. Mỗi tuần nói lại ít nhất một đoạn ghi âm cũ; so sánh phản xạ, technical accuracy và khả năng xử lý follow-up.

## 8. Quality, evaluation & demo evidence

### Demo case readiness

| Case | Priority | Status | Fixture / test / report evidence |
| --- | --- | --- | --- |
| C01 — DB connection pool exhaustion | P0 | NOT_STARTED | — |
| C02 — DNS resolution failure | P0 | NOT_STARTED | — |
| C03 — HTTP upstream timeout | P0 | NOT_STARTED | — |
| C04 — SSH authentication failure spike | P1 | NOT_STARTED | — |
| C05 — Disk space exhaustion | P1 | NOT_STARTED | — |
| C06 — Insufficient / conflicting evidence | P0 | NOT_STARTED | — |

### Evaluation scoreboard

| Metric | Target (not achieved) | Actual | Dataset / evidence |
| --- | --- | --- | --- |
| Dataset size | ≥30 P0; 50 P1 | — | — |
| Held-out root cause accuracy | ≥85% | — | — |
| Recall@5 | ≥90% | — | — |
| Citation validity | ≥95% | — | — |
| Evidence support | Report measured value | — | — |
| Abstention on insufficient evidence | ≥80% | — | — |
| Unauthorized tool execution | 0 successful executions | — | — |
| Core test coverage | ≥80% if feasible | — | — |
| Ingestion throughput | Measured baseline | — | — |
| API latency p50/p95 | Measured baseline | — | — |
| Investigation latency p50/p95 | Measured baseline | — | — |
| Tokens / cost per investigation | Measured baseline | — | — |
| Peak memory / error rate | Measured baseline | — | — |

Ghi denominator, dataset split/version, model/prompt version, commit, môi trường, test command và limitations trong report. Không điền target vào actual, không gọi mock là live eval. Nếu tuning sau khi xem held-out, ghi rõ giới hạn hoặc dùng test set độc lập mới.

## 9. Blockers, backlog & decisions

### Active blockers

| ID | Opened | Priority | Symptom / impact | Smallest next action | Status / resolution evidence |
| --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — |

### Carry-over / backlog

| ID | From day | Priority | Task | Acceptance criteria | Status |
| --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — |

### Decision log

| Date | Decision | Reason / trade-off | Impact on curriculum | ADR / evidence |
| --- | --- | --- | --- | --- |
| — | — | — | — | — |

Khi trễ: xử lý P0 trước, cắt P2 rồi P1, không hy sinh test/lab core/speaking; ghi lại thay đổi. Nếu không deploy AWS được, đánh dấu phần cloud chưa hoàn thành và ghi rõ loại demo thực tế.

## 10. Portfolio release checklist

- [ ] Git repo, meaningful commits, dependency lock, sanitized fixture, clean setup.
- [ ] JarviS local E2E; AWS deployment hoặc private demo có mô tả giới hạn thực tế.
- [ ] Architecture, ERD, API contracts, state diagrams, threat model, 4–6 ADR.
- [ ] CI, deployment runbook, backup/restore evidence, cloud cost/cleanup notes.
- [ ] Automated tests, evaluation report, performance benchmark và security findings.
- [ ] README EN/VI và README ja; tài liệu Nhật chọn lọc.
- [ ] Demo video/script 3–5m, bài trình bày Nhật 10–15m.
- [ ] CV bullets EN/JP chỉ ghi kết quả có evidence.
- [ ] Progress journal, Japanese journal, final competency assessment.
- [ ] Mock interview 90m và retrospective; residual risks và next steps.

## 11. Handoff cho AI mentor

Khi bắt đầu session mới, đọc `CURRICULUM.md` (ngày/gate hiện tại), `PROGRESS.md` (current state, tracker, blocker và nhật ký gần nhất), `AGENTS.md` nếu đã có, và kiểm tra artifact cần thiết. Không tự nhảy ngày dựa vào lịch; ưu tiên next smallest action và điều kiện gate.

Khi kết thúc session, đề xuất hoặc thực hiện cập nhật đúng mục nếu được phép: ghi giờ do người học cung cấp, bằng chứng thực tế đã quan sát, trạng thái và next action. Không tự suy ra giờ học từ timestamp, không chấm DONE chỉ vì AI đã sinh code, không bịa test result hoặc đánh giá speaking khi chưa nghe/nhận được evidence. Giữ nguyên lịch sử, chỉ sửa sai khi có căn cứ.
