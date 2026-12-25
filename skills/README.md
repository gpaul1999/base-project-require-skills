# Skills Catalog

Danh mục skill cho AI agent. Hai tầng: **Vendored skills** (viết trực tiếp ở đây) và
**External toolkits** (bộ lớn, chỉ tham chiếu + hướng dẫn cài).

---

## 0. Agent chọn skill nào & cài ra sao

Có **2 cơ chế kích hoạt**:
- **Vendored skills** → **agent TỰ chọn** theo `description` (miễn là file skill nằm trong skill-path của project).
- **External toolkits** → **KHÔNG auto**. Agent chỉ dùng nếu (a) đã **cài** từ nguồn, và (b) có **luật routing**
  trong `CLAUDE.md`/`AGENTS.md` của project (bảng dưới).

### Bảng routing — "khi user muốn … → dùng …"

| Ý định của user | Dùng | Loại | Cách kích hoạt |
|---|---|---|---|
| Chạy E2E test / automation browser / chụp screenshot | `playwright-e2e` | vendored | **Auto** theo description |
| Đọc nội dung file PDF/Word/Excel/PPT/ảnh/audio… | `markitdown` | vendored | **Auto** theo description |
| Chốt *"build gì & vì sao"*, product judgment, ship nhanh (Claude Code) | `gstack` | external | Lệnh `/office-hours`, `/plan-*`, `/ship`, `/retro` (skill gstack cũng tự kích hoạt được — xem Phân vai) |
| Triển khai feature có kỷ luật, spec→code (kể cả **Codex**) | `spec-kit` | external | Manual: `/speckit.specify → plan → tasks → implement` |
| Làm UI landing/portfolio/redesign "có gu" | `taste-skill` → `design-taste-frontend` | external | **Auto** theo description |
| Việc marketing/growth (CRO, copy, SEO, ads…) | `marketingskills` | external | **Auto** theo description (hoặc gọi `/cro`, `/copywriting`…) |
| Biến nội dung/dữ liệu → HTML/deck/social-card | `html-anything` | tool | Chạy app riêng (localhost) |
| Viết test trước / TDD unit | `mattpocock` → `tdd` | external | **Auto** theo description |
| Debug bug khó, bài bản (red→fix) | `mattpocock` → `diagnosing-bugs` | external | **Auto** theo description |
| Review nhánh / PR / code người khác (2 trục: Standards + Spec) | `mattpocock` → `code-review` | external | **Auto** theo description |
| Thiết kế module sâu / kiến trúc / domain model | `mattpocock` → `domain-modeling`, `codebase-design` | external | **Auto** theo description |
| Điều tra câu hỏi, có trích dẫn nguồn | `mattpocock` → `research` | external | **Auto** theo description |
| Xử lý git merge conflict theo intent | `mattpocock` → `resolving-merge-conflicts` | external | **Auto** theo description |
| Tự soát diff mình vừa viết, trước khi commit | `self-review` | vendored | **Auto** theo description |
| Viết HLD / design doc cho lead/PO duyệt | `write-hld` | vendored | **Auto** theo description |
| Viết tiếng Việt về code/hệ thống (chat, doc, comment) | `vietnamese-writing` | vendored | **Auto** theo description |
| Code đụng bảo mật (endpoint, input, SQL, auth, upload, secrets, IAM…) | `secure-coding` | external | **Auto** theo description |

### Phân vai khi nhiều skill cùng làm được 1 việc

Mọi skill đã cài đều **tự kích hoạt được** (gstack cả 59, marketingskills cả 46). Nên quy định sẵn ai làm việc gì
để agent không chạy 2 skill cho cùng một việc:

