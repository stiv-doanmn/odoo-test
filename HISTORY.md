# Lịch sử phát triển odoo-test

## 2.8.0 · 17/12/2026

- Thêm luồng xác minh bằng hai judge. Runner ghi kết quả sơ bộ và lưu ảnh chụp, ảnh bằng chứng từng bước cùng danh sách phần tử hiển thị. Hai judge đối chiếu từng điều kiện đã duyệt trước khi bảng quyết định chốt kết quả.
- Thêm vòng xử lý bất đồng và kết quả `UNDETERMINED`. Thêm ca đối chứng có điều kiện sai để đo chất lượng judge và mở lại các PASS liên quan nếu judge chấp nhận điều kiện đó.
- Sửa đồng bộ ngôn ngữ khi ghi thiết lập qua RPC và kiểm tra lại ngôn ngữ của profile trước mỗi case.

## 2.6.0–2.7.0 · 16–17/12/2026

- Đặt bước kiểm tra ngôn ngữ, sitemap, profile, kết nối PgAdmin và yêu cầu ngày giờ trước khi chạy batch. Thêm phân loại FAIL giữa lỗi sản phẩm, script, môi trường và tài liệu thiết kế.
- Cải tiến dashboard theo bố cục danh sách và chi tiết, thêm quản lý workspace, điều hướng ảnh trước/sau, ổn định cập nhật trực tiếp và sửa cuộn toàn trang.
- Sửa cách chọn phương án đầu tiên khi danh sách gợi ý trả kết quả khác dự kiến và chờ dialog xuất hiện sau thao tác click.

## 2.4.0–2.5.1 · 14–15/12/2026

- Chuyển sang chạy batch dùng chung trình duyệt theo nhóm profile. Ghi sự kiện theo bước, phân loại lỗi, đánh dấu bước chưa chạy, lưu script theo từng lần thử và chặn script sai quy tắc trước khi mở trình duyệt.
- Bổ sung `o.oracle` và kiểm tra evidence theo từng điều kiện mong đợi. Thêm vòng sửa script cho case BLOCKED, bảo vệ dữ liệu dùng chung khi chạy song song và cho phép mô tả thao tác UI bổ sung bằng `o.free('ui')`.
- Mở rộng xử lý dialog, menu lựa chọn, điều khiển bị ẩn và từ vựng theo môi trường. Sửa các tình huống mất đồng bộ UI, khôi phục runner, lịch và thiết lập chung.

## 2.1.0–2.3.0 · 08–12/12/2026

- Đóng gói plugin đa CLI với hooks và các lệnh khởi tạo, chạy, xem tiến độ, chạy lại và lưu bài học. Tích hợp sitemap, chỉ mục tài liệu thiết kế và knowledge vào phân tích testcase.
- Thêm màn hình duyệt, câu hỏi cần xử lý, dòng sự kiện trực tiếp và cơ chế giữ lại PASS có cảnh báo. Bổ sung tải trực tiếp báo cáo Excel và bằng chứng theo từng case.
- Thêm FormSim và đối chiếu với giao diện thật. Sửa xử lý statusbar, field và dòng x2many trong tab chưa mở, context mặc định của action, domain lựa chọn và onchange trên model dòng. Sửa đọc/ghi mailbox trên Windows và khôi phục giá trị dòng sau onchange.

## 2.0 · 03–06/12/2026

- Làm lại runtime theo hướng script Python có thể chạy lại, với thư viện thao tác UI Odoo, màn hình duyệt, trình xem sitemap và bộ đóng gói cho Windows.
- Bổ sung bằng chứng Playwright trực tiếp, hỗ trợ widget quan hệ, chọn lựa mặc định và tiếp tục từ bước lỗi sau khi sửa script. Cải thiện chẩn đoán dialog đang mở và hiển thị replay từ dashboard.

## 0.1–0.2.1 · 19/11–02/12/2026

- Khởi đầu từ skill kiểm thử Odoo theo workbook bằng Playwright. Phát triển quy trình duyệt, chạy và replay, bằng chứng từng bước, kiểm thử hồi quy trên nhiều môi trường và phân quyền quyết định giữa tài liệu thiết kế, testcase và giao diện.
- Bổ sung bằng chứng truy vấn qua PgAdmin và điều phối theo case. Sửa xác minh kết quả, định tuyến replay, điều hướng, dialog PgAdmin, tiến trình bị treo, phát hiện Python trên Windows và tái sử dụng trình duyệt.
