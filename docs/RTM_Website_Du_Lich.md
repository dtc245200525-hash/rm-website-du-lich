# Ma trận Truy xuất Nguồn gốc Yêu cầu (RTM) — Website Du Lịch

Ma trận này giúp theo dõi vòng đời và tính đầy đủ của từng yêu cầu từ **Mục tiêu nghiệp vụ** -> **Epic** -> **Mã Yêu cầu (Jira Issue)** -> **Độ ưu tiên** -> **Sprint** -> **Trạng thái** -> **Test Case kiểm chứng**.

| Mã Yêu cầu | Loại | Epic | Tên Yêu cầu | Mục tiêu nghiệp vụ | Độ ưu tiên | Story Points | Sprint | Trạng thái | Mã Test Case |
|---|---|---|---|---|---|---|---|---|---|
| `FR-01` | Story | `EPIC-01` | Đăng ký tài khoản khách hàng | Thu hút & định danh người dùng | High | 3 | Sprint 1 | Done | `TC-01` |
| `FR-02` | Story | `EPIC-01` | Đăng nhập, đăng xuất & quên mật khẩu | Kiểm soát truy cập an toàn | Highest | 3 | Sprint 1 | Done | `TC-02` |
| `FR-03` | Story | `EPIC-01` | Quản lý hồ sơ cá nhân & đổi mật khẩu | Cá nhân hóa thông tin liên hệ | Medium | 2 | Sprint 1 | Done | `TC-03` |
| `FR-04` | Story | `EPIC-02` | Hiển thị trang chủ & điểm đến nổi bật | Tăng tỷ lệ khám phá tour | High | 3 | Sprint 1 | Done | `TC-04` |
| `NFR-01` | Task | `EPIC-06` | Giao diện Responsive đa thiết bị | Đảm bảo trải nghiệm Desktop/Mobile | High | 3 | Sprint 1 | Done | `TC-18` |
| `FR-05` | Story | `EPIC-02` | Tìm kiếm và lọc Tour đa tiêu chí | Tìm đúng tour nhanh chóng | Highest | 5 | Sprint 2 | Done | `TC-05` |
| `FR-06` | Story | `EPIC-02` | Xem chi tiết Tour, lịch trình & chính sách | Cung cấp thông tin trước khi đặt | Highest | 5 | Sprint 2 | Done | `TC-06` |
| `FR-07` | Story | `EPIC-03` | Đặt Tour và nhập thông tin hành khách | Ghi nhận đơn đặt chỗ chính xác | Highest | 5 | Sprint 2 | Done | `TC-07` |
| `FR-08` | Story | `EPIC-03` | Áp dụng mã giảm giá (Voucher) | Thúc đẩy chuyển đổi qua ưu đãi | Medium | 3 | Sprint 2 | In Progress | `TC-08` |
| `FR-09` | Story | `EPIC-03` | Thanh toán trực tuyến & xuất vé điện tử | Hoàn tất giao dịch tự động | Highest | 8 | Sprint 2 | In Progress | `TC-09` |
| `FR-10` | Story | `EPIC-03` | Xem lịch sử đặt Tour & yêu cầu hủy Tour | Minh bạch trạng thái & hoàn hủy | High | 5 | Sprint 2 | To Do | `TC-10` |
| `NFR-02` | Task | `EPIC-06` | Bảo mật dữ liệu & giao dịch thanh toán | Tuân thủ an toàn thông tin | Highest | 5 | Sprint 2 | To Do | `TC-19` |
| `FR-11` | Story | `EPIC-04` | Lưu Tour yêu thích & So sánh Tour | Hỗ trợ khách ra quyết định | Low | 3 | Sprint 3 | To Do | `TC-11` |
| `FR-12` | Story | `EPIC-04` | Đánh giá & xếp hạng sao sau đi Tour | Xây dựng độ tin cậy dịch vụ | Medium | 3 | Sprint 3 | To Do | `TC-12` |
| `FR-13` | Story | `EPIC-04` | Gửi yêu cầu tư vấn / hỗ trợ trực tuyến | Nâng cao chất lượng CSKH | Medium | 3 | Sprint 3 | To Do | `TC-13` |
| `FR-14` | Story | `EPIC-05` | Quản trị: Quản lý Tour & lịch khởi hành | Vận hành danh mục sản phẩm | Highest | 5 | Sprint 3 | To Do | `TC-14` |
| `FR-15` | Story | `EPIC-05` | Quản trị: Quản lý & xử lý đơn đặt Tour | Kiểm soát vận hành & hoàn tiền | Highest | 5 | Sprint 3 | To Do | `TC-15` |
| `NFR-03` | Task | `EPIC-06` | Hiệu năng tải trang & chịu tải đồng thời | Đáp ứng truy cập cao điểm | High | 3 | Sprint 3 | To Do | `TC-20` |
| `FR-16` | Story | `EPIC-05` | Quản trị: Quản lý voucher & duyệt đánh giá | Kiểm soát khuyến mãi & nội dung | Medium | 3 | Backlog | To Do | `TC-16` |
| `FR-17` | Story | `EPIC-05` | Quản trị: Thống kê doanh thu & xuất báo cáo | Hỗ trợ ra quyết định kinh doanh | High | 5 | Backlog | To Do | `TC-17` |
| `NFR-04` | Task | `EPIC-06` | Tính sẵn sàng & sao lưu dữ liệu tự động | Giảm thiểu rủi ro mất dữ liệu | Medium | 2 | Backlog | To Do | `TC-21` |
| `CR-01` | Task | `EPIC-06` | Change Request: Đặt Tour đoàn & hóa đơn VAT | Mở rộng phục vụ khách doanh nghiệp | Medium | 5 | Backlog | To Do | `TC-22` |

## Tổng hợp phân bổ Sprint & Tiến độ (cho Jira Board & Reports)

- **Sprint 1 (Đã hoàn thành - Closed)**: 5 issues — `14 Story Points` (14/14 Done — 100%)
- **Sprint 2 (Đang chạy - Active)**: 7 issues — `34 Story Points` (`Done`: 15 SP / 3 issues, `In Progress`: 11 SP / 2 issues, `To Do`: 8 SP / 2 issues)
- **Sprint 3 (Kế hoạch - Planned)**: 6 issues — `22 Story Points` (`To Do`: 6 issues)
- **Product Backlog (Chưa xếp Sprint)**: 4 issues — `15 Story Points` (`To Do`: 4 issues)
- **Tổng cộng**: 6 Epics + 22 Requirements/Tasks (`85 Story Points`)
