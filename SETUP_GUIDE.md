# Hướng dẫn Setup Khảo sát Thu nhập 2026

## Bước 1: Tạo Google Sheets nhận data

1. Vào [Google Sheets](https://sheets.google.com) → Tạo spreadsheet mới
2. Đặt tên: `Khảo sát Thu nhập 2026 - Responses`
3. Ở Sheet1, tạo header row (dòng 1) với các cột:

```
timestamp | A0 | A1 | A2 | A3 | A4 | B1 | B2 | B3 | B4 | C1 | C2 | C3 | C4 | C5 | C6 | D1 | D2 | D3 | E1 | E2 | E3 | E4 | F1 | F2 | F3 | F4 | F5 | G1 | G2 | G3 | H1 | H2 | H3 | H4 | H5
```

## Bước 2: Tạo Google Apps Script

1. Trong Google Sheets → Menu **Extensions** → **Apps Script**
2. Xóa code mặc định, paste đoạn sau:

```javascript
function doPost(e) {
  try {
    var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    var data = JSON.parse(e.postData.contents);

    // Thứ tự cột phải khớp với header
    var fields = [
      'timestamp','A0','A1','A2','A3','A4',
      'B1','B2','B3','B4',
      'C1','C2','C3','C4','C5','C6',
      'D1','D2','D3',
      'E1','E2','E3','E4',
      'F1','F2','F3','F4','F5',
      'G1','G2','G3',
      'H1','H2','H3','H4','H5'
    ];

    var row = fields.map(function(f) { return data[f] || ''; });
    sheet.appendRow(row);

    return ContentService
      .createTextOutput(JSON.stringify({status: 'ok'}))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService
      .createTextOutput(JSON.stringify({status: 'error', message: err.toString()}))
      .setMimeType(ContentService.MimeType.JSON);
  }
}
```

3. Lưu (Ctrl+S), đặt tên project: `Survey Receiver`

## Bước 3: Deploy Apps Script

1. Click **Deploy** → **New deployment**
2. Type: **Web app**
3. Settings:
   - Description: `Khảo sát Thu nhập 2026`
   - Execute as: **Me**
   - Who has access: **Anyone**
4. Click **Deploy** → **Authorize access** (chọn tài khoản Google)
5. Copy **Web app URL** (dạng `https://script.google.com/macros/s/xxx/exec`)

## Bước 4: Cập nhật URL vào form

Mở file `survey/index.html`, tìm dòng:
```javascript
const GOOGLE_SCRIPT_URL = '';
```

Thay bằng URL vừa copy:
```javascript
const GOOGLE_SCRIPT_URL = 'https://script.google.com/macros/s/xxx/exec';
```

## Bước 5: Deploy lên GitHub Pages

```bash
# Từ thư mục gốc repo
git add survey/
git commit -m "Add compensation survey 2026"
git push

# Vào GitHub repo → Settings → Pages
# Source: Deploy from a branch
# Branch: main → /survey (hoặc / root)
# Save
```

URL sẽ là: `https://<username>.github.io/<repo-name>/survey/`

## Bước 6: Test

1. Mở URL survey trên browser
2. Điền thử 1 response
3. Kiểm tra Google Sheets xem data có vào không
4. Test trên mobile

## Lưu ý

- **Giới hạn 1 lần submit**: Hiện tại form cho phép submit nhiều lần. Nếu cần giới hạn, có thể thêm logic check trùng tên trong Apps Script.
- **Không thu thập email**: Form không yêu cầu đăng nhập Google.
- **F5 conditional**: Câu F5 chỉ hiển thị khi chọn "Nhóm 3 — Hỗ trợ" ở A3.