| Việc | Mặc định | Skill khác làm được — khi nào mới dùng |
|---|---|---|
| Tự soát diff mình vừa viết, trước commit | `self-review` | — |
| Review nhánh / PR / code người khác | mattpocock `code-review` | gstack `review` — chỉ trong luồng gstack (`/ship`) |
| Debug bug khó | mattpocock `diagnosing-bugs` | gstack `investigate` — chỉ trong luồng gstack |
| Test web app trên browser, chụp screenshot | `playwright-e2e` | gstack `qa` / `qa-only` / `browse` — chỉ trong luồng gstack |
| Bảo mật cho thay đổi đang viết / đang review | `secure-coding` | gstack `cso` — audit bảo mật **cả repo**, chỉ khi user gọi riêng |
| UI landing/portfolio/redesign | taste-skill `design-taste-frontend` | gstack `design-*` — chỉ trong luồng gstack. mattpocock `prototype`: **không cài** |
| Từ ý tưởng → spec → tasks | `spec-kit` | gstack `spec` / `/office-hours` — chỉ trong luồng gstack. **Không** chạy 2 pipeline cho cùng 1 feature |
| HLD để lead/PO duyệt | `write-hld` | gstack `document-generate` / `document-release` = tài liệu cho code/release, mục đích khác |
| Nội dung → HTML/deck đẹp | `html-anything` | taste-skill = code UI trong project, việc khác |

**Luật chung**: đang chạy theo luồng của gstack (`/office-hours` → … → `/ship` → `/retro`) thì dùng skill của gstack
cho trọn luồng; ngoài luồng đó dùng cột "Mặc định". `CLAUDE.md` của project có quy định khác thì theo project.

**Dùng chung được, không tranh nhau** (mỗi cái lo một khía cạnh): `vietnamese-writing` đi kèm bất kỳ skill nào
khi output là tiếng Việt (vd `write-hld` lo cấu trúc HLD, `vietnamese-writing` lo cách viết); `self-review` +
`secure-coding` khi diff đụng bảo mật (self-review soát cả diff, secure-coding soi lỗi bảo mật theo stack).

### Bảng cài đặt

Nguồn đã **fork về `gpaul1999/*` + pin** (xem mục Supply-chain). Package MS pin version.

| Skill | Cài |
|---|---|
| `playwright-e2e` | `claude mcp add playwright npx @playwright/mcp@0.0.77` |
| `markitdown` | `pip install markitdown-mcp==0.0.1a4` + `claude mcp add markitdown markitdown-mcp` |
| `gstack` | `git clone …/gpaul1999/gstack ~/.claude/skills/gstack && ./setup` |
| `spec-kit` | `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git` |
| `taste-skill` | `npx skills add https://github.com/gpaul1999/taste-skill --skill "design-taste-frontend"` (chỉ skill chính) |
| `marketingskills` | `npx skills add gpaul1999/marketingskills` |
| `html-anything` | `git clone …/nexu-io/html-anything && pnpm i && pnpm -F @html-anything/next dev` |
| `mattpocock` | Chỉ 7 skill ✅, mỗi skill 1 lệnh `npx skills add https://github.com/gpaul1999/skills --skill "<tên>"` (vòng lặp sẵn ở mục mattpocock) |
| `secure-coding` | `npx skills add gpaul1999/secure-coding-skill` (project-local → `.claude/skills/`; thêm `-g` để cài global) |

*(Lệnh chi tiết + lưu ý ở từng mục bên dưới. Yêu cầu: đã fork sang `gpaul1999` — xem Supply-chain.)*
`self-review`, `write-hld`, `vietnamese-writing`, `import-skills` là markdown thuần — **không cần cài**, chỉ cần nằm trong `.claude/skills/`.

### Supply-chain: fork + pin (chống repo biến mất / đổi bậy)

External toolkit là repo bên thứ ba → có thể **chuyển private, bị xoá, đổi license, hoặc push update
hỏng/độc hại**. Phòng vệ:

- **License MIT/Apache-2.0 không thu hồi được** với bản đã fork → **fork ngay** là khoá quyền dùng bản đó vĩnh viễn.
- **Fork thôi chưa đủ — phải PIN** 1 tag/commit đã review, vì fork sync theo upstream vẫn có thể kéo về bản xấu.
  `npx skills add @latest` / `git clone` HEAD = nuốt bất cứ thứ gì upstream đang có.

Đã fork về `gpaul1999/*` và pin mốc dưới đây. **Fork chưa sync = snapshot đóng băng tại mốc pin** →
tự động reproducible, không lệ thuộc upstream.

