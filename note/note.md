# HƯỚNG DẪN TOÀN DIỆN DỰ ÁN MERIDIAN

---

## MỤC LỤC

- [I. TỔNG QUAN DỰ ÁN](#i-tổng-quan-dự-án)
- [II. CẤU TRÚC THÀNH PHẦN](#ii-cấu-trúc-thành-phần-của-meridian)
- [III. HỆ THỐNG HOOKS](#iii-hệ-thống-hooks---các-guardrail-tự-động)
- [IV. HỆ THỐNG SKILLS](#iv-hệ-thống-skills---tạo-artifacts)
- [V. HỆ THỐNG CODE GUIDES](#v-hệ-thống-code-guides---quy-tắc-coding)
- [VI. CẤU HÌNH & WORKFLOW](#vi-cấu-hình-và-workflow)
- [VII. TASK SYSTEM](#vii-task-system---cấu-trúc-task)
- [VIII. WORKFLOW HOÀN CHỈNH](#viii-workflow-hoàn-chỉnh---từ-request-đến-completion)
- [IX. DEFINITION OF DONE](#ix-definition-of-done)
- [X. CÁC TÍNH NĂNG NỔI BẬT](#x-các-tính-năng-nổi-bật)
- [XI. VÍ DỤ THỰC TẾ](#xi-ví-dụ-thực-tế---workflow-hoàn-chỉnh)
- [XII. CẤU HÌNH NÂNG CAO](#xii-cấu-hình-nâng-cao)
- [XIII. BEST PRACTICES](#xiii-best-practices)
- [XIV. KHẮC PHỤC SỰ CỐ](#xiv-khắc-phục-sự-cố-thường-gặp)
- [XV. TÓM TẮT & QUICK REFERENCE](#xv-tóm-tắt--quick-reference)
- [XVI. KẾT LUẬN](#xvi-kết-luận)

---

## I. TỔNG QUAN DỰ ÁN

### 1.1 Meridian là gì?

**Meridian** là một hệ thống quản lý dự án được tích hợp sẵn cho Claude Code, giúp bạn:

- 🔒 **Bảo vệ ngữ cảnh**: Lưu giữ context hoàn toàn sau khi compaction/resume
- 📋 **Quản lý nhiệm vụ**: Tạo và theo dõi các task (TASK-###) trong repo
- 🧠 **Ghi nhớ durable**: Lưu các quyết định kiến trúc vào `memory.jsonl`
- 📏 **Áp dụng quy tắc**: Tự động inject các hướng dẫn code (CODE_GUIDE) mỗi phiên
- ⚡ **Zero-config**: Chỉ cần copy 2 folder, thế là xong!

### 1.2 Mục đích chính

- **Predictability**: Claude luôn tuân theo quy tắc, không bao giờ quên
- **Persistence**: Tất cả công việc lưu trong repo, không mất khi session kết thúc
- **Deterministic behavior**: Hooks enforces quy trình (không phải gợi ý)
- **Zero behavior change**: Không cần slash command, script đặc biệt - bạn chat bình thường

### 1.3 Vấn đề Meridian giải quyết

#### Vấn đề với Claude Code mặc định:

1. **Mất ngữ cảnh** sau khi hội thoại bị nén (compaction)
2. **Quên lịch sử** công việc và các quyết định đã thực hiện
3. **Lệch chuẩn** - không tuân thủ nhất quán các quy tắc code
4. **Không có cấu trúc** để lưu trữ và theo dõi nhiệm vụ

#### Giải pháp của Meridian:

1. **Tài liệu hóa nhiệm vụ** (brief, plan, context) ngay trong repo
2. **Tuân thủ hướng dẫn** (baseline + add-ons) mọi phiên làm việc
3. **Đọc tài liệu liên quan** được liệt kê tự động mỗi khi khởi động
4. **Quản lý bộ nhớ** các quyết định bền vững (append-only `memory.jsonl`)
5. **Không bao giờ mất ngữ cảnh**: hooks tự động tiêm lại tài liệu, chuẩn, và nhiệm vụ sau khi nén

---

## II. CẤU TRÚC THÀNH PHẦN CỦA MERIDIAN

### 2.1 Cấu trúc thư mục tổng quát

```
your-project/
├── .claude/                          # Cấu hình Claude Code
│   ├── settings.json                 # Hooks configuration
│   ├── hooks/                        # Các Python scripts chạy tự động
│   │   ├── claude-init.py            # Startup hook
│   │   ├── session-reload.py         # Compaction/resume hook
│   │   ├── post-compact-guard.py     # Context review guard
│   │   ├── plan-approval-reminder.py # Task creation enforcer
│   │   ├── pre-stop-update.py        # Pre-stop verification
│   │   └── prompts/
│   │       └── session-reload.md     # Reload template
│   └── skills/                       # Kỹ năng của Claude
│       ├── task-manager/             # Quản lý tasks
│       │   ├── SKILL.md              # Hướng dẫn
│       │   └── scripts/
│       │       └── create-task.py    # Tạo task folder
│       └── memory-curator/           # Quản lý bộ nhớ
│           ├── SKILL.md              # Hướng dẫn
│           └── scripts/
│               └── add_memory_entry.py  # Thêm memory
│
├── .meridian/                        # Cấu hình dự án
│   ├── config.yaml                   # Project type + TDD mode
│   ├── prompts/
│   │   └── agent-operating-manual.md # System prompt cốt lõi
│   ├── CODE_GUIDE.md                 # 120 quy tắc cơ bản
│   ├── CODE_GUIDE_ADDON_HACKATHON.md # Nới lỏng cho prototype
│   ├── CODE_GUIDE_ADDON_PRODUCTION.md # Nghiêm ngặt cho production
│   ├── CODE_GUIDE_ADDON_TDD.md       # Test-first methodology
│   ├── relevant-docs.md              # Danh sách docs quan trọng
│   ├── memory.jsonl                  # Quyết định kiến trúc
│   ├── task-backlog.yaml             # Trạng thái nhiệm vụ
│   ├── tasks/                        # Thư mục nhiệm vụ
│   │   └── TASK-###/
│   │       ├── TASK-###.yaml         # Mô tả nhiệm vụ
│   │       ├── TASK-###-plan.md      # Kế hoạch đã duyệt
│   │       └── TASK-###-context.md   # Ghi chú tiến độ
│   └── docs/                         # Tài liệu dự án (optional)
│       └── example.md
│
└── <source code của bạn>/
```

### 2.2 Chi tiết từng component

#### `.claude/settings.json` - Cấu hình Hooks

Định nghĩa khi nào hooks chạy:

```json
{
  "permissions": {
    "defaultMode": "plan"
  },
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|clear",
        "hooks": [{"command": "claude-init.py"}]
      },
      {
        "matcher": "compact|resume",
        "hooks": [{"command": "session-reload.py"}]
      }
    ],
    "Stop": [{
      "hooks": [{"command": "pre-stop-update.py"}]
    }],
    "PostToolUse": [{
      "matcher": "ExitPlanMode",
      "hooks": [{"command": "plan-approval-reminder.py"}]
    }],
    "PreToolUse": [{
      "matcher": "*",
      "hooks": [{"command": "post-compact-guard.py"}]
    }]
  }
}
```

---

## III. HỆ THỐNG HOOKS - CÁC GUARDRAIL TỰ ĐỘNG

Hooks là những Python scripts chạy tự động theo các event nhất định. Chúng **enforces** quy trình, không chỉ gợi ý.

### 3.1 Hook: `claude-init.py` (Khởi tạo Session)

**Trigger**: Session mới (startup/clear)

**Chức năng**:
1. Đọc `.meridian/config.yaml` để xác định:
   - `project_type` (hackathon/standard/production)
   - `tdd_mode` (true/false)
2. Inject `agent-operating-manual.md` làm system prompt
3. Inject `CODE_GUIDE.md` + project type add-on + TDD add-on (nếu enabled)
4. Yêu cầu Claude đọc:
   - `memory.jsonl`
   - `task-backlog.yaml`
   - `relevant-docs.md`
   - Tất cả task folders chưa hoàn thành
5. Set flag `.meridian/.needs-context-review`

**Kết quả**: Claude bắt đầu với đầy đủ context, guidelines, và awareness of all tasks.

### 3.2 Hook: `session-reload.py` (Khôi phục Context Sau Compaction)

**Trigger**: Khi conversation bị compacted rồi resumed

**Chức năng**:
1. Re-inject tất cả essential files:
   - agent-operating-manual.md
   - CODE_GUIDE.md + applicable add-ons
   - memory.jsonl
   - task-backlog.yaml
   - relevant-docs.md
   - Active task folders
2. Expand placeholders trong `session-reload.md` template
3. Set flag `.meridian/.needs-context-review`

**Tại sao cần**: Sau compaction, context bị mất. Hook này re-inject mọi thứ để Claude lại bắt đầu với full context.

**Kết quả**: Zero context loss, luôn resume với đầy đủ awareness.

### 3.3 Hook: `post-compact-guard.py` (Chặn Tools Đến Khi Review Xong)

**Trigger**: Trước mỗi tool use, nếu flag `.needs-context-review` tồn tại

**Chức năng**:
1. Kiểm tra flag `.needs-context-review`
2. Nếu tồn tại:
   - **Deny tool use** 1 lần
   - In reminder message
   - Xóa flag
3. Lần tiếp theo: allow tools (flag đã xóa)

**Hiệu ứng**: Buộc Claude đọc xong tất cả context trước khi chạy tool.

### 3.4 Hook: `plan-approval-reminder.py` (Buộc Tạo Task Sau Approve)

**Trigger**: Khi exit Plan mode (`ExitPlanMode` tool)

**Chức năng**:
- Kiểm tra user đã approve plan chưa
- Nếu yes: **block exit** cho đến khi Claude:
  - Tạo TASK-### folder
  - Điền TASK-###.yaml, -plan.md, -context.md
  - Cập nhật task-backlog.yaml
- Nếu là tiny fix (không cần task): có thể skip

**Ý nghĩa**: Đảm bảo mỗi approved plan tạo một task record lưu trữ lâu dài.

### 3.5 Hook: `pre-stop-update.py` (Đảm Bảo Clean State Trước Stop)

**Trigger**: Trước khi stop session

**Chức năng**:
1. **Block stop** cho đến khi Claude:
   - Cập nhật `task-backlog.yaml` (status, priority)
   - Cập nhật `TASK-###-*.yaml/-plan.md/-context.md`
   - Thêm memory entries (via memory-curator)
2. Verify tests/lint/build pass (nếu có code changes)
3. Nếu không có gì update: Claude state "nothing changed" và được phép stop

**Kết quả**: Repo luôn clean, không loose ends, không mất tracking.

---

## IV. HỆ THỐNG SKILLS - TẠO ARTIFACTS

Skills cho phép Claude tạo và cập nhật structured files theo template.

### 4.1 Task-Manager Skill

**Mục đích**: Tạo formal task folder (TASK-###) từ template.

#### Workflow:

**Bước 1 - Tạo folder:**
```bash
python3 $CLAUDE_PROJECT_DIR/.claude/skills/task-manager/scripts/create-task.py
```

Script sẽ:
- Tìm next available TASK-### ID
- Copy `TASK-000-template/` → `TASK-###/`
- Rename files: `TASK-000.yaml` → `TASK-###.yaml`, etc.

**Bước 2 - Claude điền thông tin:**
1. Đọc `TASK-###.yaml` từ template
2. Điền:
   - `objective`: Mục tiêu của task
   - `requirements`: Danh sách yêu cầu với acceptance criteria
   - `deliverables`: Code, tests, docs
   - `risks`: Rủi ro và cách giảm thiểu
   - `links`: Files và docs liên quan
3. Paste approved plan vào `TASK-###-plan.md`
4. Add initial entry vào `TASK-###-context.md`

**Bước 3 - Cập nhật backlog:**
```yaml
tasks:
  - id: TASK-001
    title: "Add cursor-based pagination"
    priority: P1
    status: todo
    path: ".meridian/tasks/TASK-001/"
```

#### Cấu trúc TASK-###.yaml:

```yaml
id: TASK-001
title: "Brief, action-oriented title"
status: todo|in_progress|blocked|done
priority: P0|P1|P2|P3  # P0 = highest

objective: >
  What outcome are we achieving?

constraints:
  - Tech constraints (e.g., must use Next.js)
  - Business constraints

requirements:
  - id: R1
    description: Specific requirement
    acceptance_criteria: |
      - Verifiable success criteria
    status: todo

deliverables:
  - Code: paths to create/modify
  - Tests: coverage goals
  - Docs: README/endpoint docs

risks:
  - desc: Potential risk
    mitigation: How to handle it

links:
  files: [paths/to/related/files]
  docs: [related/docs.md]
```

### 4.2 Memory-Curator Skill

**Mục đích**: Append durable insights vào `memory.jsonl`.

#### Khi sử dụng (Triage Test):

Chỉ add memory nếu **≥1 điều sau đúng**:
1. Ảnh hưởng đến cách xây dựng OTHER features?
2. Là PATTERN có thể repeat across codebase?
3. Ngăn được category of future mistakes?

Nếu **không**, ghi vào `TASK-###-context.md` thay vì memory.

#### Workflow:

```bash
python3 $CLAUDE_PROJECT_DIR/.claude/skills/memory-curator/scripts/add_memory_entry.py \
  --summary "**Decision:** Use Redis for cache..." \
  --tags architecture,pattern,redis \
  --links "TASK-001 services/cache.ts"
```

#### Format Summary:

```markdown
**Decision:** <Quyết định trong 1 câu>
**Problem:** <Vấn đề cần giải quyết>
**Alternatives:** <Các lựa chọn đã xem xét + lý do reject>
**Trade-offs:** <Đánh đổi chấp nhận được>
**Impact/Scope:** <Ảnh hưởng đến modules nào>
**Pattern:** <Nếu reusable, đặt tên + rules of thumb>
```

#### Entry trong memory.jsonl:

```json
{
  "id": "mem-0001",
  "timestamp": "2025-11-12T10:30:00Z",
  "summary": "**Decision:** Collocate request orchestration in Route Handlers...",
  "tags": ["architecture", "pattern", "nextjs"],
  "links": ["TASK-001", "services/api/route.ts"]
}
```

**Lưu ý**: **Append-only**, never edit manually! Dùng script.

---

## V. HỆ THỐNG CODE GUIDES - QUY TẮC CODING

### 5.1 Baseline: CODE_GUIDE.md

**120 rules** cho frontend (Next.js/React) + backend (TypeScript/Node).

#### Frontend Rules (1-60):

- TypeScript strict mode + noImplicitAny
- ESLint + Prettier on commit
- camelCase vars, PascalCase components
- Feature-based folder structure
- Components ~150 LOC max
- Explicit prop interfaces
- Server Components by default
- Forms with react-hook-form + Zod
- Images với `next/image`
- Security: no `dangerouslySetInnerHTML`, sanitize inputs
- Tests: unit + component + E2E smoke tests

#### Backend Rules (61-120):

- Active LTS Node, ESM modules
- TypeScript strict
- Domain-based layout
- Config module + env validation at startup
- No committed secrets
- Structured JSON logging (pino/winston)
- Typed errors (not raw strings)
- Validate all external inputs
- Helmet defaults, CORS strict, rate limiting
- Sessions over JWTs when possible
- Versioned migrations, forward-only
- Cursor-based pagination
- Tests: unit + integration + E2E smoke tests

### 5.2 Add-on: CODE_GUIDE_ADDON_HACKATHON.md

**Mục đích**: Nới lỏng cho fast prototypes/demos.

#### Relaxations:

**Frontend**:
- Flat layout OK (`/components`, `/routes`)
- Client-side fetching acceptable
- Larger components OK temporarily
- Tailwind + small kit OK (skip tokens/theming)
- Cancel dark mode unless demo needs
- One E2E happy-path test + optional component test

**Backend**:
- Single service; avoid heavy layering
- SQLite or hosted dev DB; "migrate by push" OK
- Use hosted providers (Auth0, Stripe, Firebase)
- Minimal endpoints; simple error shape
- Skip queues/cron; in-process timers OK

**Security floor** (không relax được):
- No committed secrets
- Password hashing mandatory
- Webhook signature verification
- No stack traces to clients

### 5.3 Add-on: CODE_GUIDE_ADDON_PRODUCTION.md

**Mục đích**: Thắt chặt cho production-grade systems.

#### Strengthening:

**Frontend**:
- `exactOptionalPropertyTypes`, `noUncheckedIndexedAccess` TypeScript
- Server Components strict (justify client usage)
- Server Actions: schema validation mandatory
- Design system enforced (no ad-hoc colors)
- Strict CSP with nonces/hashes
- httpOnly cookies only
- Documented caching strategy

**Backend**:
- Warnings = errors in CI
- Environment validation before start
- Sliding window/token bucket rate limiting
- Timeouts, retries, circuit breakers, bulkheads
- Session preference; if JWTs, rotate + revoke list
- Tenant isolation at DB layer
- Idempotency keys for unsafe POSTs
- Stampede prevention
- OpenTelemetry traces/metrics
- Distroless/minimal Docker images
- SBOM and vuln scanning in CI

### 5.4 Add-on: CODE_GUIDE_ADDON_TDD.md

**Mục đích**: **Tests written FIRST** (Red → Green → Refactor).

**Precedence**: TDD **overrides** hackathon/production/baseline testing rules.

#### Core Principle:

**Red → Green → Refactor loop**:
1. **Red**: Write failing test expressing behavior
2. **Green**: Implement minimal code to pass
3. **Refactor**: Improve design, tests stay green

#### Frontend TDD:

```tsx
test("shows total and updates on add", async () => {
  render(<MyWidget />);
  expect(screen.getByRole("status")).toHaveTextContent("0");

  await userEvent.click(screen.getByRole("button", {name: /add/i}));
  expect(screen.getByRole("status")).toHaveTextContent("1");
});
```

**Tools**: Vitest/Jest + React Testing Library + Playwright

#### Backend TDD:

```typescript
test("POST /api/orders returns 201 and order ID", async () => {
  const res = await request(app)
    .post("/api/orders")
    .send({ amount: 100 })
    .expect(201);

  expect(res.body.orderId).toBeDefined();
});
```

**Tools**: Vitest/Jest + Supertest + MSW

---

## VI. CẤU HÌNH VÀ WORKFLOW

### 6.1 `.meridian/config.yaml`

```yaml
# Project type affects which code guide add-on is loaded
project_type: standard    # hackathon | standard | production

# Optional: Test-Driven Development mode
tdd_mode: false           # true | false
```

**Project types**:
- **hackathon**: Nhanh, linh hoạt, cho prototypes
- **standard**: Cân bằng, cho hầu hết projects
- **production**: Nghiêm ngặt, cho production systems

**Precedence**: Baseline → project-type add-on → **TDD (if enabled; wins on test rules)**

### 6.2 `.meridian/prompts/agent-operating-manual.md`

Core system prompt định nghĩa:
- **Core Behavior**: Reactive, clarify then act, concise
- **Task Management**: Structure, backlog, status transitions
- **Documentation & Memory**: Khi nào update memory.jsonl
- **Code Quality Standards**: No compromises on security
- **Security & Privacy Floor**: Non-negotiable
- **Definition of Done**: Checklist đầy đủ
- **Version Control**: Conventional Commits

### 6.3 `.meridian/relevant-docs.md`

Danh sách docs phải đọc mỗi session:

```markdown
Always read these files before continuing your work:
- `.meridian/docs/architecture.md`
- `backend/DATABASE.md`
- `frontend/AUTH_FLOW.md`
```

Hooks tự động inject list này vào context.

### 6.4 `.meridian/memory.jsonl`

Append-only log của durable decisions:

```json
{"id":"mem-0001","timestamp":"2025-11-12T10:00:00Z","summary":"**Decision:** Use MSW for HTTP mocks...","tags":["testing","pattern"],"links":["TASK-001"]}
{"id":"mem-0002","timestamp":"2025-11-12T11:00:00Z","summary":"**Decision:** Prefer useCallback only after profiling...","tags":["performance","react"],"links":[]}
```

Claude đọc tự động mỗi startup. **Never edit manually!**

### 6.5 `.meridian/task-backlog.yaml`

Single source of truth cho task status:

```yaml
tasks:
  - id: TASK-001
    title: "Add pagination to orders API"
    priority: P1
    status: in_progress     # todo | in_progress | blocked | done
    path: ".meridian/tasks/TASK-001/"
```

**Status transitions**: `todo` → `in_progress` → `done` (hoặc `blocked` → `in_progress`)

---

## VII. TASK SYSTEM - CẤU TRÚC TASK

### 7.1 Task Folder Layout

```
.meridian/tasks/TASK-001/
├── TASK-001.yaml         # Brief (objective, requirements, risks)
├── TASK-001-plan.md      # Approved plan (frozen, amendments tracked)
└── TASK-001-context.md   # Progress notes, decisions, PRs
```

### 7.2 TASK-###.yaml (Brief)

Frozen sau khi tạo. List objective, requirements, constraints, risks.

```yaml
id: TASK-001
title: "Add cursor-based pagination to /api/orders"
status: todo
priority: P1

objective: >
  Implement cursor-based pagination endpoint for orders list.

requirements:
  - id: R1
    description: "Implement cursor pagination endpoint"
    acceptance_criteria: |
      - GET /api/orders?limit=10&cursor=xyz returns 10 items
      - Response includes next_cursor
    status: todo

deliverables:
  - Code: "server/routes/api/orders/pagination.ts"
  - Tests: "server/routes/api/orders/__tests__/pagination.test.ts"
  - Docs: "API.md" section on pagination

risks:
  - desc: Cursor encoding complexity
    mitigation: Use well-tested library, add unit tests
```

### 7.3 TASK-###-plan.md (Approved Plan)

**Frozen** sau user approval. Amendments tracked với timestamps.

```markdown
# Plan for TASK-001

## Approved Steps

1. Design cursor encoding (base64 timestamp:id)
2. Implement pagination logic
3. Create route handler
4. Write integration tests
5. Update API documentation

## Amendment [2025-11-12T14:30:00Z]
- Changed cursor encoding from offset to timestamp:id
  after discussion about pagination stability.
```

### 7.4 TASK-###-context.md (Progress Notes)

Timestamped log của decisions, blockers, PRs.

```markdown
# Context & Progress — TASK-001

## 2025-11-12T10:00:00Z
- Created task with approved plan
- Links: none yet

## 2025-11-12T11:30:00Z
- Implemented getPaginatedOrders() in services/orders.ts
- Added 8 integration tests
- MEMORY: Decided on base64(timestamp:id) for cursor stability
  → will add via memory-curator

## 2025-11-12T13:00:00Z
- Opened PR: https://github.com/user/repo/pull/123
```

**MEMORY flags**: Ghi `MEMORY: <insight>` trong context, sau đó gọi `memory-curator` skill.

---

## VIII. WORKFLOW HOÀN CHỈNH - TỪ REQUEST ĐẾN COMPLETION

### 8.1 Flow Diagram

```
┌─────────────────────────────────────────────────────────┐
│ 1. SESSION START (startup/clear)                       │
│    → claude-init.py                                    │
│    → Inject: manual + guides + memory + backlog       │
│    → Set: .needs-context-review flag                  │
│    → Claude: Read context, ask "what next?"           │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│ 2. USER DESCRIBES WORK (Plan mode)                     │
│    User: "I want to add pagination to orders API"     │
│    Claude: Proposes plan                              │
│    User: "Yes, that looks good"                       │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│ 3. EXIT PLAN MODE (Approve plan)                       │
│    → plan-approval-reminder.py                         │
│    → Block exit until task created                     │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│ 4. CREATE TASK (task-manager skill)                    │
│    Claude:                                             │
│    - Calls task-manager skill                         │
│    - create-task.py → TASK-001/                       │
│    - Fills TASK-001.yaml, -plan.md, -context.md       │
│    - Updates task-backlog.yaml                        │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│ 5. IMPLEMENTATION (Writing code)                       │
│    Claude:                                             │
│    - Follows CODE_GUIDE                               │
│    - If TDD: writes failing tests first               │
│    - Implements features                              │
│    - Updates TASK-context.md                          │
│    - Flags insights with MEMORY: markers              │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼ (if compaction happens)
┌─────────────────────────────────────────────────────────┐
│ 6. COMPACTION / RESUME                                 │
│    → session-reload.py                                 │
│    → Re-inject guides + memory + current task         │
│    → Set .needs-context-review flag                   │
│    Claude:                                             │
│    - Reviews re-injected context                      │
│    - Syncs task notes                                 │
│    - Continues work with full context restored        │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│ 7. COMPLETION & VERIFICATION                           │
│    Claude:                                             │
│    - Runs: tests, lint, build                         │
│    - Verifies: Definition of Done                     │
│    - Updates TASK-context.md with PR link             │
│    - Calls memory-curator for insights                │
│    - Updates task-backlog.yaml → done                 │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│ 8. STOP SESSION                                        │
│    → pre-stop-update.py                                │
│    → Block until task/memory/backlog updated           │
│    → Session stops, repo is clean                      │
└─────────────────────────────────────────────────────────┘
```

### 8.2 Context Preservation Qua Compaction

**Problem**: Sau compaction, token budget reset → mất context.

**Solution**: Hooks re-inject mọi thứ:

1. **On resume**: `session-reload.py` tự động inject:
   - agent-operating-manual.md
   - CODE_GUIDE.md + project add-ons
   - memory.jsonl (all entries)
   - task-backlog.yaml
   - Relevant docs
   - **Current task folder**

2. **Claude then**:
   - Reads all re-injected context
   - Updates task notes với "Session resume sync" entry
   - Continues work

3. **Result**: **Zero context loss**, luôn resume với full awareness.

---

## IX. DEFINITION OF DONE

Task chỉ đánh dấu `done` khi **TẤT CẢ** điều kiện sau true:

1. ✅ **Code compiles**: No build errors
2. ✅ **Tests pass**: `npm run test` green
3. ✅ **Lint pass**: `npm run lint` green
4. ✅ **Type check pass**: `npm run typecheck` green
5. ✅ **Tests added/updated**: New behaviors covered, critical paths tested
6. ✅ **Docs updated**: README snippets, API docs, inline comments
7. ✅ **No secrets/PII**: No tokens, keys, real emails in code/commits
8. ✅ **Security checks**: Safe auth patterns, input validation
9. ✅ **Accessibility**: Semantic HTML, labeled inputs, ARIA correct (if UI)
10. ✅ **Task files synced**:
    - TASK-###.yaml updated
    - TASK-###-plan.md amended if scope changed
    - TASK-###-context.md has final entry with PR link
    - task-backlog.yaml marked `done`
11. ✅ **Memory updated**: Durable insights added via memory-curator

---

## X. CÁC TÍNH NĂNG NỔI BẬT

### 10.1 Project Types (Linh Hoạt Theo Nhu Cầu)

| Aspect | Hackathon | Standard | Production |
|--------|-----------|----------|-----------|
| **Code quality** | Relaxed | Baseline | Strict |
| **Testing** | Minimal | Baseline | Deep |
| **TypeScript** | Basic | Strict | Exact optional |
| **Security** | Floor only | Good defaults | Very strict |
| **Performance** | Not optimized | Reasonable | Profiled |
| **Observability** | Console logs | Basic logging | OpenTelemetry |

### 10.2 TDD Mode - Tests First

Khi `tdd_mode: true`:
- **Overrides** tất cả testing rules (hackathon/production)
- **Mandatory**: Tests written first (Red → Green → Refactor)
- Works in ALL project types
- Ensures quality through test-driven design

### 10.3 Memory Persistence

- Append-only `memory.jsonl` (never edited manually)
- Auto-injected every session
- Searchable via jq
- Prevents repeated mistakes

### 10.4 Task Versioning & Amendments

- Plans frozen after approval
- Amendments tracked với timestamps
- Reason + user approval required for scope changes
- Full history preserved

### 10.5 Hook-Enforced Discipline

- **Can't skip** context review (post-compact-guard blocks tools)
- **Must create** task after plan approval (plan-approval-reminder blocks)
- **Must verify** clean state before stop (pre-stop-update blocks)
- **Always** re-inject context (session-reload hook)

---

## XI. VÍ DỤ THỰC TẾ - WORKFLOW HOÀN CHỈNH

### Scenario: Thêm Pagination vào Order API

#### Bước 1: Session Start

```
[SYSTEM - from claude-init.py]:
Read these files:
- .meridian/CODE_GUIDE.md
- .meridian/CODE_GUIDE_ADDON_HACKATHON.md (project_type: hackathon)
- .meridian/memory.jsonl
- .meridian/task-backlog.yaml

After reviewing, ask what you'd like to work on.
```

#### Bước 2: User Request (Plan Mode)

```
User: "I want to add cursor-based pagination to /api/orders.
       It should support cursor + limit parameters."

Claude: Proposes plan:
- Design cursor encoding (base64 timestamp:id)
- Implement database query with limit+1
- Add route handler with validation
- Write integration tests
- Update API docs

User: "Looks good, let's do it"
```

#### Bước 3: Exit Plan Mode → Auto Task Creation

```
[SYSTEM - from plan-approval-reminder.py]:
Plan approved! Create a task using task-manager skill.

Claude:
1. Calls: task-manager skill
2. Script creates: .meridian/tasks/TASK-001/
3. Claude fills:
   - TASK-001.yaml
   - TASK-001-plan.md
   - TASK-001-context.md
4. Updates task-backlog.yaml
```

#### Bước 4: Implementation

```
Claude (following CODE_GUIDE + hackathon addon):
1. Design cursor logic
2. Implement service: services/orders/pagination.ts
3. Create route: routes/api/orders/[...route].ts
4. Add tests: routes/__tests__/pagination.test.ts
5. Update docs: API.md

[In TASK-001-context.md]
## 2025-11-17T12:00:00Z
- Implemented pagination service
- Added 6 integration tests
- MEMORY: Decided on base64(timestamp:id) cursor
  → prevents pagination drift

## 2025-11-17T14:00:00Z
- Route handler complete, tests passing
- Opened PR: https://github.com/.../pull/456
```

#### Bước 5: Compaction (nếu conversation dài)

```
[SYSTEM - from session-reload.py]:
Conversation compacted. Re-reading context...
- agent-operating-manual.md ✓
- CODE_GUIDE.md + hackathon addon ✓
- memory.jsonl ✓
- task-backlog.yaml (TASK-001 in_progress) ✓
- TASK-001-context.md ✓

Claude: Reviewed. Continuing implementation...
```

#### Bước 6: Completion

```
Claude:
1. Run tests: ✅ 6/6 passing
2. Run lint: ✅ clean
3. Run build: ✅ builds
4. PR merged ✅

[Update TASK-001-context.md]
## 2025-11-17T16:00:00Z
- PR merged to main
- Updated API.md
- Task complete!

[Call memory-curator]
python3 .claude/skills/memory-curator/scripts/add_memory_entry.py \
  --summary "**Decision:** Use base64(timestamp:id) for pagination cursors..." \
  --tags api,pattern,database \
  --links "TASK-001 services/orders/pagination.ts"

[Update task-backlog.yaml]
- TASK-001: status → done
```

#### Bước 7: Stop

```
[SYSTEM - from pre-stop-update.py]:
Verify task/memory updates and clean state.

Claude: Everything updated, tests clean, ready to stop.
[Session ends, REPO IS CLEAN]
```

---

## XII. CẤU HÌNH NÂNG CAO

### 12.1 Custom Code Guides

Edit `.meridian/CODE_GUIDE.md` để thêm quy tắc project-specific:

```markdown
# PROJECT-SPECIFIC RULES

101) Use Drizzle ORM instead of Prisma
102) Store all dates as UTC timestamps with _at suffix
103) Use Vitest instead of Jest
```

Guides được auto-inject → Claude sẽ follow.

### 12.2 Relevant Docs Strategy

Maintain `.meridian/relevant-docs.md`:

```markdown
# Always Read These

## Architecture
- `.meridian/docs/database-schema.md`
- `.meridian/docs/api-contracts.md`

## Integration Guides
- `.meridian/docs/stripe-integration.md`
- `.meridian/docs/auth-flow.md`
```

Mỗi session, Claude auto-reads.

### 12.3 Memory Queries

Tìm insights từ memory.jsonl:

```bash
# All architecture decisions
jq -s '.[] | select(.tags != null and (.tags | index("architecture")))' \
  .meridian/memory.jsonl

# Entries for specific task
jq -s '.[] | select(.links != null and (.links | index("TASK-001")))' \
  .meridian/memory.jsonl

# Most recent 5
tail -5 .meridian/memory.jsonl | jq -s '.'

# Security-related
jq -s '.[] | select(.tags != null and (.tags | index("security")))' \
  .meridian/memory.jsonl
```

---

## XIII. BEST PRACTICES

### 13.1 Planning Mode Usage

- **Always use Plan Mode** cho non-trivial work
- Plan mode forces discussion → better planning
- Exiting triggers task creation (guardrail)
- One-off tiny fixes OK without tasks

### 13.2 Task Creation Discipline

- Create task **immediately** after plan approval
- Freeze plan (amendments require re-approval)
- Log decisions in context as you work
- Update backlog status regularly

### 13.3 Memory Entry Guidelines

**Don't**: "Add scroll indicator with 15px margin"
**Do**: "Prefer viewport-relative positioning over fixed margins in scroll containers"

- Only add memory if affects OTHER features
- Keep entries short (~6 lines)
- Link to relevant files

### 13.4 Context Preservation

- On compaction resume: **read re-injected context fully**
- Update task context với "Session resume sync" entry
- Don't skip .needs-context-review guardrail

### 13.5 Commit Messages

Follow Conventional Commits:

```
feat: add cursor-based pagination to orders API
fix: correct timezone handling in timestamps
refactor: extract pagination logic to service
test: add tests for edge cases
docs: update API documentation
```

Include **why**, not just what:

```
feat: add cursor-based pagination

Implement stable pagination using base64(timestamp:id) cursors.
Prevents drift when items inserted between pages.
Fixes #456.
```

---

## XIV. KHẮC PHỤC SỰ CỐ THƯỜNG GẶP

### Vấn đề: "Claude quên context sau compaction"

**Nguyên nhân**: Conversation quá dài, token reset.
**Giải pháp**: Hook `session-reload.py` tự động re-inject. Claude reads it.

### Vấn đề: "Task không được tạo sau plan approval"

**Nguyên nhân**: Quên gọi task-manager skill.
**Giải pháp**: Hook `plan-approval-reminder.py` blocks exit → buộc tạo task.

### Vấn đề: "Không nhớ dự định gì trong implementation"

**Nguyên nhân**: Không ghi lại trong context.md.
**Giải pháp**: Cập nhật `TASK-###-context.md` thường xuyên.

### Vấn đề: "Memory.jsonl quá lớn, chậm"

**Nguyên nhân**: Thêm quá nhiều entries nhỏ.
**Giải pháp**: Only add memory cho architectural decisions + patterns, không tactical details.

### Vấn đề: "Task plan thay đổi giữa implementation"

**Nguyên nhân**: Underestimated scope.
**Giải pháp**: Thêm "Amendment" section trong TASK-###-plan.md, cần user re-approval.

---

## XV. TÓM TẮT & QUICK REFERENCE

### Workflow Nhỏ Gọn

1. **Session Start** → Hooks inject guides + memory
2. **Describe Work** → Plan Mode → Claude proposes
3. **Approve** → Exit Plan → Task auto-created
4. **Implement** → Follow CODE_GUIDE
5. **Compaction** → Re-inject context → Continue
6. **Complete** → Verify DoD → Mark done
7. **Stop** → Hook verifies clean → End

### File Checklist

| File | Purpose | Edit By |
|------|---------|---------|
| `config.yaml` | Project type + TDD | User |
| `CODE_GUIDE.md` | Baseline rules | User/Claude |
| `CODE_GUIDE_ADDON_*.md` | Modifiers | User/Claude |
| `agent-operating-manual.md` | System prompt | User |
| `relevant-docs.md` | Required docs | User |
| `memory.jsonl` | Decisions | Claude (via script) |
| `task-backlog.yaml` | Task tracker | Claude |
| `TASK-###.yaml` | Task brief | Claude |
| `TASK-###-plan.md` | Approved plan | Claude |
| `TASK-###-context.md` | Progress log | Claude |

### Hook Event Map

| Trigger | Hook | Action |
|---------|------|--------|
| Session start | `claude-init.py` | Inject context |
| Session resume | `session-reload.py` | Re-inject context |
| Before tool use | `post-compact-guard.py` | Force review |
| Exit Plan Mode | `plan-approval-reminder.py` | Force task creation |
| Before stop | `pre-stop-update.py` | Force save |

### Skill Commands

```bash
# Create task
python3 $CLAUDE_PROJECT_DIR/.claude/skills/task-manager/scripts/create-task.py

# Add memory
python3 $CLAUDE_PROJECT_DIR/.claude/skills/memory-curator/scripts/add_memory_entry.py \
  --summary "..." \
  --tags tag1,tag2 \
  --links "TASK-001 path/to/file.ts"
```

---

## XVI. KẾT LUẬN

**Meridian** là framework zero-config giúp bạn:

- 🔒 **Bảo vệ context** qua compaction (no loss ever)
- 📋 **Enforce discipline** qua guardrails (can't skip steps)
- 🧠 **Scale knowledge** via memory.jsonl (no repeated mistakes)
- 🔧 **Adapt to project** via project types + add-ons
- ✅ **Keep repo clean** via structured tasks + DoD

**Không cần thay đổi cách chat** — Meridian hoạt động phía sau, ensuring every session is predictable, traceable, và complete.

---

**Tài liệu này bao gồm tất cả khía cạnh của Meridian. Sử dụng làm tham khảo để hiểu cấu trúc, cấu hình, và workflow hoàn chỉnh của hệ thống.**
