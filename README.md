# Công cụ hồ sơ nhật ký mã số vùng trồng (MSVT)

Công cụ chạy trên trình duyệt, không cần cài đặt, để lập bộ hồ sơ mã số vùng trồng sầu riêng xuất khẩu Trung Quốc từ file Excel xuất từ Agribase:

- 5 nhật ký song ngữ Việt – Trung (canh tác, sâu bệnh, phân thuốc, bẫy/điều tra, ra vào vườn).
- 06 Bảng câu hỏi vùng trồng (种植场调查表) theo cấu trúc các hồ sơ đã được duyệt, kèm Phụ lục 1 (ảnh minh họa, nhật ký điện tử có mã QR) và Phụ lục 2 (ảnh vệ tinh từng lô có ranh giới lô).

## Cách dùng

1. Mở trang công cụ (GitHub Pages của repo này).
2. Nhập file Excel vùng trồng (3 sheet: Vùng trồng, Nông hộ, Lô đất), hoặc nhập nguyên bộ hồ sơ MVT dạng .zip (file Word “Bộ hồ sơ MVT”, tờ khai từng hộ, ảnh địa chính từng lô đặt tên “Ảnh địa chính Họ tên - Mã lô.jpg”). Ảnh địa chính được gán tự động vào Phụ lục 2 của bảng câu hỏi.
3. Nhập kết quả kiểm tra thực tế, chỉnh phiếu khảo sát, tải ảnh, rồi tải hồ sơ (.docx / .zip).

## Mẫu quy trình có sẵn

- Quy trình Buôn Hồ (mẫu chuẩn, mặc định cho mọi xã/phường): vụ từ 01/11, 9 giai đoạn theo nhật ký HTX Đoàn Kết Buôn Hồ. Tên thuốc, hoạt chất, đối tượng và cách ly (14 ngày) theo góp ý chuyên gia 19/11/2026. Diễn biến sâu bệnh mẫu 8–10 lần/lô/vụ (một số đợt chỉ ở khoảng 50–60% số lô), lịch các lô lệch nhau đến 6 ngày; không có ruồi đục quả, rệp sáp trong mẫu – chỉ ghi khi nhập kết quả kiểm tra thật.
- Quy trình Ea Kly: vụ từ 07/09, 8 giai đoạn, thu hoạch 07/08–06/09; lấy từ sổ nhật ký canh tác mẫu Vùng 07 HTX Nông nghiệp Xanh Krông Pắk (xã Ea Kly). Tên thuốc đã sửa chính tả, cách ly 14 ngày như mẫu Buôn Hồ, các thuốc chưa đánh dấu đã đối chiếu danh mục. Chọn tay ở tab Quy trình.
- Quy trình Đắk Lắk: vụ từ 01/09, 8 giai đoạn.

Chọn ở tab 2, ô "Áp dụng mẫu quy trình…".

## Quy trình riêng của doanh nghiệp

Tab Quy trình > “Tải quy trình ra Excel” cho file mẫu đã điền sẵn quy trình hiện tại (mùa vụ, giai đoạn, vật tư, công việc, sâu bệnh, diễn biến mẫu, bẫy). Sửa theo quy trình của doanh nghiệp rồi “Nhập quy trình từ Excel”: công cụ kiểm tra liên kết mã, báo lỗi và lưu ý trước khi áp dụng cho xã/phường.

## Xuất nhật ký canh tác sang FarmBase

Tab 3, thẻ "Xuất nhật ký canh tác sang FarmBase": chọn file NKCT xuất từ FarmBase của đúng vùng và mùa vụ, rồi tải file nhập theo mẫu 15 cột của FarmBase (dòng mới để trống ID). Chỉ gồm việc đến hôm nay và các lần kiểm tra đã nhập kết quả thực tế.

## Lưu ý về dữ liệu

- Dữ liệu và ảnh được lưu trên trình duyệt của máy đang dùng (IndexedDB), không gửi lên máy chủ. Máy khác hoặc trình duyệt khác sẽ không thấy.
- Dùng mục Sao lưu JSON để chuyển dữ liệu sang máy khác (ảnh không nằm trong file sao lưu).
- Kết quả bẫy và sâu bệnh chỉ lấy từ số liệu người dùng nhập; hồ sơ còn dùng dữ liệu mẫu sẽ in chữ BẢN NHÁP.

## Hồ sơ ISPM 6 (file 04) và nhịp giám sát

- File 04 tách theo từng lô của từng hộ, ghi "Hộ … – Lô số N" (N trùng số thứ tự lô ở phiếu 06), mã bẫy B1, B2, B3; không dùng mã lô hệ thống.
- Mỗi lô có 4 mục: danh sách bẫy, kiểm tra bẫy, điều tra 5 điểm, thay mồi pheromone và vệ sinh bẫy. File 04 ghi đủ mọi lần kiểm tra theo lịch ở cả chế độ Đầy đủ và Thu gọn.
- Lần kiểm tra chưa nhập kết quả ghi là "Dự kiến, chờ xác nhận", để trống số ruồi và kết quả; công cụ không tự ghi "không phát hiện" hay "đã thay mồi". Bộ hồ sơ còn lần chưa nhập thì in chữ BẢN NHÁP.
- Ngày thay mồi dự kiến lấy theo lịch, khoảng 8 tuần/lần (sửa ở tab Quy trình, mục Giám sát ISPM 6). Ngày thay thật lấy từ ô "Thay mồi" ở bảng kết quả kiểm tra của lô.
- Câu chữ ghi tần suất mềm: kiểm tra bẫy "khoảng 2 tuần/lần", thay mồi "khoảng 8 tuần/lần hoặc theo nhãn mồi", điều tra 5 điểm "khoảng 4 tuần/lần".
- Nhật ký canh tác (01) và nhật ký ra vào (05) không liệt kê các lần chỉ kiểm tra bẫy mà không phát hiện gì; các lần đó nằm ở file 04. Phiếu 06: số lần kiểm tra ruồi đục quả = số lần kiểm tra bẫy, rệp sáp = số đợt điều tra 5 điểm.

## Định dạng in

Times New Roman, chữ Hán SimSun; bảng rộng bằng khổ chữ của trang; chữ trong bảng 7,5 (file 01, 03) hoặc 8; lề trái/phải 1,5 cm, trên/dưới 1,3 cm; tiêu đề đi liền bảng.
