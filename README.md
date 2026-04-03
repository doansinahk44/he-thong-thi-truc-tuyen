# Hệ thống thi trực tuyến - Production Starter

Dự án này là bản production starter dùng:
- React + Vite + TypeScript
- React Router
- Tailwind CSS
- Supabase Auth + Database
- Netlify deploy
- SheetJS/xlsx để import câu hỏi và export kết quả

## 1. Cài đặt
```bash
npm install
cp .env.example .env
npm run dev
```

## 2. Biến môi trường
Điền vào file `.env`:
```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

## 3. Tạo schema Supabase
- Mở Supabase SQL Editor
- Chạy file: `supabase/schema.sql`

## 4. Tạo tài khoản admin
- Tạo user qua Supabase Auth
- Lấy `auth.users.id`
- Thêm vào bảng `profiles_admin` với role = `admin`

Ví dụ:
```sql
insert into public.profiles_admin (id, role)
values ('YOUR_AUTH_USER_UUID', 'admin');
```

## 5. Cấu trúc chính
- `src/pages` : trang public và admin
- `src/services` : thao tác Supabase
- `src/utils` : chuẩn hóa, validate, chấm điểm
- `supabase/schema.sql` : schema + RLS cơ bản
- `netlify.toml` : cấu hình deploy SPA

## 6. Import câu hỏi Excel
Chuẩn cột:
- question_text
- option_a
- option_b
- option_c
- option_d
- correct_answer

## 7. Deploy Netlify
- Push code lên GitHub
- Tạo site trên Netlify
- Build command: `npm run build`
- Publish directory: `dist`
- Thêm env vars giống `.env`

## 8. Ghi chú triển khai thực tế
Bản này chạy được và build thành công. Với môi trường production thật, nên tăng bảo mật cho các thao tác nhạy cảm bằng một trong hai cách:
1. Chuyển logic tạo exam / submit exam sang Supabase Edge Functions.
2. Siết chặt RLS hơn, không để public update quá rộng.

## 9. File cần dùng ngay
- `supabase/schema.sql`
- `.env.example`
- `netlify.toml`
- toàn bộ thư mục `src/`
