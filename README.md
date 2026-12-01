# Shopee API Documentation Extractor

Công cụ web tĩnh (một tệp `index.html`, HTML + CSS + JavaScript thuần) để **nhập tệp HAR/JSON đã ghi lại**, xem các request/response API đã bắt được và **xuất tài liệu Markdown/JSON thân thiện với AI**.

> ⚠️ **Giới hạn quan trọng:** Công cụ chỉ xử lý lưu lượng mạng mà bạn đã tự ghi lại. Nó **không** tự duyệt/crawl cây tài liệu Shopee, **không** đăng nhập, **không** vượt qua giới hạn truy cập hay cơ chế chống tự động hoá, và **không** đảm bảo đầy đủ so với tài liệu API chính thức. Kết quả chỉ phản ánh những gì có trong tệp bạn nhập.

## Tính năng

- Nhập nhiều tệp `.har` / `.json` (chọn tệp hoặc kéo-thả); báo trạng thái từng tệp (thành công / nhập một phần / lỗi kèm lý do).
- Định dạng hỗ trợ: HAR chuẩn (`log.entries`), JSON có `entries`, `requests` (hoặc `data.requests`), hoặc mảng bản ghi ở gốc. Bản ghi dạng phẳng chấp nhận các trường như `url`, `method`, `headers`, `body`, `status`, `response`.
- Trích xuất: URL, method, đường dẫn endpoint, module (**suy luận** từ đường dẫn, được đánh dấu rõ), status, MIME type, query params, request headers, request body, response body (giải mã base64 khi có), thời gian.
- Lọc theo từ khoá (URL/endpoint/module), module, method (GET/POST/PUT/PATCH/DELETE/OTHER), ẩn tài nguyên tĩnh.
- Hai chế độ xem: **Endpoint (đã gộp)** và **Bản ghi gốc**.
- Gộp trùng không phá huỷ: nhóm theo `METHOD + origin + path`; các bản ghi giống hệt nhau (status, query — bỏ qua tham số biến động như `timestamp`/`sign` —, request body, response body) gộp thành một biến thể nhưng vẫn liệt kê mọi lần xuất hiện (tệp + số thứ tự). Biến thể khác nhau được giữ riêng.
- Ẩn dữ liệu nhạy cảm (bật mặc định) áp dụng cho cả xem trước và **mọi** tệp xuất.
- Giao diện tiếng Việt, responsive trên điện thoại.

## Định dạng xuất

| Tệp | Mục đích |
|---|---|
| `API_FULL.md` | Tài liệu Markdown đầy đủ: theo module → endpoint → biến thể, gồm query, headers, request body, response. Dùng để đưa cho AI/LLM đọc. |
| `API_INDEX.md` | Mục lục gọn: module, method, endpoint, host, status, số biến thể/lần xuất hiện. |
| `metadata.json` | Dữ liệu máy đọc được: thông tin tệp nguồn, thống kê, quy tắc gộp trùng, trạng thái sanitization và toàn bộ bản ghi. |
| `API_MODULE_<module>.md` | Markdown riêng cho từng module. |

Phần **Phạm vi xuất** cho phép chọn rõ ràng: *chỉ kết quả theo bộ lọc hiện tại* hoặc *toàn bộ dữ liệu đã nhập*. Phạm vi được ghi lại trong đầu mỗi tệp xuất. Bản xem trước có thể bị cắt ngắn, nhưng tệp tải về luôn đầy đủ.

## Sử dụng cục bộ

1. Tải repo về (hoặc chỉ tệp `index.html`).
2. Mở `index.html` bằng Chrome/Edge/Firefox/Safari bản mới. Không cần máy chủ, không cần cài đặt.

## Cách xuất HAR từ Chrome DevTools

1. Mở trang cần ghi lại, nhấn `F12` (hoặc `Ctrl+Shift+I` / `Cmd+Opt+I`) → tab **Network**.
2. Bật **Preserve log** nếu cần giữ log khi chuyển trang; có thể lọc **Fetch/XHR**.
3. Tải lại trang / thao tác để các request API xuất hiện.
4. Nhấp chuột phải vào danh sách request → **Save all as HAR with content** (Chrome mới: nút mũi tên tải xuống ở thanh công cụ Network → *Export HAR (with sensitive data)* nếu cần nội dung đầy đủ).
5. Kéo tệp `.har` vào công cụ.

## ⚠️ Quyền riêng tư & bảo mật

Tệp HAR thường chứa **cookie, token đăng nhập, chữ ký, khoá API, định danh tài khoản/cửa hàng và dữ liệu cá nhân**.

- Mọi xử lý diễn ra trong bộ nhớ trình duyệt. Không tải dữ liệu lên bất kỳ đâu; không lưu vào localStorage/IndexedDB/cookie. Trang khai báo Content-Security-Policy `connect-src 'none'` để chặn mọi kết nối mạng từ script.
- Chế độ **Ẩn dữ liệu nhạy cảm** (mặc định bật) thay giá trị bằng `[REDACTED]` cho: header nhạy cảm (`Authorization`, `Cookie`, `Set-Cookie`, CSRF, API key…), tham số query / khoá JSON / cặp `key=value` có tên chứa token, secret, password, session, signature, sign, api key, partner/shop/user id, email, phone…, cùng các mẫu văn bản như `Bearer …`, JWT, email, chuỗi hex dài.
- Tắt chế độ này sẽ hiện cảnh báo đỏ và tệp xuất sẽ được đánh dấu "SANITIZATION DISABLED".
- **Việc ẩn tự động không thể đảm bảo loại bỏ mọi bí mật hay dữ liệu cá nhân.** Luôn tự rà soát tệp xuất trước khi chia sẻ. Không commit tệp HAR hoặc tệp xuất vào Git (`.gitignore` đã chặn sẵn các tên phổ biến).

## Triển khai GitHub Pages

1. Vào repo trên GitHub → **Settings** → **Pages**.
2. **Source**: *Deploy from a branch*; **Branch**: `main`, thư mục `/ (root)` → **Save**.
3. Chờ 1–2 phút, trang sẽ có tại `https://<tài-khoản>.github.io/shopee-api-extractor/`.

Lưu ý: GitHub Pages cho **repo private** cần gói GitHub Pro/Team/Enterprise. Với tài khoản Free, cần chuyển repo sang public để dùng Pages (trang Pages luôn công khai, nhưng dữ liệu bạn nhập vẫn chỉ nằm trong trình duyệt của bạn).

## Phát triển

- Không có build, không framework, không thư viện ngoài, không backend, không cơ sở dữ liệu.
- Cấu trúc: `index.html`, `README.md`, `.gitignore`.

## Hướng phát triển (V2, chưa thực hiện)

Một trình crawl tự động cần thiết kế riêng (ví dụ extension trình duyệt, tự động hoá Playwright chạy cục bộ, hoặc nguồn dữ liệu/API được phép), do giới hạn same-origin/CORS, cơ chế đăng nhập và chống tự động hoá. Không bổ sung vào ứng dụng tĩnh này khi chưa được duyệt.
