# Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) — Website Du Lịch

**Dự án**: Hệ thống Đặt Tour & Dịch vụ Du lịch Trực tuyến (**Website Du Lịch**)  
**Mã dự án Jira**: `WDL`  
**Phiên bản**: `1.0`  

---

## 1. Mục tiêu và Phạm vi hệ thống

Hệ thống **Website Du Lịch** cho phép khách hàng tìm kiếm, tra cứu thông tin tour du lịch, đặt tour trực tuyến, thanh toán, theo dõi đơn hàng và đánh giá dịch vụ; đồng thời hỗ trợ quản trị viên quản lý danh mục tour, lịch khởi hành, đơn đặt tour, khuyến mãi và thống kê doanh thu.

## 2. Tác nhân hệ thống (Actors)

| Mã tác nhân | Tên tác nhân | Mô tả |
|---|---|---|
| `ACT-01` | Khách vãng lai (Guest) | Xem trang chủ, tìm kiếm, lọc và xem chi tiết tour du lịch. |
| `ACT-02` | Khách hàng (Customer) | Đăng ký/đăng nhập, đặt tour, thanh toán, hủy tour, lưu yêu thích, đánh giá và gửi hỗ trợ. |
| `ACT-03` | Quản trị viên (Admin / Nhân viên điều hành) | Quản lý tour, lịch khởi hành, đơn đặt tour, mã khuyến mãi, đánh giá và xem báo cáo doanh thu. |
| `ACT-04` | Cổng thanh toán & Email (External System) | Xử lý giao dịch thanh toán trực tuyến (VNPay/MoMo) và gửi email xác nhận vé điện tử. |

## 3. Phân nhóm Epic (Module chức năng)

| Mã Epic | Tên Epic | Phạm vi |
|---|---|---|
| `EPIC-01` | Quản lý tài khoản & Phân quyền người dùng | Đăng ký, đăng nhập, quên mật khẩu, hồ sơ cá nhân, phân quyền. |
| `EPIC-02` | Khám phá, Tìm kiếm & Xem thông tin Tour du lịch | Trang chủ, điểm đến nổi bật, tìm kiếm/lọc đa tiêu chí, chi tiết lịch trình. |
| `EPIC-03` | Đặt Tour, Khuyến mãi & Thanh toán trực tuyến | Đặt tour, thông tin hành khách, voucher, thanh toán online, vé điện tử, lịch sử/hủy tour. |
| `EPIC-04` | Chăm sóc khách hàng & Tương tác | Yêu thích (Wishlist), so sánh tour, đánh giá/xếp hạng sao, gửi hỗ trợ & thông báo email. |
| `EPIC-05` | Quản trị hệ thống & Báo cáo thống kê | CRUD Tour/lịch khởi hành, xử lý đơn đặt & hoàn tiền, quản lý voucher/đánh giá, thống kê doanh thu. |
| `EPIC-06` | Yêu cầu phi chức năng & Quản lý thay đổi (NFR & CR) | Responsive UI, bảo mật thanh toán/dữ liệu, hiệu năng, sao lưu/sẵn sàng và yêu cầu thay đổi. |

---

## 4. Danh sách Yêu cầu Chức năng (Functional Requirements)

### EPIC-01: Quản lý tài khoản & Phân quyền người dùng
- **FR-01 — Đăng ký tài khoản khách hàng** *(Sprint 1 | Priority: High | 3 SP)*
  - *User Story*: Là một khách vãng lai, tôi muốn đăng ký tài khoản bằng email và số điện thoại để có thể đặt tour và theo dõi lịch sử giao dịch.
  - *Tiêu chí nghiệm thu (AC)*: Kiểm tra định dạng email/SĐT, email không trùng lặp, mật khẩu tối thiểu 8 ký tự (có chữ hoa, chữ thường, số), gửi email/OTP xác thực trước khi kích hoạt.
