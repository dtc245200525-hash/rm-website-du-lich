# Quy trình Quản lý Thay đổi Yêu cầu (Change Management)

Tài liệu này mô tả quy trình kiểm soát thay đổi yêu cầu trong hệ thống **Website Du Lịch** trên GitHub.

## 1. Các trạng thái của Change Request (CR)

1. **Đề xuất (`Proposed`)**: Tạo Issue mới bằng mẫu `.github/ISSUE_TEMPLATE/change-request.yml` với nhãn `type:CR` và `status:todo`.
2. **Đánh giá tác động (`Impact Analysis`)**: Xác định các yêu cầu (`FR`/`NFR`), test case, tài liệu SRS và tiến độ Sprint bị ảnh hưởng.
3. **Phê duyệt (`CCB Review`)**: Nhóm dự án / Giảng viên đóng vai trò Change Control Board (CCB) quyết định `Approved` hoặc `Rejected`.
4. **Cập nhật & Thực thi (`Implemented`)**: Cập nhật `docs/SRS_Website_Du_Lich.md`, `docs/RTM_Website_Du_Lich.md` và đưa Issue vào Sprint phù hợp.
5. **Đóng (`Closed`)**: Xác minh hoàn tất qua Pull Request tham chiếu Issue (`Closes #...`).

## 2. Nhật ký thay đổi mẫu

| Mã CR | Ngày đề xuất | Nội dung | Tác động | Trạng thái |
|---|---|---|---|---|
| `CR-01` | 2026-12-31 | Bổ sung tính năng đặt Tour theo đoàn doanh nghiệp (> 15 khách) và yêu cầu xuất hóa đơn VAT điện tử | Bổ sung luồng ở `FR-06`, `FR-07`, `FR-15`; ước lượng `5 SP` | Chờ duyệt (`Backlog`) |
