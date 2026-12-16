# VL- Projects INFOR

Bảng xem tài liệu dự án từ Google Drive: trang PDF dàn theo nhóm, ô link mở file gốc (DWG, Excel…), tìm kiếm toàn văn (kể cả bản scan đã OCR), ghi chú dùng chung cho cả nhóm.

App: https://vinhluong98-ops.github.io/VL-PROJECTS-INFOR/

Một app dùng chung cho mọi dự án: mỗi dự án là một thư mục Drive có `_BOARD/` riêng, mở bằng link `?folder=<ID thư mục>` hoặc chọn ở ô chọn dự án trên thanh trên cùng (trình duyệt nhớ các dự án đã mở). Sửa app một lần là mọi dự án đều có.

## Cách hoạt động
1. `tools/build_board.py` chạy trên máy có thư mục dự án (Drive for desktop):
   ```
   python3 build_board.py "E:\GDRIVE\OS GROUP\16-SAN BAY DA NANG"
   ```
   Tạo `_BOARD/` trong thư mục dự án: `board.json` (bố cục), `index.json` (chữ từng trang), `pages/` (ảnh trang), `text/` (vị trí chữ để tô sáng), `groups.json` (quy tắc chia nhóm — sửa được).
   Cần: Python 3 + Pillow, poppler-utils (pdftoppm, pdftotext, pdfinfo), tesseract + gói tiếng Việt (vie); thêm `pypdf` để đọc chữ trong ghi chú PDF (comment của CĐT / tư vấn) cho tìm kiếm. Trang được dựng song song (`--jobs`, tối đa 8).
   File nén (.zip/.rar) chỉ hiện như link; PDF đã giải nén sẵn trong thư mục thì vào bảng bình thường.
2. Drive tự đồng bộ `_BOARD` lên mạng.
3. Mở app → đăng nhập Google → dán link thư mục dự án (hoặc ô chọn dự án → ＋ Mở dự án khác). Link chia sẻ cho nhóm: `.../?folder=<ID thư mục>`.

## Cấu hình
`config.js` → `clientId` (OAuth Client ID, loại Web application, origin = địa chỉ GitHub Pages).

### Cột / nhóm riêng của từng dự án (`_BOARD/groups.json`)
Cột chung của app: `BOQ`, `PERSP` (phối cảnh), `DWG` (bản vẽ), `SPEC`, `OTH` (các hồ sơ khác). Mỗi dự án thêm được cột riêng, đứng trước các cột chung:
```json
"cols":   [{"id": "APPR", "title": "APPROVAL – PHẢN HỒI CĐT", "match": ["^04-APPROVAL/"]}],
"groups": [{"id": "AP", "title": "Approval", "col": "APPR", "match": ["^04-APPROVAL/"]}, …]
```
`match` là regex so với đường dẫn tương đối (không phân biệt hoa thường, có dấu hay không dấu). Nhóm có `col` thì cố định ở cột đó. Sửa xong chạy lại `build_board.py` để cập nhật `board.json`. Ví dụ đầy đủ: `14-NARRA AN KHANH/_BOARD/groups.json`.

## Phím tắt
Kéo chuột / Space+kéo: di chuyển · Lăn chuột hoặc Ctrl+lăn: phóng to · Double-click trang: xem trang · Shift+1: xem toàn bộ · Ctrl+F: tìm · Enter/Shift+Enter: kết quả tiếp/trước · N: ghi chú · \ : danh mục · Esc: thoát.

## Thử không cần Google
Chạy web server tĩnh ở thư mục cha, mở `index.html?local=<đường dẫn thư mục dự án>/` (server cần trả thêm `_BOARD/filelist.json` = danh sách file của dự án).
