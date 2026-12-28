# FrameMiracle — Ứng dụng Tạo, Dựng & Lồng Tiếng Video AI Tất Cả Trong Một

**FrameMiracle** là ứng dụng desktop gọn nhẹ cho **Windows 10/11 (64-bit)**, gom trọn quy trình **lên kịch bản → duyệt kịch bản → tạo video liền mạch → lồng tiếng 1 giọng đồng nhất → tạo & gắn phụ đề → chỉnh sửa video** vào **1 giao diện duy nhất**. Đóng gói dạng **single-binary Rust `.exe`**, mở lên dùng ngay **không cần đăng nhập, không cần cài Node.js hay Python**.

---

## 📥 Tải về & Sử dụng (Windows 10/11 x64)

Vào **[bản phát hành mới nhất](../../releases/latest)** và chọn 1 trong 2 gói:

| Gói tải | Dung lượng | Phù hợp cho |
|---|---:|---|
| **`FrameMiracle-v1.0.2-win64-full.zip`** *(Khuyên dùng)* | ~30 MB | Máy mới chưa cài FFmpeg — giải nén và chạy `FrameMiracle.exe` ngay |
| **`FrameMiracle-v1.0.2-win64.exe`** | ~3.7 MB | Máy đã có sẵn `ffmpeg` trong `PATH` (hoặc cập nhật nhanh bản cũ) |

> **Yêu cầu hệ thống:** Windows 10/11 (64-bit), RAM từ 8 GB trở lên, có kết nối mạng (không bắt buộc card đồ họa rời).

---

## 🔑 Cấu hình API Key (Chỉ làm 1 lần, lưu cục bộ)

Vào mục **Cài đặt API** ở thanh bên trái — mọi API Key chỉ lưu trên máy bạn (`storage/settings.json`), tuyệt đối không gửi qua máy chủ trung gian nào.

### 1. Ô nhận diện nhanh API Key
Dán bất kỳ key nào vào ô **Nhận diện nhanh API Key** — app sẽ tự nhận diện hãng (`AIza...`, `gsk_...`, `sk-or-...`, `LLM|...`, UUID, JWT) và kiểm tra danh sách model khả dụng (**0 tốn credit**). Bạn luôn có thể **tự sửa tay Loại API**, `Base URL`, `Secret Key`, hoặc `Endpoint ID` nếu dùng cổng trung gian.

### 2. Các API được hỗ trợ

| Nhóm | Nhà cung cấp | Ghi chú |
|---|---|---|
| **Tạo Video AI** | **Google Gemini** (`gemini-omni-1.2-flash`) | Hỗ trợ Video + Âm thanh gốc (3–15s), tạo ảnh & TTS cùng 1 key |
| **Tạo Video AI** | **Meta Muse Video 2.0** | Video 4–30s có âm thanh đồng bộ |
| **Tạo Video AI** | **ByteDance Seedance** | Hỗ trợ Seedance 2.5 / 2.0 / 1.5 Pro (Volcano Ark) |
| **Tạo Video AI** | **Kling AI** | Tự ký JWT HS256 từ Access Key + Secret Key (hoặc Bearer Token) |
| **AI Kịch bản Free** | **Google Gemini Free**, **Groq Free**, **OpenRouter Free**, **Ollama Local** | Miễn phí để lập cốt truyện, chia vai & phân cảnh ở Bước 2–3 |

---

## 🎬 Hướng dẫn sử dụng nhanh (3 bước)

### Bước 1: Nhập Prompt hoặc Ảnh nguồn
- Chọn chế độ **`Prompt → Video`** hoặc **`Ảnh → Video`** (kéo thả 1–6 ảnh nhân vật/bối cảnh).
- Chọn **Thời lượng video** (`15s`, `30s`, `60s`, `2 phút`, `3 phút`, tùy chỉnh tới **5 phút**) — hoặc để **`Tự nhận từ Prompt`** và gõ thẳng trong prompt (vd: *"Video 1 phút 30 giây quảng cáo cà phê..."*).
- Chọn **Ngôn ngữ thoại video**: để mặc định **`Tự động theo Prompt`** để AI tự nhận diện ngôn ngữ (Việt, Anh, Ý, Pháp, Tây Ban Nha, Đức, Trung, Nhật, Hàn, Thái, Nga...) hoặc chọn thủ công / *Không thoại (chỉ âm thanh)*.

