# SPEC — MoneyFlow (MVP 3–5 Ngày)

## 1. Problem & Goal
Người dùng cần kiểm soát dòng tiền hàng tháng trên cả điện thoại (nhập chi tiêu ngay khi vừa tiêu) và máy tính (lập kế hoạch, rà soát cuối tháng) để không bị chi tiêu lãng phí và luôn giữ được khoản tiết kiệm định sẵn. Bản MVP đạt yêu cầu sử dụng cá nhân khi nhập 1 giao dịch mất dưới 5 giây, dữ liệu tự đồng bộ tức thời giữa hai thiết bị, và luôn hiển thị rõ số tiền tối đa được phép chi hôm nay.

## 2. MVP Features (Must-Have)
1. [ ] **Đăng nhập cá nhân & PWA đồng bộ tức thời:** Đăng nhập Email/Password bằng 1 tài khoản cá nhân tạo sẵn trên Supabase (bật RLS `auth.uid() = user_id`); hỗ trợ cài lên màn hình chính (Add to Home Screen) trên điện thoại và máy tính.
2. [ ] **Kế hoạch tháng ("Trả cho mình trước"):** Thiết lập theo từng tháng (`YYYY-MM`): Thu nhập dự kiến, Mục tiêu tiết kiệm cố định (khóa ngay đầu tháng), và Hạn mức chi cho từng danh mục (mặc định 6 danh mục có thể sửa tên/hạn mức: Ăn uống, Di chuyển, Hóa đơn cố định, Mua sắm, Giải trí/Cà phê, Khác).
3. [ ] **Nhập giao dịch siêu nhanh (< 5 giây):** Nút `+` nổi trên mọi màn hình -> bàn phím số nhập tiền VND + nút chọn nhanh (`20k`, `50k`, `100k`, `500k`), 1 chạm chọn danh mục, ghi chú tùy chọn, ngày mặc định hôm nay, bấm Lưu. Hỗ trợ ghi cả Chi (`expense`) và Thu phát sinh (`income`).
4. [ ] **Dashboard chống lãng phí & Safe-to-Spend:**
   - Công thức cốt lõi:
     - `Ngân sách khả dụng = Thu nhập kế hoạch (hoặc tổng thu thực tế nếu lớn hơn) - Mục tiêu tiết kiệm`
     - `Còn lại tháng = Ngân sách khả dụng - Tổng chi trong tháng`
     - `Hạn mức an toàn hôm nay = max(0, floor(Còn lại tháng / Số ngày còn lại tính cả hôm nay))`
   - Thanh tiến độ từng danh mục kèm trạng thái cảnh báo: Xanh (`< 80%`), Vàng (`80%–100%`), Đỏ (`> 100%` — vượt hạn mức).
5. [ ] **Lịch sử giao dịch & Sao lưu CSV:** Xem danh sách giao dịch theo tháng, lọc theo danh mục, sửa/xóa giao dịch, và xuất nhanh file `.csv` cho tháng đang chọn.

## 3. Explicit Non-Goals (Out of Scope for MVP)
- Không làm luồng đăng ký công khai, nhiều người dùng, chia sẻ gia đình, hay thanh toán/subscription.
- Không quản lý nhiều ví/tài khoản ngân hàng, chuyển khoản nội bộ, nợ/trả góp, hay đa tiền tệ (chỉ hỗ trợ VND).
- Không tích hợp đọc SMS/API ngân hàng tự động, quét hóa đơn OCR, hay import sao kê CSV.
- Không làm biểu đồ phức tạp (chỉ dùng số liệu tổng quan + thanh tiến độ trực quan) và không làm hàng đợi đồng bộ offline phức tạp (PWA chỉ cache app shell).

## 4. Architecture & Data Flow
- **Luồng dữ liệu:** `React PWA (Phone / PC)` <-> `@supabase/supabase-js (HTTPS + JWT)` <-> `Supabase PostgreSQL (RLS)`.
- **Schema (`supabase/schema.sql`) — 3 bảng tối giản:**
  - `monthly_plans (id, user_id, month, expected_income_vnd, savings_target_vnd)` — unique `(user_id, month)`
  - `categories (id, user_id, name, icon, monthly_limit_vnd, sort_order)`
  - `transactions (id, user_id, type, amount_vnd, category_id, note, occurred_on, created_at)`
