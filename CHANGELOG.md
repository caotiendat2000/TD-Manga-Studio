# Nhật Ký Cập Nhật — TD Manga Studio

Tất cả các bản phát hành chính thức của **TD Manga Studio** cho Windows (64-bit).

---

## [v1.3.9 PRO] — 13/12/2026

### Tính năng mới & Cải thiện nổi bật
- **🔤 Lưu Giãn chữ & Giãn dòng trong mục Ghim Font (TyperTools):**
  - Bổ sung thanh chỉnh & lưu sẵn **Giãn chữ (`-6..+20px`)** và **Giãn dòng (`-10..+30px`)** trực tiếp trong hộp thoại **Thêm / Sửa Loại Chữ Thoại** kèm xem trước 2 dòng WYSIWYG.
  - Áp dụng đồng loạt nhiều ô thoại và đồng bộ tức thì bảng Thuộc tính bên phải, tương thích ngược hoàn toàn với dữ liệu font cũ.
- **🔍 Nâng cấp toàn diện Quét chữ sót (`L`) — Quét trọn 1 lượt, tự động 100%:**
  - Vá triệt để lỗi gốc xoá trắng bản đồ xác suất chữ `raw` của CTD khi quét, chấm dứt tình trạng rơi rụng dòng đầu/cuối và 4 góc chữ trong bóng thoại.
  - Tự động vớt trọn dấu câu & chữ đơn lẻ (`?`, `!`, `...`, furigana) và mảnh vụn mực siêu nhỏ lọt trong bóng thoại trắng đã xác thực, tăng lát soi 1:1 quanh bóng thoại (`4 → 10`) và thu gọn viền chắn để không cắt chữ sát mép.
  - Khoá khe hở `1px` trên đường viền bóng thoại trắng trong flood-fill YOLO, chặn hoàn toàn chọn nhầm đầu chibi / nét vẽ bám ngoài mép bóng thoại.
- **🪄 Nâng cấp Đũa thần (`Wand`):**
  - Giữ độ phân giải gốc **1:1 tới cạnh ngắn `1280px`**, mở trần bán kính kéo cọ (`15px → 36px`), nâng `auto_cluster` (`10` bước / `14px`) và cứu nét chữ màu + dấu chấm rời (`i`, `!`, `゛`) trên nền chuyển sắc mà không lem viền.
- **⚡ Tăng tốc độ xoá AI LaMa vượt trội (giữ 100% chất lượng, không tô phẳng sai màu):**
  - Gom ghép không gian (**Spatial Tile-Packing**) các cụm gần nhau vào chung tile LaMa `512×512` (khoá cứng từng pixel nền giữa các cụm), chốt mốc cỡ tile chuẩn (`384/512/640/768/1024/1280`) + warm-up 2 cỡ, đệm RAM container hình học và khoá ngoài đa giác theo ROI cục bộ.
- **Bảo mật V139 & Online Setup v1.3.9:**
  - Đóng gói Full Bảo Mật V139 (20 kho AES-256-GCM Vault `TD_VAULT_V139`, 66/66 module PyArmor 9.2.7, xoay khóa IPC `V139`, ghim SHA-256 sidecar, phân quyền chuẩn WDAC/Smart App Control).
  - Cập nhật `TD_Manga_Studio_Online_Setup.exe` v1.3.9 tải tốc độ cao từ GitHub Releases `v1.3.9` kèm xác thực đầy đủ kích thước, `tail_hash` và `SHA-256`.

---

## [v1.3.8 PRO] — 08/12/2026

