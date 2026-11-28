# NT Theme — TrimUI Brick Pro (Stock OS)

Ứng dụng tải Theme trực tuyến, xem trước giao diện và tự động cập nhật App (OTA) dành riêng cho **TrimUI Brick Pro** (`Stock OS / tg5040 · 1024x768`).

---

## Kho Theme có sẵn

| Messi GOAT 10 | Argentina Campeon | Messi Inter Miami | Viet Nam Pride |
| :---: | :---: | :---: | :---: |
| ![Messi GOAT 10](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/messi-goat-10.png) | ![Argentina Campeon](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/argentina-campeon.png) | ![Messi Inter Miami](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/messi-inter-miami.png) | ![Viet Nam Pride](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/viet-nam-pride.png) |

| T1 Dynasty | T1 Faker | T1 Keria | T1 Bard Keria |
| :---: | :---: | :---: | :---: |
| ![T1 Dynasty](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/t1-dynasty.png) | ![T1 Faker](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/t1-faker.png) | ![T1 Keria](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/t1-keria.png) | ![T1 Bard Keria](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/t1-bard-keria.png) |

---

## 1. Hướng dẫn cài đặt

1. Vào **[Releases](https://github.com/nhuthangl24/NT-Theme/releases/latest)** và tải file **`NT_Theme_v1.2.1_StockOS.zip`**.
2. Giải nén vào thư mục `Apps` trên thẻ nhớ sao cho đúng cấu trúc:
   ```text
   SDCARD/
   └── Apps/
       └── NT_Theme/
           ├── config.json
           ├── icon.png
           ├── launch.sh
           └── ...
   ```
   > **Lưu ý:** Không giải nén bị lồng 2 lớp `Apps/NT_Theme/NT_Theme/`.
3. Bật máy **TrimUI Brick Pro**, kết nối **WiFi** trong `Settings`, sau đó mở **Apps → NT Theme**.

---

## 2. Hướng dẫn sử dụng

### Phím điều khiển
| Phím | Chức năng |
| :--- | :--- |
| **`<` / `>`** | Chuyển Theme trong dải 4 thẻ Carousel |
| **`▲` / `▼`** | Nhảy nhanh 4 Theme hoặc di chuyển trong `Cài đặt` |
| **`A`** | Tải về / Cài đặt / Cập nhật Theme (hoặc xác nhận trong `Cài đặt`) |
| **`B`** | Hủy xác nhận xóa / Quay lại màn hình chính |
| **`X`** | Gỡ Theme đã cài (nhấn `X` rồi nhấn `A` để xác nhận) |
| **`Y`** | Làm mới danh sách Theme và kiểm tra cập nhật mới |
| **`L1` / `R1`** | Chuyển giữa 4 Tab (`Kho Theme` · `Đã cài` · `Cập nhật` · `Cài đặt`) |
| **`SELECT`** | Đảo nhanh 2 nút **`A` / `B`** theo thói quen |
| **`START`** | Mở nhanh màn hình **Cài đặt & Cập nhật App (OTA)** |
| **`MENU`** | Thoát ứng dụng |

### Cách bật Theme sau khi tải
- Khi app báo **`ĐÃ CÀI`**, bấm **`MENU`** thoát app → vào **`Settings` → `Theme`** trên máy TrimUI Brick Pro và chọn Theme vừa tải để áp dụng.

### Tự động nhận thông báo & cập nhật App (OTA)
- Khi mở app có WiFi, nếu có phiên bản mới:
  1. Tab **`Cài đặt`** hiện **chấm cam** và giữa màn hình hiện thông báo **`CÓ APP MỚI vX.Y.Z · Bấm [START] cập nhật!`**.
  2. Bấm **`START`** → bấm **`A`** để tự tải bản mới, giải nén đè và tự khởi động lại app.

---

## 3. Câu hỏi thường gặp
- **App báo `LOCAL / WIFI`**: Kiểm tra lại kết nối WiFi trên máy TrimUI, sau đó bấm **`Y`** để tải lại danh sách từ server.
- **Tải Theme xong chưa thấy trong `Settings → Theme`**: Vào lại mục **`Settings → Theme`** trên Stock OS để máy quét lại thẻ nhớ.
