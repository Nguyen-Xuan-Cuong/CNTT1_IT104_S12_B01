# Phiếu kết quả đo trang cũ

Họ tên: Nguyễn Xuân Cường
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Google Chrome 159.0.8154.113

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | `980` (`scrollWidth`: `980 px`). Trang dựng ở 980 px rồi thu nhỏ còn khoảng 0,4 lần nên chữ `14 px` của menu chỉ hiện khoảng `5,6 px`; không thấy cuộn ngang nhưng rất nhỏ, khó đọc. |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | `scrollWidth`: `512 px` (`innerWidth`: `512`). Khung lọc (`.filter-panel`, `flex: 0 0 240px`) và thẻ sản phẩm (`.product-card`, `flex: 0 0 200px`) không co lại được khiến bố cục hai cột (`.page-layout`) cùng nhiều phần tử vượt mép phải `390 px`. |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Nút "Thêm vào giỏ" (`.add-link`, `padding: 4px 8px`) cao `25 px`; liên kết menu (`.main-nav a`) là chữ `14 px` (`0.875rem`) nội tuyến bị bẻ hai dòng (thấp hơn mức vùng chạm `44 px` trong `thiet_ke.md`). |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | `innerWidth`: `390`; `scrollWidth`: `390 px`. Mọi phần tử xếp dọc một cột (đã giữ **Bộ nhận diện**, xóa **Bố cục cũ**, thêm `img { max-width: 100%; height: auto; }`), không cuộn ngang, không phần tử nào vượt mép phải. |