| Toolkit | Upstream | Fork (đang dùng) | Mốc pin |
|---|---|---|---|
| `marketingskills` | `coreyhaines31/marketingskills` | `gpaul1999/marketingskills` | commit **`30dbd7f`** (fork chỉ copy main, không kèm tag `v2.6.0`) |
| `gstack` | `garrytan/gstack` | `gpaul1999/gstack` | commit **`11de390`** |
| `taste-skill` | `leonxlnx/taste-skill` | `gpaul1999/taste-skill` | commit **`06d6028`** |
| `mattpocock` | `mattpocock/skills` | `gpaul1999/skills` | commit **`8b78b53`** (mới hơn tag `v1.2.3` vài commit) |
| `secure-coding` | `securityreviewai/secure-coding-skill` | `gpaul1999/secure-coding-skill` | commit **`b5ba80e`** (chưa có release) |
| `spec-kit` | `github/spec-kit` | *(chưa fork — org lớn, tuỳ chọn)* | tag release |
| `html-anything` | `nexu-io/html-anything` | *(chưa fork — org, tuỳ chọn)* | tag/commit |
| `playwright-e2e` | `@playwright/mcp` (npm) | — không cần fork | pin **`@0.0.77`** |
| `markitdown` | `markitdown-mcp` (pip) | — không cần fork | pin **`==0.0.1a4`** |

**Lệnh fork (chạy 1 lần — bắt buộc trước khi lệnh cài ở trên hoạt động):**
```bash
gh repo fork coreyhaines31/marketingskills --clone=false   # gpaul1999/marketingskills @ 30dbd7f
gh repo fork garrytan/gstack               --clone=false   # gpaul1999/gstack          @ 11de390
gh repo fork leonxlnx/taste-skill          --clone=false   # gpaul1999/taste-skill     @ 06d6028
gh repo fork mattpocock/skills             --clone=false   # gpaul1999/skills          @ 8b78b53
gh repo fork securityreviewai/secure-coding-skill --clone=false   # gpaul1999/secure-coding-skill @ b5ba80e
```
Mốc pin (đã verify — mỗi fork đóng băng tại main HEAD của nó; GitHub fork không copy tag nên pin theo commit):
`gstack=11de390be1be6849eb9a15f91ff4922dd16c589a`, `taste-skill=06d6028b5c623016c59ce8536f578e5a1127b499`,
`marketingskills=30dbd7f793b86f0ec2f007757b333afac93c24db` (mới hơn tag `v2.6.0`),
`mattpocock=8b78b531ab965735c5dc74f6f7a219e1e37326df` (mới hơn tag `v1.2.3`),
`secure-coding=b5ba80ee1d77967a892477b5af4029fe3af7947e`. Muốn đúng release thì push tag sang fork thủ công.

**Quan trọng — đừng bấm "Sync fork"** cho tới khi bạn đã review & muốn cập nhật; giữ fork nguyên = giữ pin.
Muốn cứng hơn nữa: sau fork, tạo branch/tag đóng băng đúng SHA rồi cài từ đó. Review nội dung skill (gstack,
taste-skill là owner cá nhân) trước khi tin dùng — skill là chỉ thị agent sẽ chạy.

### Hai hướng dùng: Init project vs Join existing project

| | **Init** — project mới | **Join** — project đã có |
|---|---|---|
| `CLAUDE.md` | Copy base `CLAUDE.md` (§1–5) làm nền + tạo `DEVLOG.md`. Thêm convention riêng **khi dự án hình thành**. | **Không đè.** Đọc `CLAUDE.md` + `DEVLOG.md` có sẵn trước. Chỉ **merge** phần base còn thiếu vào; giữ nguyên mọi mục của họ. |
| Convention (logging, commit/PR template, security, navigation code) | Tự lập, ghi vào `CLAUDE.md` của project. | **Theo của họ.** Không thay bằng mặc định của base. |
| Skill | Chọn theo stack *dự định*. | Chỉ cài skill **khớp stack hiện có**; project đã có skill cùng chức năng thì giữ bản của họ. |
| Kỷ luật ưu tiên | `import-skills` → scaffold sạch. | `self-review` + §3 Surgical: đọc declaration trước khi sửa, theo style sẵn có, diff nhỏ. |