- **FR-02 — Đăng nhập, đăng xuất và khôi phục mật khẩu** *(Sprint 1 | Priority: Highest | 3 SP)*
  - *User Story*: Là một người dùng, tôi muốn đăng nhập an toàn và khôi phục mật khẩu khi quên để truy cập đúng quyền hạn của mình.
  - *AC*: Đăng nhập đúng email/mật khẩu chuyển về trang phù hợp theo vai trò (Customer/Admin); khóa tạm thời sau 5 lần nhập sai liên tiếp; chức năng Quên mật khẩu gửi link đặt lại có hiệu lực 15 phút.
- **FR-03 — Quản lý hồ sơ cá nhân và đổi mật khẩu** *(Sprint 1 | Priority: Medium | 2 SP)*
  - *User Story*: Là một khách hàng, tôi muốn cập nhật họ tên, số điện thoại, địa chỉ và đổi mật khẩu để quản lý thông tin liên hệ khi đi tour.
  - *AC*: Cập nhật thông tin lưu thành công; đổi mật khẩu yêu cầu nhập đúng mật khẩu cũ; hiển thị thông báo rõ ràng.

### EPIC-02: Khám phá, Tìm kiếm & Xem thông tin Tour du lịch
- **FR-04 — Hiển thị trang chủ và danh mục điểm đến nổi bật** *(Sprint 1 | Priority: High | 3 SP)*
  - *User Story*: Là một khách vãng lai, tôi muốn xem banner tour hot, danh mục tour trong/ngoài nước và điểm đến nổi bật ngay tại trang chủ.
  - *AC*: Trang chủ hiển thị thanh tìm kiếm nhanh, nhóm tour nổi bật, tour giảm giá và danh mục theo vùng miền; dữ liệu lấy động từ CSDL.
- **FR-05 — Tìm kiếm và lọc Tour đa tiêu chí** *(Sprint 2 | Priority: Highest | 5 SP)*
  - *User Story*: Là một khách hàng, tôi muốn tìm kiếm tour theo từ khóa điểm đến, ngày khởi hành, khoảng giá, thời lượng và sắp xếp kết quả để chọn tour phù hợp ngân sách.
  - *AC*: Hỗ trợ lọc đồng thời theo điểm đi/đến, khoảng giá, ngày khởi hành, số ngày; sắp xếp theo giá tăng/giảm, phổ biến; hiển thị thông báo thân thiện khi không có kết quả.
- **FR-06 — Xem chi tiết Tour, lịch trình và chính sách** *(Sprint 2 | Priority: Highest | 5 SP)*
  - *User Story*: Là một khách hàng, tôi muốn xem thư viện ảnh, lịch trình chi tiết từng ngày, giá người lớn/trẻ em, số chỗ còn nhận và điều kiện hủy tour trước khi đặt.
  - *AC*: Hiển thị đủ gallery ảnh, lịch trình theo ngày, dịch vụ bao gồm/không bao gồm, lịch khởi hành còn chỗ và đánh giá trung bình từ khách đã đi.

### EPIC-03: Đặt Tour, Khuyến mãi & Thanh toán trực tuyến
- **FR-07 — Đặt Tour và nhập thông tin hành khách** *(Sprint 2 | Priority: Highest | 5 SP)*
  - *User Story*: Là một khách hàng, tôi muốn chọn ngày khởi hành, số lượng người lớn/trẻ em và nhập thông tin hành khách để tạo đơn đặt tour.
  - *AC*: Kiểm tra số chỗ còn trống theo thời gian thực (không cho đặt vượt số chỗ); tự động tính tổng tiền; tạo đơn ở trạng thái `Chờ thanh toán` và giữ chỗ trong 15 phút.
- **FR-08 — Áp dụng mã giảm giá (Voucher) khi thanh toán** *(Sprint 2 | Priority: Medium | 3 SP)*
  - *User Story*: Là một khách hàng, tôi muốn nhập mã giảm giá ở bước đặt tour để được giảm trực tiếp vào tổng chi phí.
  - *AC*: Kiểm tra mã hợp lệ, còn hạn, còn lượt dùng và đạt giá trị đơn tối thiểu; cập nhật lại số tiền thanh toán ngay lập tức; báo lỗi cụ thể nếu mã không hợp lệ.
