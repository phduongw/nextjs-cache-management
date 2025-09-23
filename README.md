# Các loại Cache trong Next.js

## 1. Request Memoization 🧠

- **Mục đích:** Tránh gửi nhiều request giống hệt nhau trong **cùng một lần render**.
- **Cách hoạt động:**
  - Nếu bạn gọi `fetch("https://api.example.com/products")` nhiều lần với cùng config trong quá trình render **1 request**, Next.js chỉ gọi API **1 lần duy nhất**.
  - Các lần gọi sau sẽ nhận lại **kết quả đã memoized**.
- **Phạm vi:** Chỉ tồn tại trong **quá trình render hiện tại** (ngắn hạn, không lưu cho request sau).
- **Ví dụ:**

```tsx
// Next.js chỉ gửi request 1 lần thực tế
const data1 = await fetch("https://api.example.com/products");
const data2 = await fetch("https://api.example.com/products");
```

---

## 2. Data Cache 📦

- **Mục đích:** Giữ lại dữ liệu từ `fetch()` để tái sử dụng cho **các request sau**, giúp giảm số lần gọi API.
- **Cách hoạt động:**
  - Theo mặc định, `fetch` trong Next.js được cache nếu bạn không tắt cache (`cache: "no-store"`).
  - Bạn có thể cấu hình thời gian revalidate:

```tsx
// Cache dữ liệu trong 60s
await fetch("https://api.example.com/products", {
  next: { revalidate: 60 },
});
```
- **Phạm vi:** Qua nhiều request, kể cả giữa các user khác nhau.
- **Dùng cho:** Dữ liệu ít thay đổi (product list, blog posts…).

---

## 3. Full Route Cache 🛠️

- **Mục đích:** Cache toàn bộ **HTML + payload** của một route.
- **Cách hoạt động:**
  - Khi Next.js render một route (server component tree + data), kết quả cuối cùng (HTML + React tree) sẽ được cache.
  - Lần sau có request đến cùng route, Next.js có thể trả về ngay từ cache thay vì render lại từ đầu.
- **Phạm vi:** Toàn bộ route, chứ không chỉ là data.
- **Dùng cho:** Static routes (SSG) hoặc ISR (`revalidate`).
- Việc cache này sẽ xảy ra ở quá trình build project.
- Nextjs sẽ pre-render tất cả các page trong application ngoại trừ các dynamic page.
- Trong quá trình build, với các page được kí hiệu là 
  - hình tròn: Là những page được pre-render
  - Hình chữ nhân: Là những page không được cache
---

## 4. Router Cache 🧭

- **Mục đích:** Tăng tốc điều hướng **trên client** khi user chuyển trang.
- **Cách hoạt động:**
  - Khi bạn điều hướng bằng `<Link>` hoặc `router.push()`, Next.js giữ lại **component tree + data đã fetch** của các trang bạn vừa truy cập.
  - Nếu quay lại trang đó, nó load ngay từ **router cache** mà không phải gọi lại server.
- **Phạm vi:** Trong **browser session** của user, ngắn hạn.
- **Dùng cho:** Tối ưu UX khi user back/forward hoặc điều hướng qua nhiều trang.

---

## 📌 Tóm gọn bằng 1 câu so sánh:

- **Request Memoization:** Tránh gọi API trùng trong **1 lần render**.
- **Data Cache:** Cache dữ liệu `fetch` để dùng lại giữa nhiều request.
- **Full Route Cache:** Cache toàn bộ route (HTML + React payload).
- **Router Cache:** Cache trong browser khi user điều hướng trang.