**Tách lớp**: base (`CLAUDE.md` §1–5 + skill phổ quát như `self-review`, `write-hld`, `vietnamese-writing`)
áp cho **cả hai** hướng. **Convention dự án** (logging lib, PR template, format commit, công cụ navigation,
security reference theo stack) thuộc `CLAUDE.md` **của từng project** — init thì tự viết, join thì theo cái
có sẵn. Không đưa convention riêng của một dự án vào base.

### Wire vào project (cả hai hướng)

1. **Đưa vendored skills vào tầm với của agent**: submodule repo này (`git submodule add <repo-url> .agent-skills`)
   rồi symlink/copy các thư mục cần dùng trong `skills/` vào `.claude/skills/` — hoặc copy trực tiếp.
   *Join*: bỏ qua skill mà project đã có bản riêng.
2. **Cài external toolkit** cần dùng theo bảng cài đặt (chỉ cài cái dự án thực sự dùng — *Simplicity First*).
3. **Dán đoạn sau vào `CLAUDE.md` (Claude Code) hoặc `AGENTS.md` (Codex) của project** để agent biết routing
   (*Init*: thêm mới; *Join*: thêm mục `## Skills & toolkits`, không sửa mục khác):

   ```markdown
   ## Skills & toolkits
   Tuân theo bộ quy tắc & bảng routing tại <repo-url>/skills/README.md.
   - E2E test / browser / screenshot → skill `playwright-e2e` (auto).
   - Đọc file PDF/Office/ảnh/audio → skill `markitdown` (auto).
   - Product planning / ship / retro → toolkit `gstack` (nếu đã cài): /office-hours, /plan-*, /ship, /retro.
   - Spec-driven implement (kể cả Codex) → `spec-kit`: /speckit.*.
   - UI landing/portfolio có gu → `taste-skill`. Marketing/growth → `marketingskills` (/cro, /copywriting…).
   - Content → HTML/deck → chạy `html-anything`.
   - Coding discipline (TDD, debug, review code, thiết kế module, research, merge conflict) → `mattpocock`
     (nhóm: tdd, diagnosing-bugs, code-review, domain-modeling, codebase-design, research, resolving-merge-conflicts).
     Chỉ cài 7 skill đó; không cài nhóm spec-pipeline (to-spec/to-tickets/implement…) và `prototype`.
   - Nhiều skill cùng làm được 1 việc → theo bảng "Phân vai" trong catalog: trong luồng gstack dùng skill
     gstack, ngoài luồng dùng mặc định (vd review PR → mattpocock `code-review`, test browser → `playwright-e2e`).
   - Trước khi commit thay đổi không tầm thường → `self-review` (auto, 3 bảng A/B/C).
   - Viết HLD/design doc → `write-hld` (auto). Viết tiếng Việt về code → `vietnamese-writing` (auto).
   - Code đụng bảo mật (endpoint, input, SQL, auth, upload, secrets, IAM) → `secure-coding`.
   Chỉ dùng toolkit đã được cài; nếu chưa cài mà cần, báo user cài trước.
   ```

---

## Vendored skills

Mỗi skill là 1 thư mục `skills/<ten>/SKILL.md` với frontmatter tối thiểu:

```yaml
---
name: ten-skill
description: Mô tả NGẮN, rõ, có trigger — Claude Code dựa vào đây để quyết định khi nào kích hoạt skill.
---
```

Nội dung thân skill: cô đọng, actionable (đúng tinh thần *Simplicity First* trong `CLAUDE.md`).

