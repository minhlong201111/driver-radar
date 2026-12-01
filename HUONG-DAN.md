# Driver Radar AI — hướng dẫn cài bản thử

Đây là bản PWA mẫu, dùng miễn phí theo hướng ưu tiên nguồn mở. Ứng dụng chạy trong trình duyệt và có thể thêm biểu tượng lên màn hình Samsung. Nó không kết nối Green SM, không biết dữ liệu cuốc xe của hãng và không hiển thị nhu cầu khách trực tiếp.

## Bản này làm được gì

- Khi mở trang, trình duyệt hỏi quyền vị trí. Ứng dụng lấy một lần vị trí hiện tại, không dùng theo dõi nền hay cập nhật liên tục. Có thể bấm **Lấy vị trí** để làm mới.
- Hiển thị bản đồ và tìm tối đa 50 địa điểm dịch vụ gần đó (bệnh viện/phòng khám, khách sạn, bến xe, chợ, trung tâm thương mại).
- Cho ghi chuyến có khách/chạy rỗng, hoặc đánh giá khu vực vắng/có dấu hiệu hoạt động/vừa đón khách.
- Gợi ý dựa trên nhật ký gần đúng của bạn. Ví dụ, nếu từng đón được khách quanh đây thì có thể chờ thêm và đánh giá lại; nếu khu vực từng vắng thì cân nhắc điểm dịch vụ gần. Đây không phải dự báo số khách.
- Nhật ký lưu trong bộ nhớ trình duyệt trên thiết bị. Không có tài khoản, máy chủ riêng hay đồng bộ. Tọa độ trong nhật ký được làm tròn khoảng 0,001 độ (xấp xỉ 100 m); vị trí chính xác chỉ ở trong bộ nhớ khi trang đang mở. Có nút tải bản sao và xóa nhật ký.

## Đưa ứng dụng lên mạng miễn phí

Để GPS và cài PWA hoạt động, trang cần được mở bằng HTTPS. Cách miễn phí dễ làm là GitHub Pages. Với gói GitHub Free, kho lưu trữ cần để **công khai**; mã ứng dụng vì thế có thể xem được, nhưng nhật ký không nằm trong kho lưu trữ.

1. Trên máy tính, mở thư mục `driver-radar` đã tải về. Giữ tất cả 6 tệp cùng nhau: `index.html`, `app.js`, `style.css`, `manifest.json`, `sw.js`, `icon.svg`.
2. Đăng nhập hoặc tạo tài khoản tại [GitHub](https://github.com). Tạo kho mới tên `driver-radar`, chọn **Public**, rồi tạo kho.
3. Trong kho mới, chọn **Add file → Upload files**. Kéo 6 tệp bên trong thư mục `driver-radar` vào trang tải lên (đừng tải cả thư mục lồng vào một thư mục khác). Chọn **Commit changes**.
4. Mở **Settings → Pages**. Tại **Build and deployment**, chọn **Deploy from a branch**; chọn nhánh `main`, thư mục `/(root)`, rồi **Save**.
5. Chờ trang Pages báo đã phát hành, mở đường dẫn dạng `https://TEN-TAI-KHOAN.github.io/driver-radar/` bằng Chrome trên điện thoại.

GitHub Pages chỉ lưu và phát hành các tệp tĩnh. Nếu không muốn mã ứng dụng công khai, đừng dùng cách này với GitHub Free; hãy dùng dịch vụ lưu trữ riêng hoặc cấu hình khác trước khi nhập dữ liệu nhạy cảm. Bản này không có thông tin bí mật trong mã.

## Thêm lên màn hình Samsung A32

1. Mở liên kết Pages bằng **Chrome** trên điện thoại.
2. Khi Chrome hỏi quyền vị trí, chọn cho phép khi dùng trang. Ứng dụng chỉ lấy tọa độ một lần lúc mở và không gọi API theo dõi liên tục.
3. Chạm menu **⋮** của Chrome → **Thêm vào màn hình chính** hoặc **Cài đặt ứng dụng** → **Cài đặt/Thêm** (tên mục có thể khác đôi chút theo phiên bản Chrome).
4. Mở Driver Radar từ biểu tượng mới. Bật GPS và Internet để xem bản đồ và tìm địa điểm.

## Chi phí và giới hạn

- Không cần khóa API hay trả phí cho phần ứng dụng mẫu. GitHub Pages miễn phí cho kho công khai theo điều kiện gói Free.
- Bản đồ hiển thị từ OpenStreetMap; tìm điểm dịch vụ hỏi máy chủ Overpass công cộng. Hai dịch vụ này phụ thuộc Internet, có thể chậm, giới hạn yêu cầu, thiếu tên/địa điểm hoặc tạm không phản hồi. Hãy dùng nhẹ, không tự động tìm liên tục.
- Bản đồ/điểm dịch vụ có thể không chính xác mới nhất. Kiểm tra thực tế và tuân thủ luật giao thông; không chạy xe chỉ vì một điểm được đánh dấu.
- Dữ liệu nhật ký chỉ tồn tại trên trình duyệt hiện tại. Xóa dữ liệu trang, đổi trình duyệt hoặc máy có thể làm mất nhật ký; hãy tải bản sao nếu muốn giữ.
- Nếu sau này muốn phân tích dữ liệu nhiều ngày, cần thêm mẫu nhập và kiểm tra kết quả. Không nên gọi đó là AI dự báo nhu cầu thực khi chưa có dữ liệu khách đáng tin cậy.

## Nếu gặp lỗi

- Không hiện hộp thoại vị trí: trong Chrome vào thông tin trang → **Quyền** → **Vị trí: Cho phép**, bật GPS trên điện thoại, sau đó tải lại trang.
- Bản đồ trống: kiểm tra Internet; thử mở lại sau. Không chia sẻ vị trí chính xác công khai.
- Không cài được: kiểm tra đã mở đường dẫn `https://` hoàn chỉnh trong Chrome chưa; các tệp phải nằm ngay ở thư mục gốc của kho.
