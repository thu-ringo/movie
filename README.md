# Movie

Ứng dụng React và Vite để tìm phim theo tên, xem phim thịnh hành trong ngày và khám phá các phim được đánh giá cao. Dữ liệu và ảnh bìa lấy từ [The Movie Database (TMDB)](https://www.themoviedb.org/). Chọn một phim để xem video giới thiệu nếu có.

## Chạy trên máy

### 1. Cài thư viện

Cài Git và [Node.js](https://nodejs.org/) kèm npm. Dự án đã được chạy thử với Node.js 24.

```sh
git clone https://github.com/thu-ringo/movie.git
cd movie
npm ci
```

### 2. Kết nối TMDB

Mở [cài đặt API của TMDB](https://www.themoviedb.org/settings/api) và sao chép **API Read Access Token**. Tạo tệp `.env.local` cùng thư mục với `package.json` rồi thay `YOUR_READ_ACCESS_TOKEN` bằng token của bạn.

```dotenv
VITE_API_KEY=YOUR_READ_ACCESS_TOKEN
VITE_IMG_URL=https://image.tmdb.org/t/p/w500
```

- Dù tên biến là `VITE_API_KEY`, ứng dụng dùng [token xác thực](https://developer.themoviedb.org/docs/authentication-application) và tự thêm tiền tố `Bearer`. Chỉ dán giá trị token.
- Giữ nguyên `VITE_IMG_URL` để ghép với [đường dẫn ảnh](https://developer.themoviedb.org/docs/image-basics) bắt đầu bằng `/` do TMDB trả về.

> Git bỏ qua `.env.local`, nhưng [Vite đưa các biến `VITE_*` vào mã chạy trên trình duyệt](https://vite.dev/guide/env-and-mode). Chỉ dùng cấu hình này để chạy thử trên máy. Nếu cần giữ kín token khi triển khai, hãy gọi TMDB từ máy chủ.

### 3. Khởi động và tìm phim

```sh
npm run dev
```

Mở địa chỉ `Local` mà Vite hiển thị trong terminal. Khi kết nối thành công, bạn sẽ thấy ảnh phim trong hai mục **Phim Hot** và **Phim đề cử**. Nhập tên phim rồi nhấn **Search**. Để trở về hai danh sách ban đầu, xoá nội dung ô tìm kiếm và nhấn **Search** lần nữa.

Nếu TMDB trả về lỗi `401`, kiểm tra lại token trong `.env.local`. Sau mỗi lần sửa tệp này, dừng Vite bằng `Ctrl+C` rồi chạy lại `npm run dev`.

## Kiểm tra và tạo bản dựng

- `npm run lint` kiểm tra mã nguồn bằng ESLint.
- `npm run build` tạo bản dựng trong thư mục `dist/`.
- `npm run preview` chạy thử bản dựng sau khi build.