| Skill | Mô tả | Phase |
|-------|-------|-------|
| [`import-skills`](import-skills/SKILL.md) | Bootstrap catalog này vào project hiện tại: cài skill đã chọn + ghi routing block | Setup |
| [`playwright-e2e`](playwright-e2e/SKILL.md) | E2E testing & browser automation qua Playwright MCP, có chụp screenshot làm bằng chứng | Test / QA |
| [`markitdown`](markitdown/SKILL.md) | Chuyển PDF/Word/Excel/PPT/ảnh/audio/HTML… thành Markdown (MarkItDown MCP) để agent đọc được | Đọc tài liệu |
| [`self-review`](self-review/SKILL.md) | Soát lại diff của mình trước khi commit: 3 bảng A (dữ liệu ngoài & null) / B (error paths) / C (check bị nới lỏng) | Review |
| [`write-hld`](write-hld/SKILL.md) | Viết HLD cho lead/PO quyết trong 5–10 phút; chi tiết implementation để vào PR | Thiết kế / Doc |
| [`vietnamese-writing`](vietnamese-writing/SKILL.md) | Viết tiếng Việt: tả hành vi cụ thể, không dịch thuật ngữ tiếng Anh | Doc |

---

## External toolkits (tham chiếu, không vendor)

Bộ skill lớn có installer/phụ thuộc riêng. Project cài từ **fork đã pin** (xem Supply-chain), không cài
bản mới nhất của upstream. Bộ nào cho chọn skill thì **chỉ cài skill cần dùng** (`--skill`) để không thừa.

### gstack — AI Software Factory

- **Nguồn**: fork `https://github.com/gpaul1999/gstack` @ `11de390` (upstream `garrytan/gstack`) · License **MIT**
- **Là gì**: Toolkit biến Claude Code thành "virtual engineering team" — **59 skill tại bản pin** (đều tự
  kích hoạt được) phủ trọn vòng đời sản phẩm: **think → plan → build → review → test → ship → reflect**.
  Nhiều skill trùng việc với skill khác trong catalog (review, debug, QA, security, design, spec) →
  theo bảng **Phân vai** ở §0.
- **Dùng ở phase nào**: **Xây dựng tính năng sản phẩm** (planning, review, QA, ship, retro) —
  KHÔNG phải coding thuần. Gọi khi bắt đầu một feature/sprint, cần challenge ý tưởng, review kiến trúc,
  hoặc chuẩn hoá quy trình ship & retro.
- **Skill/command tiêu biểu**:
  - Think: `/office-hours` (challenge giả định sản phẩm bằng câu hỏi forcing)
  - Plan: `/plan-ceo-review`, `/plan-eng-review`, `/plan-design-review`
  - Review/QA: `/review`, `/codex`, `/qa`, `/cso` (security)
  - Ship: `/ship`, `/land-and-deploy`, `/document-release`
  - Reflect: `/retro`, `/learn`
  - Safety/automation: `/careful`, `/freeze`, `/guard`, `/autoplan`, `/browse`
- **Cài (global, từ fork đã pin)**:
  ```bash
  git clone --single-branch --depth 1 https://github.com/gpaul1999/gstack.git ~/.claude/skills/gstack \
    && cd ~/.claude/skills/gstack && ./setup
  ```
  Chia sẻ trong team: `./setup --team` (bootstrap project, không vendor file, không drift version).
- **Lưu ý**: mỗi `SKILL.md` của gstack phụ thuộc `lib/`, `scripts/`, section-files nội bộ →
  **không copy lẻ**; cài nguyên toolkit như trên.

### spec-kit — Spec-Driven Development

- **Nguồn**: https://github.com/github/spec-kit (GitHub) · Open-source
- **Là gì**: Toolkit cho **Spec-Driven Development** — viết spec trước, rồi sinh plan → tasks →
  implement một cách có hệ thống và **truy vết được**. Agent-agnostic: hỗ trợ **30+ AI agent**
  (Claude Code, Codex/Copilot, Cursor, Gemini…).
- **Dùng ở phase nào**: **Triển khai feature có kỷ luật** — khi cần spec rõ ràng, artifact bền vững,
  hoặc khi làm với **Codex/agent khác** (gstack chỉ chạy Claude Code).
- **Command tiêu biểu**: `/speckit.constitution` → `/speckit.specify` → `/speckit.plan` →
  `/speckit.tasks` → `/speckit.implement` → `/speckit.converge` (phụ: `/speckit.clarify`,
  `/speckit.analyze`, `/speckit.checklist`).