### Tính năng mới & Cải thiện nổi bật
- **📐 Bẻ / Méo chữ chuyên sâu (Bend & Perspective Text Studio):**
  - Mở nhanh từ bảng công cụ bên phải (`Bẻ: 📐 Bẻ / Méo chữ`) hoặc menu chuột phải vào ô chữ.
  - **Phối cảnh · Nghiêng:** Kéo 4 chấm tròn góc để bẻ phối cảnh 3D chuẩn Homography, kéo 4 thanh tròn bo viền giữa cạnh để trượt hình bình hành nghiêng góc thật, hỗ trợ giữ `Shift` kéo đối xứng/khóa trục và **6 dáng nhanh 1-click** (`Nghiêng phải`, `Nghiêng trái`, `Nghiêng lên`, `Thu đầu trên`, `Thu đầu dưới`, `Sâu sang phải`).
  - **Uốn lưới tự do 3×3 (9 điểm) & 6 kiểu uốn có sẵn:** Nắn cong tự do từng nút lưới hoặc chọn `Vòm cung`, `Cầu vồng`, `Lá cờ`, `Lượn sóng`, `Phồng / Thóp`, `Dốc chéo` với 2 tay cầm hình thoi kéo trực tiếp ngay trên chữ (Độ cong & Bóp 2 đầu).
  - **Thao tác trực quan, mượt mà:** Hoàn tác / Làm lại từng bước (`↶`/`↷`, `Ctrl+Z`/`Ctrl+Y`) ngay trong Popup, cuộn chuột thu phóng `50%–220%`, cảnh báo khung chéo góc, dựng lưới GPU `18×18` LOD `2×` xem trước trực tiếp 60–120 FPS và lưu bền vững vào `edits.json`.
- **Xuất ảnh & `.PSD` sắc nét chuẩn in ấn:** Khử răng cưa `4-tap Supersampling` cho `PNG`/`JPG`/`WEBP`/`PDF`/`CBZ` và `.PSD` đa layer, giữ trọn Font/Viền/Gradient/23 SFX và đồng bộ 100% mặt nạ **Che chữ dưới tranh**.
- **Bảo mật V138 & Online Setup v1.3.8:**
  - Đóng gói Full Bảo Mật V138 (19 kho AES-256-GCM Vault `TD_VAULT_V138`, 66/66 module PyArmor 9.2.7, xoay khóa IPC `V138`, ghim SHA-256 sidecar, phân quyền chuẩn WDAC/Smart App Control).
  - Cập nhật `TD_Manga_Studio_Online_Setup.exe` v1.3.8 tải tốc độ cao từ GitHub Releases `v1.3.8` kèm xác thực đầy đủ kích thước, `tail_hash` và `SHA-256`.

---

## [v1.3.7 PRO] — 02/12/2026

### Tính năng mới & Cải thiện nổi bật
- **AI Web Gem (`Shift+Enter` — 0đ API):**
  - Xóa chữ & SFX khó miễn phí qua Gemini Gem / ChatGPT Web, tự gom khung chọn chuẩn tỉ lệ, tự nhận ảnh từ Clipboard, cân màu 3 tầng + tự nuốt quầng viền mượt mà.
  - Bổ sung thanh Toast hoàn tác/tinh chỉnh nhanh và tự khóa an toàn khi đổi tab chương.
- **Che chữ dưới tranh / bóng thoại đè:**
  - Quét che hoặc hiện lại từng phần chữ luồn dưới tóc, nhân vật hoặc bóng thoại đè; chạy chuẩn trên cả truyện màu lẫn bóng thoại trong suốt, hỗ trợ xuất PNG & `.PSD` đa layer, cỡ cọ `4..240` và thoát nhanh bằng `Esc`/`V`.
- **Cọ Lấp dải màu (`P`) Laplace đa tầng & Thông suốt Cọ `R`/`B`/`S`/`Y`:**
  - Nâng cấp giải mặt cong Laplace đa tầng thật theo toàn bộ mặt nạ nét vẽ hết lỗi hút ngược màu bẩn, bắt nét tức thì hết rơi nhịp.
  - Cho phép Cọ xóa AI (`B`), Lấp màu (`P`), Sao chép (`S`) và Phục hồi (`Y`) sửa/xóa trực tiếp nét vừa vẽ bằng Cọ Manga (`R`) trong 1 bước `Ctrl+Z`.
- **Webtoon mượt 0 đơ & TyperTools (`F5`):**
  - Đưa lệnh Khôi phục ảnh gốc (`Ctrl+R`) chạy hoàn toàn trên luồng nền kèm mảnh Undo co khít vùng đổi, triệt tiêu màn trắng đục Windows trên trang Webtoon dài.
  - Sửa triệt để đọc kịch bản `.docx` trong F5 (lọc ký tự ẩn Word, tách chuẩn Trang/SFX/lời thoại, chuột phải đổi dòng ghi chú).
