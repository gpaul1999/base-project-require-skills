---
name: import-skills
description: Bootstrap this base repo's agent skills into the CURRENT project, in one of two modes — init (new project: scaffold CLAUDE.md/DEVLOG.md from the base) or join (existing project: merge without overwriting its conventions) — pick the needed skills, install them, then write the routing block into the project's CLAUDE.md / AGENTS.md. Use when the user says "import skills from the base repo", "bootstrap agent skills", "set up skills from <repo>", or similar.
---

# Import skills from the base skills repo

Mục tiêu: wire catalog skill của repo này vào **project mà user đang làm việc**, để agent
tự dùng đúng skill về sau. Chạy khi user ra lệnh kiểu "import skills từ repo <url>".

## Các bước (agent tự thực thi)

1. **Đọc nguồn chân lý.** Mở `skills/README.md` của repo này — **§0** có bảng *routing* + bảng *cài đặt*
   authoritative và ghi chú từng skill. **Không** dùng lệnh/version từ trí nhớ; đọc từ đây để không lệch.
   (Nếu chưa có repo trên máy: clone nó, hoặc đọc raw file trên GitHub.)

2. **Nhận diện agent, project đích & chế độ (init / join).**
   - Claude Code → project dùng `CLAUDE.md` + `.claude/skills/`. Codex → `AGENTS.md`.
   - **Join** nếu project đã có code/commit hoặc đã có `CLAUDE.md`/`AGENTS.md` có nội dung. **Init** nếu
     repo trống/mới. Không chắc → hỏi user.
   - **Join: đọc `CLAUDE.md` + `DEVLOG.md` có sẵn TRƯỚC mọi thứ khác**, ghi nhận convention của họ (logging,
     commit/PR template, security, công cụ navigation) và skill họ đã có trong `.claude/skills/`.
   - Ghi nhận tín hiệu stack (app browser? đọc tài liệu? UI? marketing? code đụng bảo mật?) để gợi ý skill.

3. **Hỏi user chọn skill nào để import** (dùng `AskUserQuestion`, multiSelect) — liệt kê skill trong catalog
   kèm 1 dòng công dụng, tick sẵn cái khớp stack. **Join**: không đề xuất skill trùng chức năng với skill
   project đã có. **Chỉ import cái được chọn** (Simplicity First).

4. **Cài từng skill đã chọn** theo bảng cài đặt §0. **Hỏi xác nhận trước khi chạy** bất kỳ lệnh
   cài/mạng nào.
   - Vendored: copy thư mục skill vào `.claude/skills/`. Skill có MCP (`playwright-e2e`, `markitdown`) thì
     chạy thêm lệnh MCP của nó (`claude mcp add …`, `pip install …`).
   - External toolkit: chạy lệnh cài tương ứng.

5. **Ghi `CLAUDE.md` / routing block** theo chế độ (mẫu block ở §0):
   - **Init**: chưa có `CLAUDE.md` thì tạo từ base `CLAUDE.md` (§1–5) + tạo `DEVLOG.md`; rồi thêm mục
     `## Skills & toolkits` chỉ với skill đã chọn.
   - **Join**: **không đè, không sửa** mục nào có sẵn. Chỉ thêm phần base còn thiếu (đề xuất cho user duyệt
     trước) và mục `## Skills & toolkits`; có sẵn mục đó thì chỉ bổ sung dòng.

6. **Verify & báo cáo.** `claude mcp list` để xác nhận MCP đã thêm; liệt kê skill đã copy; xác nhận routing
   block. Báo user những gì đã cài + việc cần tự hoàn tất (vd `html-anything` phải `pnpm dev`).

## Rules
- Chỉ đụng vào skill user đã chọn; không cài dư.
- Không chạy lệnh cài/mạng khi chưa được user xác nhận.
- Lệnh cài đọc từ `skills/README.md §0`, không hardcode từ trí nhớ → luôn đồng bộ khi catalog đổi.
- **Ưu tiên nguồn fork + pin** nếu catalog đã cấu hình (mục §0 "Supply-chain") — cài từ fork của user tại
  tag/commit đã pin thay vì upstream `@latest`, để reproducible và tránh upstream biến mất/đổi bậy.
- **Join**: convention trong `CLAUDE.md` của project **thắng** base và thắng gợi ý của mọi skill khi mâu thuẫn.
  Không thay convention của họ bằng mặc định của base.