- **Artifact sinh ra**: `constitution.md`, `spec.md`, `plan.md`, `tasks.md`.
- **Cài** (cần `uv` + Python 3.11+):
  ```bash
  uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
  specify init my-project        # thêm --ai claude / --ai codex tuỳ agent; xem `specify integration list`
  ```

### taste-skill — UI "có gu" (anti-slop frontend)

- **Nguồn**: fork `https://github.com/gpaul1999/taste-skill` @ `06d6028` (upstream `leonxlnx/taste-skill`) · License **MIT**
- **Là gì**: Toolkit design giúp agent tạo **UI có gu, không bị templated/slop** — layout, typography,
  motion, spacing mạnh hơn. **13 skill** tại bản pin, đều tự kích hoạt: skill chính `design-taste-frontend` (v2)
  + bản cũ `design-taste-frontend-v1` + các phong cách (`high-end-visual-design`, `minimalist-ui`,
  `industrial-brutalist-ui`, `gpt-taste`, `stitch-design-taste`, `redesign-existing-projects`) + sinh ảnh
  (`imagegen-frontend-*`, `brandkit`, `image-to-code`) + `full-output-enforcement`.
- **Dùng khi nào**: **lúc thiết kế/triển khai UI** — landing page, portfolio, redesign; muốn UI trông
  chủ đích và tinh tế hơn. Có 3 "dial" chỉnh: Design Variance, Motion Intensity, Visual Density.
- **⚠ Scope giới hạn**: chỉ landing/portfolio/redesign. **KHÔNG** hợp cho dashboard, data table,
  mobile native, realtime collab UI — đừng gọi skill này cho mấy loại đó.
- **Cài / dùng** (từ fork đã pin) — **chỉ skill chính**:
  ```bash
  npx skills add https://github.com/gpaul1999/taste-skill --skill "design-taste-frontend"
  ```
  **Không cài cả bộ**: 13 skill cùng tự kích hoạt sẽ tranh nhau — v1 và v2 cùng lúc, nhiều phong cách cùng
  nhắm landing page, và `full-output-enforcement` tự nhận "dùng cho mọi task cần output đầy đủ" nên bật cả khi
  đang code việc khác. Cần thêm thì cài **từng cái** có chủ đích (vd 1 phong cách, hoặc `imagegen-frontend-web`
  khi cần sinh ảnh thiết kế), giữ nhiều nhất 1 skill phong cách.
- **Lưu ý**: skill rất dài (~15k từ) và đang được maintain (v2 experimental) → **tham chiếu/cài từ nguồn**,
  không copy verbatim vào repo này để tránh drift.

### marketingskills — bộ skill marketing (CRO, copy, SEO, growth)

- **Nguồn**: fork `https://github.com/gpaul1999/marketingskills` @ `30dbd7f` (upstream `coreyhaines31/marketingskills`, ~36k★) · License **MIT**
- **Là gì**: **46 skill marketing** (tại bản pin) — CRO/onboarding/paywall, copywriting/cold-email/social, SEO/AI-search/
  programmatic SEO, ads, analytics/A-B test, churn, pricing, launch, RevOps… Mọi skill đọc chung file nền
  `product-marketing.md` trước khi chạy.
- **Dùng khi nào**: cần agent làm **việc marketing/growth** — tối ưu landing, viết copy/email, audit SEO,
  lên plan launch, pricing… (gọi trực tiếp "optimize this landing page" hoặc `/cro`, `/copywriting`).
- **Cài / dùng** (từ fork đã pin `30dbd7f`):
  ```bash
  npx skills add gpaul1999/marketingskills     # kéo main của fork = 30dbd7f (đã đóng băng)
  ```
- **Đã cân nhắc phương án khác**: `alirezarezvani/claude-skills` (19.9k★ nhưng là kho tạp 18 domain, marketing
  chỉ 48/354 skill — không curate riêng), `kostja94/marketing-skills` (701★, breadth lớn nhưng ít validate).
  → coreyhaines31 là bản **thuần marketing, adoption cao nhất, tác giả domain-expert** ⇒ chọn.

### html-anything — content → HTML đẹp (tool, không phải skill)