- **Bảo mật V137 & Online Setup v1.3.7:**
  - Đóng gói Full Bảo Mật V137 (19 kho AES-256-GCM Vault, 66/66 PyArmor 9.2.7, xoay khóa IPC V137, ghim SHA-256 sidecar, phân quyền chuẩn WDAC/Smart App Control).
  - Cập nhật `TD_Manga_Studio_Online_Setup.exe` v1.3.7 tải tốc độ cao từ GitHub Releases `v1.3.7` kèm xác thực đầy đủ kích thước, `tail_hash` và `SHA-256`.

---

## [v1.3.4 PRO] — 26/11/2026

### Cải thiện & Sửa lỗi nổi bật
- **Cọ Phục hồi (`Y`):**
  - Sửa lỗi không phục hồi được khi tô đè lên nét vẽ từ Bộ 10 đầu bút vẽ Manga (`R`) và tẩy; đồng bộ chính xác kể cả khi kích thước ảnh gốc khác ảnh làm việc.
  - Khắc phục hoàn toàn lỗi xem trước vùng cọ bị lem ra ngoài mép tranh khi rê chuột quá biên.
  - Tối ưu mạnh tốc độ xử lý khi thả chuột cho **Cọ Phục hồi (`Y`)**, **Dấu sao chép (`S`)** và **Lấp dải màu (`P`)**, giảm rõ rệt độ trễ trên trang truyện độ phân giải cao và Webtoon dài.
  - Hỗ trợ **Hoàn tác / Làm lại (`Ctrl+Z` / `Ctrl+Y`)** và nút hoàn tác nét vẽ ổn định, chính xác từng bước.
- **Phím `Space` soi ảnh gốc:**
  - Sửa lỗi nhấn giữ phím `Space` để đối chiếu ảnh gốc sau khi chuyển trang hoặc chỉnh sửa bị tự động nhảy sang trang khác.
- **Bộ cài đặt trực tuyến (`Online Setup v1.3.4`):**
  - Chuyển nguồn tải chính sang **GitHub Releases** tốc độ cao, không giới hạn băng thông, giữ nguyên cơ chế tạm dừng/tiếp tục và kiểm tra nguyên vẹn `SHA-256`.

---

## [v1.3.3 PRO] — 25/11/2026

### Tính năng & Cải thiện
- **23 hiệu ứng chữ SFX:** Bổ sung **#23 Lăng kính RGB tách sắc 3 lớp kiểu Manhwa** cùng kho hiệu ứng tan biến, uốn cong theo đường dẫn, Gradient 360° và Clipping Mask.
- **Bộ 10 đầu bút vẽ Manga lớp Vector GPU:** Nét vẽ siêu sắc nét, không bị mờ sau khi thả chuột; nâng cấp **tái tạo nền chấm bi có màu (Colored Halftone)**.
- **Biên tập hộp thoại trực tiếp siêu tốc:** Bổ sung **Sao chép / Cắt / Dán hộp thoại xuyên trang (`Ctrl+C`/`X`/`V`/`D`)** giữ nguyên 100% SFX & Gradient, **menu chuột phải 3 cột** và **con trỏ gõ `|` trực tiếp trên tranh**.
- Tối ưu tính năng ghép/cắt trang Webtoon né bóng thoại, đóng dấu logo hàng loạt (`F12`) và xuất **file thiết kế `.PSD` nhiều layer**.

---

## [v1.3.2 PRO] — 19/11/2026

### Tính năng & Cải thiện
- Ra mắt trình cài đặt trực tuyến gọn nhẹ `TD_Manga_Studio_Online_Setup.exe` với giao diện Dark Mode và xác thực `SHA-256` tự động.
- Bổ sung Từ điển nhân vật & Xưng hô cố định (`F6`), lồng thoại siêu tốc phong cách TyperTools, xuất/nhập kịch bản Excel & Word và bộ kiểm tra lỗi QC toàn chương (`F7`/`F8`).
