# NT Theme — TrimUI Brick Pro (Stock OS)

Ứng dụng tải Theme trực tuyến, xem trước giao diện và tự động cập nhật App (OTA) dành riêng cho **TrimUI Brick Pro** (`Stock OS / tg5040 · 1024x768`).

---

## Kho Theme có sẵn

| Messi GOAT 10 | Argentina Campeon | Messi Inter Miami | Viet Nam Pride |
| :---: | :---: | :---: | :---: |
| ![Messi GOAT 10](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/messi-goat-10.png) | ![Argentina Campeon](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/argentina-campeon.png) | ![Messi Inter Miami](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/messi-inter-miami.png) | ![Viet Nam Pride](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/viet-nam-pride.png) |

| T1 Dynasty | T1 Faker | T1 Keria | T1 Bard Keria | NT Cyber Neon |
| :---: | :---: | :---: | :---: | :---: |
| ![T1 Dynasty](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/t1-dynasty.png) | ![T1 Faker](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/t1-faker.png) | ![T1 Keria](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/t1-keria.png) | ![T1 Bard Keria](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/t1-bard-keria.png) | ![NT Cyber Neon](https://raw.githubusercontent.com/nhuthangl24/NT-Theme/store-data/previews/nt-cyber-neon.png) |

---

## 1. Hướng dẫn cài đặt

1. Vào **[Releases](https://github.com/nhuthangl24/NT-Theme/releases/latest)** và tải file **`NT_Theme_v1.3.1_StockOS.zip`**.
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
| **D-Pad** | Di chuyển chọn Theme, nút thao tác và menu |
| **`A`** | Cài đặt / Cập nhật Theme / Xem chi tiết / Xác nhận |
| **`B`** | Hủy thao tác / Quay lại màn hình trước |
| **`L1` / `R1`** | Chuyển nhanh 3 Tab (**Theme Store** · **My Themes** · **Updates**) |
| **`SELECT`** | Đảo nhanh 2 nút **`A` / `B`** theo thói quen |
| **`START`** | Mở / Đóng màn hình **Settings** (Cập nhật App OTA, Làm mới kho) |
| **`MENU`** | Mở hộp thoại **Thoát ứng dụng** |

### Cách bật Theme sau khi tải
- Khi app báo **`THEME INSTALLED!`**, bấm **`A`** để tiếp tục, sau đó mở **`Settings` → `Theme`** trên máy TrimUI Brick Pro để kích hoạt Theme vừa cài.

### Tự động nhận thông báo & cập nhật App (OTA)
- Khi mở app có WiFi, nếu có phiên bản mới:
  1. Thanh thông báo **`NEW APP UPDATE AVAILABLE`** sẽ hiện ở đầu màn hình (và badge **`APP UPDATE`** trên góc phải).
  2. Bấm **`START`** → chọn **`Check for App Updates`** → bấm **`A`** (`UPDATE NOW`) để tự tải, giải nén và khởi động lại app.

---

## 3. Câu hỏi thường gặp
- **App báo `LOCAL / WIFI`**: Kiểm tra lại kết nối WiFi trên máy TrimUI, sau đó bấm **`Y`** để tải lại danh sách từ server.
- **Tải Theme xong chưa thấy trong `Settings → Theme`**: Vào lại mục **`Settings → Theme`** trên Stock OS để máy quét lại thẻ nhớ.