- **Nguồn**: https://github.com/nexu-io/html-anything · License **Apache-2.0** · 7.5k★ (team Open Design)
- **Là gì**: **Web app local-first** ("agentic HTML editor") — gọi CLI agent có sẵn (`claude`, `codex`…) để
  biến **Markdown/CSV/JSON/SQL/text → HTML single-file** đẹp, ship-ready. **Không phải SKILL.md/skill library** —
  là công cụ để *chạy*, không auto-load như các skill khác.
- **Dùng khi nào**: cần biến nội dung/dữ liệu thành **HTML/deck/social-card/office-doc** trau chuốt nhanh
  (75 template qua 9 surface, export HTML/PNG).
- **⚠ Lưu ý**: design constraint **CJK-first** (font Trung/Nhật/Hàn), export nhắm nhiều nền tảng social TQ
  (WeChat/Weibo/Xiaohongshu/Zhihu) → tối ưu cho ngữ cảnh CJK.
- **Chạy**:
  ```bash
  git clone https://github.com/nexu-io/html-anything && cd html-anything
  pnpm install && pnpm -F @html-anything/next dev      # → http://localhost:3000
  ```
- **Phân biệt với `taste-skill`**: `taste-skill` = *code UI trong project cho có gu*; `html-anything` =
  *app riêng để sinh HTML/deck từ nội dung*. Bổ trợ nhau, không thay thế.

### mattpocock — kỷ luật engineering (tầng coding)

- **Nguồn**: fork `https://github.com/gpaul1999/skills` @ `8b78b53` (upstream `mattpocock/skills`, Matt Pocock) · License **MIT**
- **Là gì**: Bộ **35 skill** (tại bản pin) về **kỷ luật engineering khi code với AI**. Lấp đúng tầng
  *coding discipline* mà bộ hiện tại thiếu (gstack lo product, spec-kit lo spec→plan).
- **✅ Chỉ cài 7 skill lấp gap** (đã lọc để không thừa):
  - `tdd` — red→green→refactor, viết test trước.
  - `diagnosing-bugs` — vòng lặp debug bài bản cho bug khó.
  - `code-review` — review 2 trục (Standards + Spec) qua sub-agent song song.
  - `domain-modeling` + `codebase-design` — dựng domain model, thiết kế module sâu / interface nhỏ.
  - `research` — điều tra câu hỏi theo primary source, xuất Markdown có trích dẫn.
  - `resolving-merge-conflicts` — gỡ git conflict theo intent, từng hunk.
- **⛔ Không cài** (trùng việc với tool khác):
  `to-spec`, `to-tickets`, `wayfinder`, `implement`, `triage` → **spec-kit** đã lo pipeline spec→plan→tasks→implement.
  `prototype` → đã có `taste-skill`/`html-anything` (skill này **tự kích hoạt**, cài vào là tranh việc UI).
- **Cài / dùng** (từ fork đã pin) — **chỉ 7 skill**, mỗi skill 1 lệnh:
  ```bash
  for s in tdd diagnosing-bugs code-review domain-modeling codebase-design research resolving-merge-conflicts; do
    npx skills add https://github.com/gpaul1999/skills --skill "$s"
  done
  ```
- **Phụ thuộc (đã kiểm tại bản pin)**: 7 skill này **đứng riêng được**. `CONTEXT.md` chỉ đọc nếu có
  (`domain-modeling` tạo ra nó). `tdd` chỉ dẫn sang `code-review`/`codebase-design` (đều nằm trong 7 skill).
  `code-review` cần biết issue tracker cho trục *Spec*: nếu thiếu `docs/agents/issue-tracker.md` nó gợi ý
  chạy `/setup-matt-pocock-skills`. Cần trục Spec thì cài thêm skill đó (chỉ chạy khi gõ lệnh, không tự kích hoạt).
- Cài cả bộ thì có **15 skill tự kích hoạt** — ngoài 7 skill trên còn 8 skill khác (`prototype`, `wizard`,
  `grilling`, `writing-for-agents`, `git-guardrails-claude-code`, `setup-pre-commit`, `migrate-to-shoehorn`,
  `scaffold-exercises`) → dễ tranh việc. Đó là lý do cài chọn lọc.

