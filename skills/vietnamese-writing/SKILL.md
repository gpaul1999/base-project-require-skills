---
name: vietnamese-writing
description: When writing Vietnamese (chat, docs, HLD/PDF, code comments) about software, describe what the system concretely does instead of coining a Vietnamese word for an English concept. Use whenever the output is in Vietnamese and explains code, design, or system behavior.
---

# Writing Vietnamese: say what happens, don't translate the term

In Vietnamese text, describe what the code does. Never coin a Vietnamese word for an English concept.

## Core rule
An English abstraction is a signal to write the **concrete behavior**: who reads or writes what, how
many times, what the user sees. Do not look for a Vietnamese equivalent.

| Don't write | Write instead |
|---|---|
| có tác dụng phụ (side effect) | có ghi DB: chốt bill nếu …, nhả bill nếu … |
| tải gọi vendor (load) | số lần gọi vendor mỗi ngày |
| dòng ứng viên (candidate) | dòng cần xét |
| idempotent / vô hại (harmless) | message tới 2 lần thì lần sau không ghi gì |
| đẩy / publish message | gửi message |
| giãn cách, giới hạn tốc độ (throttle) | các message gửi cách nhau 1 giây |
| quét ngược, rải theo lô | đi theo id từ lớn xuống nhỏ, mỗi lô 200 dòng |
| lượt chạy hỏng | lượt chạy dừng |

## Keep as-is
- English words the team already says: consumer, topic, cursor, PK, retry, job, cron, flag, rollback.
- Code names in backticks (`inquire`, `PAID`, `WAY4_URL`) — never translate them.

## Documents for other people
Describe the system from the code only. Leave out the chat: decisions "đã chốt", dropped approaches,
branch names, and remarks that only make sense after the discussion.

## Before sending
Re-read every Vietnamese noun phrase you made up. If a reader would ask "là sao?", replace it with a
sentence about what happens.
