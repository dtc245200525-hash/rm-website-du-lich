# Hệ thống Quản lý Yêu cầu (RM) — Dự án Website Du lịch

Kho lưu trữ **Requirements Management (RM)** phục vụ **Bài thực hành số 5** — học phần *Phân tích và quản lý yêu cầu* (`PhanTichQuanLyYC_CNTT_K23B`).

## 1. Tổng quan dự án

- **Tên dự án**: Website Đặt Tour & Dịch vụ Du lịch Trực tuyến (**Website Du Lịch**)
- **Công cụ quản lý yêu cầu**: **GitHub** (Issues, Labels, Milestones, Issue Templates, Pull Request Template)
- **Phạm vi yêu cầu**:
  - **6 Epics** (`EPIC-01` → `EPIC-06`)
  - **17 Yêu cầu chức năng** (`FR-01` → `FR-17`)
  - **4 Yêu cầu phi chức năng** (`NFR-01` → `NFR-04`)
  - **1 Yêu cầu thay đổi** (`CR-01`)
  - **Tổng quy mô**: `85 Story Points`

## 2. Cấu trúc kho lưu trữ

```text
rm-website-du-lich/
├── README.md                              # Tổng quan hệ thống RM
├── .gitignore                             # Loại bỏ file tạm hệ thống
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── functional-requirement.yml     # Mẫu Issue cho Yêu cầu chức năng (FR)
│   │   ├── non-functional-requirement.yml # Mẫu Issue cho Yêu cầu phi chức năng (NFR)
│   │   ├── change-request.yml             # Mẫu Issue cho Yêu cầu thay đổi (CR)
│   │   └── bug-report.yml                 # Mẫu Issue báo lỗi liên kết yêu cầu
│   └── PULL_REQUEST_TEMPLATE.md           # Mẫu PR gắn với mã yêu cầu
└── docs/
    ├── SRS_Website_Du_Lich.md             # Đặc tả yêu cầu phần mềm (SRS)
    ├── RTM_Website_Du_Lich.md             # Ma trận truy xuất nguồn gốc yêu cầu (RTM)
    ├── RTM_Website_Du_Lich.csv            # RTM dạng bảng CSV
    └── Change_Management.md               # Quy trình quản lý thay đổi (Change Control)
```

## 3. Lộ trình Sprint (Milestones)

| Milestone | Phạm vi | Số lượng Issue | Story Points | Tiến độ |
|---|---|---|---|---|
| **Sprint 1: Khởi tạo & Tài khoản** | `FR-01..FR-04`, `NFR-01` | 5 | 14 | 100% (`Done` / Closed) |
| **Sprint 2: Tìm kiếm, Đặt Tour & Thanh toán** | `FR-05..FR-10`, `NFR-02` | 7 | 34 | 3 Done / 2 In Progress / 2 To Do |
| **Sprint 3: Tương tác & Quản trị** | `FR-11..FR-15`, `NFR-03` | 6 | 22 | Kế hoạch (`To Do`) |
| **Product Backlog** | `FR-16`, `FR-17`, `NFR-04`, `CR-01` | 4 | 15 | Chưa xếp Sprint (`To Do`) |

## 4. Tài liệu chính

- [Đặc tả yêu cầu phần mềm (SRS)](docs/SRS_Website_Du_Lich.md)
- [Ma trận truy xuất nguồn gốc yêu cầu (RTM)](docs/RTM_Website_Du_Lich.md)
- [Ma trận RTM (CSV)](docs/RTM_Website_Du_Lich.csv)
- [Quy trình quản lý thay đổi (Change Management)](docs/Change_Management.md)