### secure-coding — bảo mật khi viết/review code

- **Nguồn**: fork `https://github.com/gpaul1999/secure-coding-skill` @ `b5ba80e` (upstream
  `securityreviewai/secure-coding-skill`) · License **MIT**
- **Là gì**: 1 skill `secure-coding` + **thư mục `references/` theo stack** (15 stack: Java Spring, Django,
  Flask, FastAPI, Rails, React, Vue, Angular, Go, ASP.NET, C, C++, TypeScript, C#, Terraform). Agent chỉ
  đọc reference của stack đang làm.
- **Dùng khi nào**: endpoint mới, xử lý user input, query SQL, auth/authz, CORS/cookie/header, upload file,
  gọi URL ngoài (SSRF), deserialize, secrets/crypto, IAM/security group (Terraform), review PR đụng bảo mật.
  Description rất rộng → **tự kích hoạt** cả khi user không nói "security".
- **Cài / dùng** (từ fork đã pin):
  ```bash
  npx skills add gpaul1999/secure-coding-skill        # project-local (.claude/skills/)
  npx skills add gpaul1999/secure-coding-skill -g     # global
  ```
  *Join project*: có thể bỏ bớt reference của stack không dùng — không bắt buộc, vì skill vốn chỉ nạp
  reference khớp stack (bước "Load only the relevant reference file(s)" trong SKILL.md).
- **⚠ Thứ tự ưu tiên**: `CLAUDE.md` của project **thắng** gợi ý của skill khi mâu thuẫn — vd. project
  chọn logging lib khác cái skill nhắc tới; không tự thêm timeout / size limit / rate limit mà skill gợi ý
  nếu user chưa duyệt.

### gstack vs spec-kit — chọn cái nào?

Không phải chọn 1 — hai bộ khác trọng tâm & khác agent. Chồng lấn ở khúc `spec → plan → tasks` (gstack cũng có
skill `spec` riêng); **đừng chạy cả hai pipeline cho cùng một feature**.

| Nhu cầu | Dùng |
|---|---|
| Chốt *"nên build gì & vì sao"*, product judgment, ship nhanh (Claude Code) | **gstack** (`/office-hours` …) |
| Triển khai có kỷ luật, spec/artifact bền vững, truy vết | **spec-kit** |
| Đang dùng **Codex / agent không phải Claude Code** | **spec-kit** (gstack không hỗ trợ) |
| Feature lớn, muốn kết hợp | gstack `/office-hours` → spec-kit `/speckit.specify → … → implement` |

---

## Orchestration nâng cao (tuỳ chọn — CHƯA thuộc core)

**`harness`** (`revfactory/harness`, Apache-2.0, ~8.8k★) — *meta-skill Layer 3*: phân tích domain →
thiết kế "agent team" → sinh agent/skill vào `.claude/agents/` & `.claude/skills/`, theo 6 pattern
(pipeline, fan-out, supervisor, producer-reviewer, expert-pool, hierarchical).

- **Vị trí**: ngồi **TRÊN** các toolkit thực thi. `harness` lo *"ai phối hợp & thế nào"*; gstack/spec-kit/
  mattpocock lo *"làm gì"*. Cách kết hợp hợp lý: **harness (điều phối) → gstack/spec-kit/mattpocock (thực thi)**.
- **Khi nào cân nhắc**: việc lớn, nhiều agent song song, chạy dài, cần cấu trúc team rõ. Project khởi đầu
  bình thường **không cần** — để gọn (*Simplicity First*).
- **⚠ Nếu dùng**: (1) **chồng khái niệm "team" với gstack** (gstack đã mô phỏng eng team) → phân vai rõ,
  đừng để 2 mô hình team đá nhau; (2) harness **sinh file** vào `.claude/` → coi chừng đè skill vendored /
  toolkit đã cài.
- **Trạng thái**: chỉ ghi nhận làm đường nâng cấp. Chưa fork/pin, chưa route mặc định. Khi nào thực sự cần
  orchestration đa agent thì mới cân nhắc đưa lên thành external toolkit đầy đủ.