- **Key Files:**
  - `supabase/schema.sql`: Tạo 3 bảng, index, chính sách RLS và hàm/seed 6 danh mục mặc định.
  - `src/lib/supabase.ts`: Khởi tạo client Supabase từ `VITE_SUPABASE_URL` & `VITE_SUPABASE_ANON_KEY`.
  - `src/lib/finance.ts`: Pure functions tính `safeToSpendPerDay`, `remainingBudget`, `categoryStatus`, và định dạng VND / xuất CSV.
  - `src/components/QuickAddSheet.tsx`: Modal/bottom-sheet nhập giao dịch tối ưu cho mobile.
  - `src/components/Dashboard.tsx`: Thẻ "Hạn mức an toàn hôm nay", tiến độ tiết kiệm, cảnh báo hạn mức danh mục.
  - `src/components/PlanSettings.tsx`: Cài đặt thu nhập, mục tiêu tiết kiệm và hạn mức danh mục theo tháng.
  - `src/components/TransactionList.tsx`: Danh sách giao dịch, bộ lọc danh mục, sửa/xóa, nút xuất CSV.
  - `src/App.tsx`: Màn hình đăng nhập + điều hướng 3 tab (Tổng quan, Giao dịch, Kế hoạch).
- **Dependencies:** `react`, `react-dom`, `@supabase/supabase-js`, `lucide-react`, `tailwindcss`, `vite`, `vite-plugin-pwa`, `vitest`.

## 5. Milestones & Verification
1. **M1 — Skeleton, Schema & Core Finance Logic (Ngày 1):** Khởi tạo project Vite + React + TS + Tailwind + PWA, viết `supabase/schema.sql`, cài đặt `src/lib/finance.ts` kèm unit test cho các edge cases (vượt ngân sách, ngày cuối tháng, tháng chưa có kế hoạch, xuất CSV).
   - Verify: `npm run test -- --run` (pass 100%) và `npx tsc --noEmit` (0 lỗi).
2. **M2 — Auth, Quick Entry & Dashboard Sync (Ngày 2–3):** Kết nối Supabase Auth, xây dựng `QuickAddSheet` và `Dashboard` đọc/ghi thực tế với Supabase, tính Safe-to-Spend và màu cảnh báo 80%/100%.
   - Verify: `npm run build` pass; thêm 1 giao dịch và reload trang thấy số liệu đồng bộ đúng.
3. **M3 — Plan Settings, Transaction List & Responsive QA (Ngày 4):** Hoàn thiện `PlanSettings`, `TransactionList` (lọc/sửa/xóa/xuất CSV) và manifest PWA.
   - Verify: `npm run test -- --run`, `npm run build`, và kiểm thử giao diện mobile (`390x844`) + desktop (`1280x800`) bằng `browser` subagent.
4. **M4 — Deploy & Cross-Device Smoke Test (Ngày 5):** Deploy static build lên Cloudflare Pages hoặc Vercel (miễn phí), cài PWA lên điện thoại, ghi thử 1 khoản chi trên điện thoại và kiểm tra xuất hiện ngay trên máy tính.

## 6. Hand-Off (Local `builder` vs Async Google Jules)
- **Thực hiện local với `builder`:** M1 (khởi tạo + schema + core logic), M2 (Auth + QuickAdd + Dashboard), M3 (PlanSettings + TransactionList + kiểm thử UI).
- **Ứng viên offload sang Google Jules (bất đồng bộ):** Mở rộng unit test edge cases cho `src/lib/finance.ts` & CSV escape/BOM (UTF-8 cho Excel Windows), tạo bộ icon PWA (192px/512px) + manifest polish, thêm GitHub Actions CI (`tsc` + `vitest` + `build`).
