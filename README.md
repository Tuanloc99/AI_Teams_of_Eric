# Solo Dev AI Team (`solo-dev-team`)

Plugin đội ngũ AI 4 vai trò dùng lại cho nhiều dự án trên **Google Antigravity**, thiết kế theo kiến trúc **2 lớp** và chế độ **Auto-Orchestrator (v1.1.0)** để bạn chỉ cần trao đổi tự nhiên với 1 AI duy nhất mà vẫn tối ưu token và tận dụng hiệu quả gói Google AI Pro.

## 1. Cơ chế Auto-Orchestrator & Cấu trúc đội ngũ (Lớp 1 — Dùng chung)

Từ bản **v1.1.0**, Agent chính mặc định đóng vai **Tech Lead / Orchestrator**:
- **Việc nhỏ** (hỏi đáp nhanh, sửa 1–2 dòng): tự xử lý trực tiếp, không tạo subagent để tránh tốn token.
- **Dự án / tính năng mới**: tự động điều phối theo luồng `researcher` (subagent `flash`/`flash_lite`) → `architect` (chốt `SPEC.md` tại **1 Checkpoint** để bạn duyệt) → `builder` (code + test từng milestone) → `qa-reviewer` (chạy kiểm thử & soát lỗi).
- Bạn vẫn có thể gọi trực tiếp tên từng skill (`architect`, `researcher`, `builder`, `qa-reviewer`) bất cứ lúc nào nếu muốn.

| Thành viên | Vai trò | Mục tiêu tối ưu token |
| :--- | :--- | :--- |
| `architect` | Chốt bài toán, giới hạn MVP 3–5 ngày, viết `SPEC.md` | Ngăn code lan man, chốt scope trước khi tốn token thực thi |
| `researcher` | Tra cứu thư viện, API, datasheet, tìm kiếm codebase | Chạy subagent model nhẹ (`flash`/`flash_lite`), trả tóm tắt < 30 dòng |
| `builder` | Code từng milestone theo `SPEC.md`, viết test, ưu tiên script | Diff tối giản, tách task phụ sang Google Jules chạy nền trên cloud |
| `qa-reviewer` | Chạy test, rà soát lỗi/bảo mật/sandbox, kiểm tra UI qua Browser | Chỉ báo cáo Pass/Fail & lỗi cụ thể theo `file:line` |

- `rules/AGENTS.md`: Luật Orchestrator luôn bật (tự động điều phối, phân tầng model, cách ly ngữ cảnh, dùng script thay LLM, nhắc `/compact`).
- `templates/`: Bộ mẫu `AGENTS.template.md` và `SPEC.template.md` để khởi tạo nhanh Lớp 2 cho mỗi dự án mới.

## 2. Kích hoạt Plugin vào Antigravity (trên Windows)

Vì repo nguồn đặt tại `D:\01.Work\03.AI\solo-dev-team`, bạn tạo một **Directory Junction** để Antigravity nhận diện plugin toàn cục mà mọi chỉnh sửa vẫn nằm gọn trong repo Git của bạn (chạy 1 lần trong PowerShell):

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.gemini\config\plugins" | Out-Null
New-Item -ItemType Junction -Path "$env:USERPROFILE\.gemini\config\plugins\solo-dev-team" -Target "D:\01.Work\03.AI\solo-dev-team"
```

Sau khi tạo Junction, khởi động phiên trò chuyện mới trong Antigravity — plugin và 4 skill sẽ tự động nạp.

## 3. Quy trình bắt đầu một công cụ / dự án mới (Lớp 2)

1. Tạo thư mục dự án mới (ví dụ `D:\01.Work\03.AI\my-new-tool\`) và bật **Terminal Sandbox** trong Antigravity.
2. Copy `templates/AGENTS.template.md` thành `AGENTS.md` ở gốc dự án và điền 5 phút thông tin tech stack + lệnh test.
3. Chạy lệnh gợi ý với `@architect` (hoặc `/plan`) để sinh `SPEC.md` cho MVP.
4. Giao `@builder` thực hiện từng milestone (hoặc dùng `/teamwork`), sau đó gọi `@qa-reviewer` nghiệm thu.
5. Mỗi lần sửa thói quen của AI hoặc rút ra mẹo hay, dùng `/learn` hoặc cập nhật lại plugin này rồi `git push` để các dự án sau tự động hưởng lợi.

## 4. Đồng bộ sang máy khác qua Git

```powershell
git clone https://github.com/Tuanloc99/AI_Teams_of_Eric.git D:\01.Work\03.AI\solo-dev-team
New-Item -ItemType Junction -Path "$env:USERPROFILE\.gemini\config\plugins\solo-dev-team" -Target "D:\01.Work\03.AI\solo-dev-team"
```
