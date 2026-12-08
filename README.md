<p align="center">
  <img src="docs/icon.png" width="112" alt="NANO All Tools">
</p>

<h1 align="center">NANO All Tools</h1>

<p align="center">
  Bộ công cụ xử lý file chạy hoàn toàn trên máy bạn: PDF, ảnh, văn phòng, video, âm thanh, file nén, dữ liệu và bảo mật.<br>
  File không bị gửi đi đâu.
</p>

<p align="center">
  <a href="https://github.com/congluuit/NANOAllTool-Releases/releases/latest"><b>Tải bản mới nhất cho Windows</b></a>
</p>

![Bàn làm việc](docs/screenshots/home.png)

## Cài đặt

1. Vào trang [Releases](https://github.com/congluuit/NANOAllTool-Releases/releases/latest), tải file `NANO-All-Tools_<phiên bản>_x64-setup.exe`.
2. Chạy file cài. App cài cho tài khoản Windows đang dùng, không cần quyền quản trị.
3. Nếu Windows SmartScreen hiện cảnh báo "Windows protected your PC", bấm **More info** rồi **Run anyway**. Cảnh báo này xuất hiện vì bộ cài chưa có chứng chỉ ký mã của Microsoft.

Cần bản MSI để cài qua chính sách công ty thì tải file `.msi` trong cùng trang.

## Cập nhật tự động

App tự kiểm tra bản mới khi mở. Có bản mới thì một dải thông báo hiện ở đầu cửa sổ, kèm ghi chú thay đổi. Bấm cập nhật, app tải về, kiểm tra chữ ký rồi tự khởi động lại. Có thể kiểm tra thủ công trong **Cài đặt > Cập nhật**.

Mỗi bản cập nhật được ký bằng khóa riêng của NANO. App từ chối mọi file cập nhật không khớp chữ ký.

## Mở file là có gợi ý

Kéo file vào cửa sổ hoặc bấm **Thả file mới**. App đọc magic bytes để biết định dạng thật của file, chuyển sang đúng studio và gợi ý vài công cụ hợp với file đó ở cột bên phải. Không cần cuộn tìm trong danh sách dài.

Trong Explorer, chuột phải lên file sẽ thấy menu NANO với các công cụ hợp với loại file đó: PDF có gộp, nén, đặt mật khẩu; video có nén vừa dung lượng, cắt đoạn, tách âm thanh; và tương tự cho các loại khác. Bật trong **Cài đặt > Tích hợp**.

`Ctrl+K` mở bảng tìm lệnh. Gõ vài chữ, kể cả không dấu, là ra công cụ cần dùng.

![Bảng tìm lệnh](docs/screenshots/palette.png)

## Các studio

### PDF

Sắp xếp, xoay, xóa, nhân bản trang. Gộp, tách, nén. PDF sang ảnh và ảnh sang PDF. Chữ chìm, đánh số trang, đặt và gỡ mật khẩu AES-256, sửa metadata. Cắt lề, bôi đen thông tin (xóa hẳn nội dung bên dưới), nhiều trang trên một tờ. Trích chữ, trích ảnh, nhận dạng chữ (OCR), sửa file lỗi, ký tên.

**Ghép vùng** cắt các vùng từ nhiều PDF rồi xếp lên một tờ giấy, giữ nguyên nét vector. **Auto-Pack** tự cắt lề trắng và xếp kín tờ giấy, có đường cắt, hợp để in tem, nhãn, hóa đơn nhỏ.

![PDF Studio](docs/screenshots/pdf.png)

### Ảnh

Đổi định dạng (PNG, JPG, WebP, AVIF, HEIC), đổi cỡ, nén, cắt, xoay. Tách nền, in ảnh thẻ, đóng dấu chữ hoặc logo, đọc mã QR, tạo bộ favicon, xóa EXIF và vị trí GPS.

![Image Studio](docs/screenshots/image.png)

### Video

Nén vừa dung lượng để gửi qua Zalo, Messenger, email (chọn nơi gửi, app tự tính bitrate). Nén thường, đổi định dạng, cắt đoạn, nối video, xoay, lật, tắt tiếng, tạo GIF, chụp một khung hình. Gắn phụ đề mềm hoặc in cứng phụ đề tiếng Việt vào hình. Tách âm thanh, xóa metadata.

![Video Studio](docs/screenshots/video.png)

### Âm thanh

Sóng âm có màu theo độ to: đoạn nhỏ nhạt, đoạn lớn đậm, chỗ bị vỡ tiếng có vạch đỏ. Kéo trên sóng âm để chọn đoạn cần cắt. Cắt có fade, đổi định dạng, cân bằng âm lượng, cắt khoảng lặng, đổi tốc độ, chia đoạn, nối file, sửa tag và ảnh bìa.

**Giọng nói sang chữ** chạy Whisper ngay trên máy, ra file phụ đề `.srt` và văn bản `.txt`, nghe được tiếng Việt.

![Audio Studio](docs/screenshots/audio.png)

### Dữ liệu

Kiểm tra, định dạng và chuyển qua lại JSON, YAML, TOML, CSV, XML, Parquet. Sửa CSV bị lỗi font tiếng Việt khi mở bằng Excel. Phân tích file HAR, đọc chứng chỉ SSL, giải mã JWT, đọc file log lớn, che thông tin nhạy cảm, so sánh hai file.

![Data Studio](docs/screenshots/data.png)

### Bảo mật

Nhận dạng định dạng thật bằng magic bytes và báo file giả đuôi. Tính hash (MD5, SHA1, SHA256, SHA512, BLAKE3), kiểm tra checksum, so sánh hai file, tìm byte, xem hex. Mã hóa và giải mã file bằng mật khẩu, xóa metadata.

![Security Studio](docs/screenshots/security.png)

### Còn có

- **Văn phòng**: Word, Excel, PowerPoint, Markdown sang PDF, HTML, văn bản; gộp nhiều bảng tính; lấy ảnh nhúng ra; xóa thông tin tác giả.
- **File nén**: xem bên trong và giải nén chọn lọc zip, 7z, rar, tar; đóng gói mới; đổi định dạng nén.
- **Kho chữ ký**: vẽ tay, gõ chữ ký, hoặc tải ảnh lên (tự tách nền trắng), rồi đặt lên trang PDF.
- **Hàng loạt**: đổi tên theo mẫu và số thứ tự, tìm file trùng, xem dung lượng thư mục dạng bản đồ ô vuông.

## Giao diện sáng và tối

Có tiếng Việt và tiếng Anh. Chọn giao diện tối, sáng hoặc theo hệ thống ở thanh trên cùng.

![Giao diện sáng](docs/screenshots/light.png)

## Engine đi kèm

Một số công cụ cần engine ngoài: FFmpeg cho video và âm thanh, qpdf cho vài thao tác PDF, Tesseract cho OCR, Whisper cho giọng nói sang chữ. App không đóng gói sẵn để bộ cài nhẹ. Lần mở đầu tiên, app đề nghị tải bản chính thức và kiểm tra SHA-256 trước khi cài. Có thể bỏ qua rồi cài sau trong **Cài đặt > Engine**.

## Dòng lệnh

Bộ cài kèm lệnh `nano` cho script và AI agent. Bật "Thêm `nano` vào PATH" trong **Cài đặt > Tích hợp**.

```powershell
nano inspect "hoa-don.pdf"
nano pdf merge a.pdf "b.pdf:1-3" -o gop.pdf
nano image convert anh-1.jpg anh-2.jpg --format webp --max-width 1600
nano capabilities --json
```

Thêm `--json` vào bất kỳ lệnh nào để nhận kết quả dạng JSON.

## Báo lỗi

Mở một [issue](https://github.com/congluuit/NANOAllTool-Releases/issues) kèm phiên bản app (xem trong **Cài đặt > Cập nhật**) và các bước để gặp lỗi.