- **FR-09 — Thanh toán trực tuyến và xuất vé điện tử** *(Sprint 2 | Priority: Highest | 8 SP)*
  - *User Story*: Là một khách hàng, tôi muốn thanh toán qua VNPay/MoMo hoặc chuyển khoản để hoàn tất giữ chỗ và nhận vé điện tử qua email.
  - *AC*: Tích hợp callback xác minh giao dịch thành công/thất bại; cập nhật trạng thái đơn sang `Đã thanh toán`; sinh mã booking/QR vé điện tử và gửi email xác nhận tự động.
- **FR-10 — Xem lịch sử đặt Tour và yêu cầu hủy Tour** *(Sprint 2 | Priority: High | 5 SP)*
  - *User Story*: Là một khách hàng, tôi muốn xem danh sách các tour đã đặt, trạng thái thanh toán và gửi yêu cầu hủy tour theo quy định hoàn tiền.
  - *AC*: Xem chi tiết từng đơn hàng; chỉ cho phép hủy khi chưa khởi hành và thỏa điều kiện thời gian; tính toán tỷ lệ phí hủy hiển thị cho khách xác nhận.

### EPIC-04: Chăm sóc khách hàng & Tương tác
- **FR-11 — Lưu Tour yêu thích (Wishlist) và So sánh Tour** *(Sprint 3 | Priority: Low | 3 SP)*
  - *User Story*: Là một khách hàng, tôi muốn lưu các tour quan tâm vào danh sách yêu thích và so sánh tối đa 3 tour về giá, lịch trình, dịch vụ.
  - *AC*: Nút lưu/bỏ lưu cập nhật tức thì; bảng so sánh đối chiếu song song giá, thời lượng, khách sạn, phương tiện, điểm khởi hành.
- **FR-12 — Đánh giá và xếp hạng sao sau khi đi Tour** *(Sprint 3 | Priority: Medium | 3 SP)*
  - *User Story*: Là một khách hàng đã hoàn thành tour, tôi muốn chấm điểm (1–5 sao) và viết nhận xét kèm ảnh để chia sẻ trải nghiệm.
  - *AC*: Chỉ khách có đơn ở trạng thái `Hoàn thành` mới được gửi đánh giá cho tour đó; cập nhật lại điểm sao trung bình của tour.
- **FR-13 — Gửi yêu cầu tư vấn / hỗ trợ trực tuyến** *(Sprint 3 | Priority: Medium | 3 SP)*
  - *User Story*: Là một khách hàng, tôi muốn gửi câu hỏi tư vấn lịch trình hoặc khiếu nại qua biểu mẫu liên hệ để nhân viên phản hồi kịp thời.
  - *AC*: Biểu mẫu kiểm tra dữ liệu đầu vào, lưu ticket hỗ trợ kèm mã tra cứu và gửi email xác nhận đã tiếp nhận.

### EPIC-05: Quản trị hệ thống & Báo cáo thống kê
- **FR-14 — Quản trị viên: Quản lý danh mục Tour và lịch khởi hành** *(Sprint 3 | Priority: Highest | 5 SP)*
  - *User Story*: Là một quản trị viên, tôi muốn thêm, sửa, xóa/ẩn tour và cấu hình ngày khởi hành, giá, số chỗ tối đa.
  - *AC*: CRUD đầy đủ kèm upload nhiều ảnh; không cho xóa cứng tour đã có đơn đặt (chỉ chuyển sang `Ngừng kinh doanh`); kiểm tra số chỗ hợp lệ.
- **FR-15 — Quản trị viên: Quản lý và xử lý đơn đặt Tour** *(Sprint 3 | Priority: Highest | 5 SP)*
  - *User Story*: Là một quản trị viên, tôi muốn xem danh sách đơn đặt tour, lọc theo trạng thái và cập nhật xác nhận, hoàn thành hoặc duyệt hủy/hoàn tiền.
  - *AC*: Lọc theo mã đơn, ngày đặt, trạng thái; cập nhật trạng thái ghi nhận lịch sử người thao tác và thời gian; gửi email thông báo cho khách khi trạng thái đổi.
