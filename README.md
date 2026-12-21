# Note2Do Professional · Trường TH&THCS Vĩnh Gia 2
Hệ thống điều hành nhà trường và quản trị công việc. **Giai đoạn 1 – Nền tảng** (đăng nhập, phân quyền, nhân sự, công việc, thông báo, tổng quan).

## 1. Kiến trúc
Next.js 14 (App Router) + TypeScript · Supabase (PostgreSQL, Auth, Storage) · triển khai Vercel hoặc máy chủ Node.
Quyền được kiểm tra **trong cơ sở dữ liệu** (Row Level Security + trigger), giao diện chỉ phản ánh lại. Khóa AI (Giai đoạn 2) chỉ nằm ở máy chủ.

```
supabase/migrations/0001_schema.sql   19 bảng, view, hàm, trigger, chính sách RLS
supabase/migrations/0002_storage.sql  kho tệp riêng tư (chạy trên Supabase thật)
supabase/seed.sql                     7 tổ/bộ phận, 5 vai trò, ma trận quyền (không có dữ liệu cá nhân)
supabase/tests/rls.test.mjs           43 kiểm thử phân quyền trên PostgreSQL thật (PGlite)
scripts/import-staff.mjs              nhập nhân sự + tạo tài khoản từ data/staff.csv
scripts/backup.sh                     sao lưu pg_dump
app/, components/, lib/               giao diện và máy chủ ứng dụng
```

## 2. Cài đặt
1. Tạo dự án tại supabase.com (chọn vùng Singapore). Mục **SQL Editor**: chạy lần lượt `0001_schema.sql`, `seed.sql`, `0002_storage.sql`.
2. Sao chép `.env.example` thành `.env.local`, điền `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` (Settings → API).
3. `npm install` → `npm run dev` → mở http://localhost:3000.
4. Triển khai: đẩy mã lên GitHub (kho **riêng tư**), nối Vercel, khai báo 2 biến môi trường ở bước 2. Không khai báo `SUPABASE_SERVICE_ROLE_KEY` trên Vercel ở Giai đoạn 1.

## 3. Tạo tài khoản và phân quyền
1. Đặt tệp danh sách tại `data/staff.csv` (mẫu: `data/staff.template.csv`; tệp này bị `.gitignore`, **không đưa lên GitHub**).
   Cột `vai_tro`: `hieu_truong`, `pho_hieu_truong`, `to_truong`, `giao_vien`. Cột `phu_trach`: các tổ Phó Hiệu trưởng phụ trách, ngăn bằng `;`.
2. Trên máy quản trị: đặt `SUPABASE_SERVICE_ROLE_KEY` (Settings → API, **không chia sẻ**) rồi chạy `npm run import:staff`.
   Script tạo tài khoản dạng `ten.khong.dau@vinhgia2.local` (hoặc email thật nếu có trong CSV), mật khẩu tạm ngẫu nhiên ghi vào `credentials-OUT.csv`. Đưa riêng cho từng người rồi xóa tệp.
3. Tạo quản trị hệ thống (không tự xem nhiệm vụ, chỉ quản lý tài khoản, danh mục, nhật ký), ví dụ trong SQL Editor:
   `update staff_profiles set role_code='admin' where full_name='<tên người được giao>';`
4. Đổi quyền của một vai trò: sửa bảng `role_permissions` (ghi nhật ký tự động vào `audit_logs`).

## 4. Phân quyền (đã kiểm thử)
| Vai trò | Phạm vi xem nhiệm vụ | Thao tác chính |
|---|---|---|
| Hiệu trưởng | Toàn trường | Giao, phê duyệt, xác nhận hoàn thành, hủy, chỉ đạo |
| Phó Hiệu trưởng | Các tổ được phụ trách | Giao/điều phối trong tổ phụ trách, chỉ đạo |
| Tổ trưởng | Tổ mình | Giao/phân công lại trong tổ, kiểm tra minh chứng |
| Giáo viên | Việc của mình (và việc mình phối hợp) | Cập nhật tiến độ, báo vướng mắc, xin gia hạn, gửi xác nhận, **đề xuất** việc |
| Quản trị | Không tự có quyền xem nhiệm vụ | Tài khoản, danh mục, phân quyền, nhật ký |