### Bước 2: AI Lập Kế Hoạch & Chỉnh Sửa
- AI tự động xây dựng **tóm tắt video, cốt truyện 4 hồi, chia vai nhân vật, bối cảnh và danh sách phân cảnh**, kèm quy tắc:
  - Giữ cố định ngoại hình nhân vật & liên kết mạch hành động giữa các cảnh.
  - Mô tả chính xác tương tác vật lý tay – đồ vật để giảm lỗi mở cửa ngược / trượt tay cầm.
- Chỉnh sửa trực tiếp từng trường hoặc nhập yêu cầu ở thanh **Yêu cầu AI sửa lại** gọn nhẹ ở đầu trang. Thanh điều hướng **Back / Next** luôn cố định ở đáy khung hình khi cuộn qua kịch bản dài.

### Bước 3: Tạo Video Liền Mạch, Lồng Tiếng, Phụ Đề & Xuất Phim
- **1 nút hợp nhất `Tạo liền mạch & Ghép phim MP4`:** Tự động trích khung cuối cảnh trước làm khung đầu cảnh sau cho mọi cảnh chưa xong, rồi nối FFmpeg thành phim MP4 hoàn chỉnh ngay khi xong cảnh cuối.
- **Ghép phim mượt (FFmpeg):** Chọn hiệu ứng chuyển cảnh (*Hòa cảnh mượt 0.4s*, *Nối trực tiếp*, *Chuyển tối điện ảnh*, *Tan mờ*, *Lướt trái/phải*).
- **Khóa giọng đọc đồng nhất:**
  - Với phim mới: tích **`Khóa giọng đọc đồng nhất`** để tắt thoại ngẫu nhiên khi render cảnh.
  - Với phim đã ghép: chọn giọng **Gemini 3.8 Flash TTS** (*Aoede, Kore, Leda, Puck, Charon, Fenrir*) + mức âm nền gốc → bấm **`Lồng tiếng đồng nhất (1 giọng)`** (giữ nguyên chất lượng hình ảnh gốc `-c:v copy`).
- **Tạo & gắn phụ đề Karaoke / Song ngữ:** Bật **Tự động tạo & gắn phụ đề** ngay trong luồng ghép phim, hoặc mở tab **`Phụ đề`** trong *Chỉnh sửa Video* để chọn **14 tùy chọn ngôn ngữ** (gồm **Song ngữ Gốc–Việt**, **Song ngữ Việt–Anh**), **5 kiểu preset** (*Trắng viền đen*, *Vàng điện ảnh*, *Hộp nền mờ*, **Karaoke TikTok / Reels**, **Neon nổi bật**), tùy chỉnh font/màu sắc, xem trước trực tiếp, tải `.SRT` hoặc gắn cứng `.ASS` vào MP4.
- **Chỉnh sửa Video & Sửa bằng Prompt AI:** Cắt đoạn, chỉnh sáng/tương phản/bão hòa, phóng to/thu nhỏ/xoay/lật, tốc độ `0.25x–4x`, hoặc sửa riêng đoạn 2–3s bị lỗi bằng Prompt AI.

---

## 📂 Thư mục lưu & đặt tên file
- Vào **Cài đặt API → Thư mục lưu Video** (hoặc bấm **`Đổi thư mục`** ngay ở Bước 3) để chọn thư mục xuất video mặc định trên máy.
- Mọi video tạo mới / ghép phim / gắn phụ đề / lồng tiếng sẽ **tự động lưu thêm 1 bản** với tên file ngắn gọn, sạch dấu tiếng Việt + ngày tháng năm (ví dụ: `Ca_Phe_Rang_Moc_24-12-2026.mp4`, tự thêm `(2).mp4` nếu trùng tên trong ngày).
