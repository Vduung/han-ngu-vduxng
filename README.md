# 汉 Hán Ngữ Studio — Web Tự Học Tiếng Trung (4 Quyển)

**Hán Ngữ Studio** là ứng dụng web một file (`index.html`) giúp tự học tiếng Trung từ cơ bản đến sơ trung cấp, bám sát **4 quyển giáo trình Hán ngữ (60 bài · 2.313 từ vựng)** với Flashcard SRS, bảng Pinyin, luyện viết chữ Hán theo ô chữ điền (田字格) và đồng bộ tiến độ qua tài khoản Google.

> 🔗 **Truy cập học ngay:** https://vduung.github.io/han-ngu-vduxng/

---

## 📚 Tài liệu học tập đi kèm (Bắt buộc để tự học hiệu quả)

Trang web tập trung vào luyện từ vựng, phát âm và viết chữ. Để học đầy đủ bài khóa, ngữ pháp và luyện nghe theo giáo trình, hãy tải bộ tài liệu đi kèm tại Google Drive:

👉 **[Thư mục Google Drive — Giáo trình & Tài liệu tự học](https://drive.google.com/drive/folders/1WobHDD6xZfarkuqNnaqVr6CPTknBJJpJ?usp=sharing)**

Cấu trúc thư mục tài liệu:
- **`书/` (Giáo trình PDF):** Đầy đủ 4 quyển (`Đỏ.pdf`, `QUYỂN VÀNG.pdf`, `QUYỂN XANH.pdf`, `QUYỂN TÍM.pdf`)
- **`听/` (File nghe MP3):** Audio luyện nghe tương ứng theo các bài học
- **`写/` (Phiếu tập viết PDF):** File PDF luyện viết chữ Hán theo từng bài (có Pinyin và ô tập viết)

---

## 📸 Giao diện ứng dụng

| Kho từ & Flashcard SRS | Luyện viết chữ Hán (田字格) | Tiến độ & Chuỗi ngày học |
| :---: | :---: | :---: |
| [screenshots/flashcard.png] | [screenshots/writing.png] | [screenshots/dashboard.png] |

---

## ✨ Tính năng chính

### 1. Kho từ vựng & Flashcard (4 Quyển · 60 Bài)
- **4 quyển giáo trình:**
  - **Quyển Đỏ:** 《汉语听说入门》 (Nghe Nói Nhập Môn — 15 bài)
  - **Quyển Vàng:** 《汉语读写入门》 (Đọc Viết Nhập Môn — 15 bài)
  - **Quyển Xanh:** 《汉语听说基础》 (Nghe Nói Cơ Sở — 15 bài)
  - **Quyển Tím:** 《汉语读写基础》 (Đọc Viết Cơ Sở — 15 bài)
- **Bộ lọc linh hoạt:** Chọn cùng lúc nhiều quyển, nhiều bài (chế độ *Chung* hoặc *Theo từng quyển*), lọc theo trạng thái (*Đến hạn ôn SRS*, *Chưa thuộc*, *Đã thuộc*) và tìm kiếm nhanh theo chữ Hán, Pinyin hoặc nghĩa Việt.
- **Lặp lại ngắt quãng (SRS):** 4 mức đánh giá (*Quên*, *Khó*, *Nhớ*, *Dễ*) tự động tính ngày ôn lại tối ưu.
- **3 chế độ học:** Flashcard lật thẻ, Danh sách từ vựng, và Trắc nghiệm (Nghe → Chữ, Nghĩa → Chữ, Chữ → Nghĩa).
- **Tô màu 4 thanh điệu & Ẩn/Hiện nhanh:** Phân biệt trực quan 4 thanh điệu + thanh nhẹ; bật/tắt Pinyin, nghĩa Việt để tự kiểm tra mặt chữ.
- **Phát âm 2 tốc độ:** Nghe đọc chuẩn và đọc chậm `0.7x` (hỗ trợ Giọng chuẩn Online và Giọng thiết bị Offline `zh-CN`).

### 2. Bảng Pinyin & Thanh điệu
- Mô phỏng đường đi 4 thanh điệu + thanh nhẹ kèm âm mẫu.
- Bảng đầy đủ **23 thanh mẫu** và **23 vận mẫu** có phát âm và mẹo đặt lưỡi bằng tiếng Việt.

### 3. Luyện viết chữ Hán (田字格)
- Bảng vẽ ô chữ điền hỗ trợ chuột, cảm ứng điện thoại/iPad và Apple Pencil.
- **Xem nét viết & Chấm nét tương tác** (tích hợp `HanziWriter`), tự động tách từng chữ trong từ ghép và hỗ trợ nhập chữ Hán bất kỳ để tập viết.

### 4. Tiến độ, Streak & Đồng bộ đa thiết bị
- Theo dõi chuỗi ngày học liên tiếp (Streak), mục tiêu số từ mỗi ngày (5–30 từ) và thống kê chi tiết theo từng quyển/từng bài.
- **Đồng bộ đám mây:** Đăng nhập bằng Google (Firebase Auth + Firestore) để đồng bộ tiến độ giữa điện thoại, iPad và máy tính.
- **Sao lưu ngoại tuyến:** Hỗ trợ xuất/nhập file tiến độ `.json`.
- **Giao diện Sáng / Tối (Dark Mode):** Tự động lưu tùy chọn giao diện theo tài khoản.

---

## ⌨️ Phím tắt (trên máy tính ở chế độ Flashcard)

| Phím | Chức năng |
| :--- | :--- |
| `Space` | Lật thẻ Flashcard |
| `←` / `→` | Thẻ trước / Thẻ sau |
| `1` `2` `3` `4` | Đánh giá SRS (Quên / Khó / Nhớ / Dễ) |
| `S` / `R` | Nghe phát âm chuẩn / Nghe chậm `0.7x` |

---

## 🚀 Cách chạy trên máy cá nhân

Dự án chỉ gồm một file tĩnh duy nhất, không cần cài đặt môi trường phức tạp:

1. Tải về hoặc clone repo:
   ```bash
   git clone [https://github.com/vduung/han-ngu-vduxng.git](https://github.com/vduung/han-ngu-vduxng.git)

📝 Lưu ý

    Tài liệu PDF và file nghe trong Google Drive được chia sẻ phục vụ mục đích tự học cá nhân.

    Tiến độ học tập được lưu cục bộ trên trình duyệt (localStorage) ngay cả khi bạn không đăng nhập Google.