Quy tắc cứng ở CSDL: giao chính thức phải có hạn và người phụ trách; trì hoãn phải có lý do; chỉ Hiệu trưởng phê duyệt/xác nhận hoàn thành/hủy; mọi thay đổi vào `task_history`; thông báo, lịch sử, nhật ký không thể bị client ghi giả.

## 5. Trạng thái chức năng
**Đã hoàn thành và đã kiểm thử**
- Cơ sở dữ liệu 19 bảng, ràng buộc, RLS (43 ca kiểm thử đạt, gồm cô lập dữ liệu giữa các vai trò, chặn leo thang quyền, quy trình phê duyệt).
- Mã nhiệm vụ tự động, lịch sử nhiệm vụ, thông báo trong hệ thống (được giao, đổi hạn, chờ phê duyệt, chờ xác nhận, hoàn thành), nhật ký kiểm toán.
- Thống kê tổng quan lấy từ CSDL theo phạm vi quyền (`dashboard_stats`), cờ quá hạn và nguy cơ trễ hạn.
- Ứng dụng biên dịch được (`npm run typecheck`, `npm run build`); chuyển hướng về đăng nhập khi chưa có phiên; header bảo mật; manifest PWA.

**Đã viết, CHƯA kiểm thử với Supabase thật** (cần bạn cấu hình; hãy kiểm tra theo mục 6)
- Đăng nhập, các trang Tổng quan, Công việc (tạo, lọc, phân trang, chi tiết, phê duyệt, cập nhật tiến độ, bình luận), Nhân sự, Thông báo.
- `import-staff.mjs`, `backup.sh`, `0002_storage.sql`.

**Chưa làm (có chỗ trong thiết kế, sidebar ghi rõ giai đoạn)**
- Giai đoạn 2: tải biên bản (DOCX/PDF/TXT), AI trích xuất (gọi Claude API từ máy chủ, bảng `ai_extraction_drafts` đã sẵn sàng), tải tệp và minh chứng, Kanban.
- Giai đoạn 3: lịch công tác, nhắc việc theo lịch, báo cáo (xuất DOCX/PDF/Excel), biểu đồ xu hướng, trợ lý AI điều hành.
- Giai đoạn 4: Zalo OA (cần tài khoản OA đã xác minh), đổi mật khẩu lần đầu và xác thực hai lớp cho quản trị, CSP, giới hạn tần suất, ngoại tuyến PWA.
- Màn hình quản lý nhân sự trên giao diện (hiện thao tác qua script/SQL).

Trạng thái "Có nguy cơ trễ hạn" được **tính tự động** (còn ≤3 ngày mà tiến độ <50%, hoặc đang trì hoãn) thay vì lưu cứng, để không bị lỗi thời.

## 6. Kiểm tra sau khi cài (30 phút)
Đăng nhập lần lượt bằng: Hiệu trưởng, một Tổ trưởng, một giáo viên thuộc tổ đó, một giáo viên tổ khác. Xác nhận: giáo viên chỉ thấy việc của mình; tổ trưởng chỉ thấy tổ mình; giáo viên không đặt được "Đã hoàn thành"; Hiệu trưởng phê duyệt được đề xuất; tải lại trang không mất dữ liệu; thông báo xuất hiện sau khi giao việc. Chạy `npm run test:db` để kiểm thử lại CSDL.

## 7. Bảo mật và dữ liệu cá nhân
- Không đưa `data/staff.csv`, `.env*`, `credentials-OUT.csv` lên GitHub (đã `.gitignore`). Giữ kho mã **riêng tư**.
- Khóa `service_role` chỉ dùng trên máy quản trị. Khóa `anon` công khai là bình thường vì RLS chặn mọi truy cập trái phép.
- Trong Supabase: bật **Leaked password protection**, tắt đăng ký tự do (Auth → Providers → tắt "Allow new users to sign up"), bật sao lưu hằng ngày (gói trả phí) hoặc chạy `scripts/backup.sh` định kỳ và cất bản sao ở nơi riêng.
- Nhân sự là dữ liệu cá nhân: giới hạn người có quyền `staff.manage`, xem `audit_logs` định kỳ.

## 8. Sao lưu và khôi phục
`DATABASE_URL=... ./scripts/backup.sh` (giữ 30 ngày). Khôi phục: `pg_restore --clean --no-owner -d "$DATABASE_URL" backups/<tệp>.dump`. Hãy thử khôi phục vào một dự án thử trước khi dùng chính thức.
