# AI Agent Skills — Base Project

Kho tổng hợp **quy tắc chung + skill cần thiết** cho AI coding agent (Claude Code, Codex, …).
Mục tiêu: một project mới chỉ cần *refer* tới repo này là có ngay bộ quy tắc và skill để bắt đầu.

## Import bằng 1 lệnh

Trong project bất kỳ, ra lệnh cho agent (ví dụ):

> "Import skills từ `<repo-url>` — đọc `skills/import-skills/SKILL.md` và làm theo."

Agent sẽ đọc skill [`import-skills`](skills/import-skills/SKILL.md), hỏi bạn chọn skill cần dùng, cài chúng
(vendored + MCP server, external toolkit), rồi ghi routing block vào `CLAUDE.md`/`AGENTS.md` của project.
Không cần bạn làm thủ công từng bước.

Agent tự nhận ra 1 trong 2 chế độ:
- **Init** (project mới) — tạo `CLAUDE.md` từ base + `DEVLOG.md`, rồi thêm skill.
- **Join** (project đã có) — đọc `CLAUDE.md`/`DEVLOG.md` có sẵn trước, **không đè** convention của project,
  chỉ bổ sung phần còn thiếu và mục skill.

Chi tiết: [`skills/README.md` → "Hai hướng dùng"](skills/README.md#hai-hướng-dùng-init-project-vs-join-existing-project).

## Cấu trúc

```
CLAUDE.md      # Quy tắc hành vi chung cho agent (think-before-coding, simplicity, surgical changes…)
DEVLOG.md      # Nhật ký thay đổi của chính repo này
README.md      # File này
skills/        # Mục skill — xem skills/README.md để biết cách tổ chức & danh mục
```

## Mục skill có 2 tầng

1. **Vendored skills** — skill nhỏ, standalone. Viết trực tiếp dạng `skills/<ten>/SKILL.md`
   (chuẩn Claude Code, có frontmatter `name` + `description`). Claude Code tự nạp; Codex đọc như markdown.
2. **External toolkits** — bộ skill lớn, có installer & phụ thuộc riêng (vd: gstack). **Không vendor** —
   chỉ tham chiếu trong catalog kèm hướng dẫn cài, để không drift so với upstream.

Danh mục đầy đủ: [`skills/README.md`](skills/README.md).

## Project mới "refer" tới repo này thế nào

### Claude Code
- **Vendored skills**: submodule repo này rồi symlink/copy từng thư mục trong `skills/` vào `.claude/skills/`
  (mỗi skill phải nằm ngay dưới `.claude/skills/<tên>/`). Chưa đóng gói plugin.
- **External toolkits**: cài theo lệnh trong catalog (từ fork đã pin; bộ nào cho chọn thì chỉ cài skill cần).

### Codex / agent khác
- Thêm repo này làm **git submodule**, rồi trong `AGENTS.md`/`CLAUDE.md` của project trỏ tới
  `CLAUDE.md` và thư mục `skills/` ở đây.

### Agent chọn skill nào & cài đặt
Xem [`skills/README.md` §0](skills/README.md#0-agent-chọn-skill-nào--cài-ra-sao): bảng **routing**
(ý định → skill), bảng **cài đặt**, và đoạn **wiring** dán sẵn vào `CLAUDE.md`/`AGENTS.md` của project mới.
