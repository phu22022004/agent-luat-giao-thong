# Nhật ký dự án

## 2026-12-22

### Làm được
- Dựng repo: cấu trúc thư mục, venv, `.gitignore`, README. Push lên GitHub.
- Tải NĐ 168/2024 và NĐ 238/2026 từ vbpl.vn (bản `.doc`).
- Chuyển cả hai sang `.txt` UTF-8, đặt ở `data/interim/`.
- Chuyển cả hai sang `.docx` (LibreOffice headless) để `python-docx` đọc được sau này.

### Quyết định
- **Chọn bản `.doc` thay vì PDF.** PDF của NĐ 238 nặng 6.11 MB cho một văn bản 22 điều
  → là bản scan có dấu đỏ, không có lớp text. Bóc text từ đó phải OCR, mà OCR tiếng Việt
  trên văn bản scan hay sai dấu và sai số. Với văn bản pháp luật, một con số sai là một
  mức phạt sai. PDF giữ lại chỉ để đối chiếu tay ở bước B5.
- **Khi Save As ra `.txt`, KHÔNG tick "Insert line breaks".** Tick vào thì Word cắt dòng
  theo độ rộng hiển thị, băm nát khoản/điểm. Không tick thì mỗi đoạn trong Word = một dòng
  trong `.txt` — đúng thứ `ingest.py` cần (pipeline B1: "giữ cấu trúc dòng").

### Lỗi mắc phải
- Suýt lưu nội dung NĐ 168 dưới tên `nd238.txt`.
- Lưu `.txt` nhầm vào `data/raw/` thay vì `data/interim/` (hộp Save As mặc định mở ở
  thư mục chứa file nguồn).

→ **Luật rút ra: không tin tên file, chỉ tin dòng `Số:` trong nội dung.**
  Sẽ thêm `assert` kiểm tra số hiệu văn bản vào `ingest.py`.

### Phát hiện cho GĐ 0 / bước B3
- **Tiêu đề mỗi Điều của NĐ 238 đã chứa sẵn địa chỉ đích trong NĐ 168.**
  Ví dụ: `Điều 1. Sửa đổi, bổ sung một số điểm của khoản 3 Điều 3`
  → bóc thẳng ra được `{loai: "sua_doi", muc_tieu: {dieu: 3, khoan: 3}}`.
  Schema `amendment_op` ánh xạ trực tiếp từ cấu trúc văn bản, không phải đoán mò.
- Cũng chính dòng đó có **hai chữ "Điều" với hai nghĩa khác nhau**: `Điều 1` là số điều
  của NĐ 238, `Điều 3` là điều đích trong NĐ 168. Luật nhận dạng bắt buộc phải là
  `startswith` ở đầu dòng, không được dùng `"Điều" in dong`.
- Trong `nd168.txt`: tiêu đề nghị định bị tách thành 4 dòng; `Chương I` nằm riêng một dòng
  tách khỏi tên chương; dòng `Điều 1.` có khoảng trắng thụt đầu → bắt buộc `.strip()`
  trước mọi `startswith`.

### Nợ kỹ thuật
- Bước `.doc` → `.txt` đang làm tay bằng Word. Theo thiết kế B1 phải là script.
  Hẹn viết lại bằng `python-docx` ở tuần 10 (tuần trả nợ kỹ thuật).

### Chưa làm
- `ingest.py` — chuyển sang T4 23/12.