- **FR-16 — Quản trị viên: Quản lý mã khuyến mãi và kiểm duyệt đánh giá** *(Backlog | Priority: Medium | 3 SP)*
  - *User Story*: Là một quản trị viên, tôi muốn tạo/tắt mã giảm giá và ẩn các đánh giá vi phạm tiêu chuẩn cộng đồng.
  - *AC*: Thiết lập loại giảm (% hoặc số tiền), hạn dùng, giới hạn lượt; duyệt/ẩn bình luận không phù hợp.
- **FR-17 — Quản trị viên: Thống kê doanh thu và hiệu quả đặt Tour** *(Backlog | Priority: High | 5 SP)*
  - *User Story*: Là một quản trị viên, tôi muốn xem biểu đồ doanh thu, số lượt đặt, top tour bán chạy theo ngày/tháng/quý và xuất báo cáo Excel/CSV.
  - *AC*: Hiển thị KPI tổng doanh thu, số đơn thành công, tỷ lệ hủy; lọc theo khoảng thời gian; xuất file CSV/Excel khớp số liệu hiển thị.

---

## 5. Yêu cầu Phi chức năng & Quản lý thay đổi (NFR & CR)

- **NFR-01 — Giao diện tương thích đa thiết bị (Responsive UI/UX)** *(Sprint 1 | Priority: High | 3 SP)*
  - Giao diện hiển thị chuẩn trên Desktop (≥ 1280px), Tablet và Mobile (≥ 375px), không vỡ bố cục, nút thao tác đặt tour dễ tiếp cận.
- **NFR-02 — Bảo mật dữ liệu và giao dịch** *(Sprint 2 | Priority: Highest | 5 SP)*
  - Giao tiếp qua HTTPS; mật khẩu băm bằng bcrypt/Argon2; chống SQL Injection/XSS/CSRF; phân quyền chặt chẽ API Admin và Customer; không lưu thông tin thẻ thanh toán trực tiếp.
- **NFR-03 — Hiệu năng và khả năng chịu tải** *(Sprint 3 | Priority: High | 3 SP)*
  - Thời gian phản hồi các trang danh sách/tìm kiếm < 3 giây với 10.000 bản ghi tour; hỗ trợ tối thiểu 500 người dùng truy cập đồng thời không lỗi timeout.
- **NFR-04 — Tính sẵn sàng và sao lưu dữ liệu** *(Backlog | Priority: Medium | 2 SP)*
  - Uptime hệ thống ≥ 99%; tự động sao lưu cơ sở dữ liệu hàng ngày và lưu giữ bản sao tối thiểu 30 ngày; có cơ chế ghi log lỗi tập trung.
- **CR-01 — Yêu cầu thay đổi: Đặt Tour theo đoàn doanh nghiệp & Xuất hóa đơn VAT** *(Backlog | Priority: Medium | 5 SP)*
  - Bổ sung tùy chọn đặt tour đoàn (> 15 khách) với biểu mẫu nhập thông tin công ty, mã số thuế và gửi yêu cầu báo giá/xuất hóa đơn VAT điện tử. *(Thể hiện quy trình quản lý thay đổi yêu cầu trong hệ thống RM).*

---

## 6. Quy tắc quản lý phụ thuộc yêu cầu (Dependency Rules)

- `FR-07` (Đặt Tour) phụ thuộc `FR-02` (Đăng nhập) và `FR-06` (Xem chi tiết Tour).
- `FR-09` (Thanh toán & Vé điện tử) bị chặn bởi (`is blocked by`) `FR-07` (Đặt Tour) và liên quan (`relates to`) `FR-08` (Voucher) và `NFR-02` (Bảo mật).
- `FR-12` (Đánh giá Tour) phụ thuộc `FR-10` (Lịch sử đặt Tour) và `FR-15` (Quản trị cập nhật hoàn thành tour).
- `FR-17` (Báo cáo doanh thu) phụ thuộc `FR-09` (Thanh toán) và `FR-15` (Quản lý đơn hàng).
