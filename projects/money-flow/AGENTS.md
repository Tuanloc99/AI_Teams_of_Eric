# Project Context — MoneyFlow (Personal Finance PWA)

## Goal
Ứng dụng web cài đặt được như app (PWA) chạy trên cả điện thoại và máy tính giúp 1 người dùng cá nhân ghi chi tiêu trong dưới 5 giây, khóa mục tiêu tiết kiệm đầu tháng, kiểm soát dòng tiền theo hạn mức danh mục và hạn mức an toàn mỗi ngày (Safe-to-Spend) để tránh lãng phí.

## Tech Stack
- Language / Runtime: TypeScript 5, Node.js 20 LTS (npm)
- Frontend / PWA: Vite, React, Tailwind CSS, `vite-plugin-pwa`, `lucide-react`
- Backend / Sync DB: Supabase (PostgreSQL + Email/Password Auth + Row Level Security via `@supabase/supabase-js`)
- Testing: Vitest (unit tests cho logic tài chính & CSV export)
- Target Environment: Windows 11 (PowerShell) để phát triển; trình duyệt Mobile (iOS/Android PWA) & Desktop để sử dụng

## Commands
- Setup: `npm install`
- Run / Dev: `npm run dev`
- Test: `npm run test -- --run`
- Lint / Build: `npx tsc --noEmit; npm run build`

## Project Constraints
- Keep scope strictly aligned with `SPEC.md` (3–5 day MVP). Không tự ý thêm đa ví, đa tiền tệ, hay đăng ký nhiều người dùng.
- Never commit secrets, `.env`, `.env.local`, or Supabase keys. Cung cấp `.env.example` với `VITE_SUPABASE_URL` và `VITE_SUPABASE_ANON_KEY`; không bao giờ đưa `service_role` key vào frontend.
- Security: Mọi bảng trong Supabase phải bật RLS với điều kiện `auth.uid() = user_id`.
- Money Precision: Mọi số tiền VND lưu và tính bằng số nguyên (`bigint` trong Postgres, integer `number` trong TypeScript), tuyệt đối không dùng số thực (float).
- Architecture Hygiene: Giữ toàn bộ công thức tính toán dòng tiền/hạn mức thuần túy trong `src/lib/finance.ts` (tách khỏi React và Supabase) để test nhanh bằng Vitest.
- Mobile-First UX: Thiết kế ưu tiên thao tác 1 tay trên điện thoại (nút bấm tối thiểu 44px, nhập giao dịch < 5 giây) và mở rộng gọn trên máy tính. Dùng `browser` subagent để kiểm thử UI trước khi báo hoàn thành.
