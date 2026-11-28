# AI Data Analytics Agent OS (Level 3 & Level 4)

Hệ thống AI Agent phân tích dữ liệu toàn diện 9 giai đoạn theo chuẩn Workflow và Kiến trúc Agentic Analytics.

---

## 🌟 Tổng quan Kiến trúc Hệ thống

Ứng dụng được thiết kế tuân thủ nghiêm ngặt **Workflow 9 bước** từ sơ đồ đính kèm và yêu cầu kỹ thuật:

```
[Bắt đầu: Nêu mục tiêu + Tải Data]
         │
         ▼
[Kiểm tra Nguồn & Cấu trúc (Gatekeeper)] ──(Chưa đạt)──► [Thông báo lỗi cụ thể & Sửa trực tiếp]
         │ (Đạt chuẩn)                                              │ (Sửa xong & Re-validate)
         ▼                                                          └───────────┘
[Lập Hồ sơ Dữ liệu (Profiling)]
         │
         ▼
[Chốt Mục tiêu & Đề xuất KPI] ◄──(Cần căn chỉnh)──┐
         │                                        │
         ▼ (Đồng ý)                               │
[Làm sạch có kiểm soát (Raw vs Clean)]            │
         │                                        │
         ▼                                        │
[Quality Checkpoint] ──(Chưa đạt)──► [Sửa quy tắc / Quay lại Bước 2]
         │ (Đạt chuẩn)                            │
         ▼                                        │
[Phân tích 4 Phương pháp (Song song)]             │
         │                                        │
         ▼                                        │
[Kiểm tra Công thức, Sanity Audit] ──(Có lỗi)─────┘ (Loop-back tự động)
         │ (Đạt chuẩn)
         ▼
[Diễn giải Insight & Biểu đồ tương tác]
         │
         ▼
[Đề xuất Hành động & Báo cáo Trực tiếp Web]
```

---

## 🚀 Tính năng nổi bật theo Yêu cầu

### 1. Đa dạng Nguồn dữ liệu đầu vào (Input)
- **Tải tệp tin**: Kéo thả hoặc duyệt file `.csv`, `.xlsx`, `.xls`.
- **Google Sheets Link**: Nhập đường dẫn Google Sheet chia sẻ công khai; hệ thống tự động trích xuất qua Web CSV Gateway.
- **Dữ liệu mẫu tích hợp sẵn**:
  - `sample_sales_data.csv`: Dữ liệu bán hàng chuẩn (30 giao dịch đầy đủ Doanh thu, Chi phí, Đơn hàng, Phân loại).
  - `sample_marketing_data.csv`: Dữ liệu tiếp thị chuẩn (12 chiến dịch với Impressions, Clicks, Spend, Conversions).
  - `sample_error_format.csv`: Dữ liệu chứa lỗi định dạng, header rác, số âm và giá trị trống để kiểm nghiệm cơ chế Gatekeeper & Interactive Fixer.

### 2. Hai cấp độ Tự động hóa (Level 3 & Level 4)
- **Level 3 (Workflow mẫu)**: Định hình sẵn luồng phân tích theo 4 template nghiệp vụ:
  - *Tài chính (Finance)*: Doanh thu, Chi phí, Biên lợi nhuận (Profit Margin).
  - *Tiếp thị (Marketing)*: ROI, CPC, CTR, CAC.
  - *Bán hàng (Sales)*: Tăng trưởng doanh số, Tỷ lệ chuyển đổi, AOV.
  - *Khách hàng (Customer)*: Tỷ lệ giữ chân (CRR), Vòng đời khách hàng (CLV).
- **Level 4 (Agent điều phối)**: Người dùng chỉ cần nêu mục tiêu tự nhiên; Agent tự động lập kế hoạch, phát hiện thuộc tính, tự sửa lỗi định dạng, kiểm tra checkpoint và tự kích hoạt vòng lặp (Iterative Loop-back) khi phát hiện bất thường.

### 3. Ràng buộc Gatekeeper (Bước 2)
- **Quy tắc nghiêm ngặt**: Không cho phép tiếp tục phân tích nếu dữ liệu đầu vào bị lỗi hoặc sai cấu trúc.
- **Công cụ sửa trực tiếp**:
  - Giao diện chỉnh sửa ô dữ liệu (Inline Cell Editor).
  - Ghép cột và ánh xạ kiểu dữ liệu (Text, Numeric, Date).
  - Nút *Tự động sửa lỗi phổ biến* (loại bỏ dòng rác, kẹp giá trị âm, điền giá trị thiếu).

### 4. Hồ sơ Dữ liệu (Bước 3)
- Tự động thống kê: Số bản ghi, Số cột, Tỷ lệ ô trống, Dòng trùng lặp, Khoảng thời gian chuỗi.
- Đánh giá năng lực: Nêu rõ dữ liệu thực sự có thể trả lời câu hỏi nào trước khi bước vào tính toán.

### 5. Làm sạch có kiểm soát (Bước 5)
- **Nguyên tắc bất biến**: Dữ liệu gốc (`state.rawData`) được niêm phong 100%, không bị chỉnh sửa.
- Bản sạch độc lập (`state.cleanData`) được tạo ra cùng nhật ký ghi lại các thay đổi (Transformation Diff Log).
- Điểm chất lượng (Data Quality Score) kiểm soát cổng trước khi phân tích.

### 6. Phân tích 4 Phương pháp & Thực thi Song song (Bước 6)
- **Descriptive (Mô tả)**: Tổng hợp thống kê, ma trận phân bổ.
- **Diagnostic (Chẩn đoán)**: Phân rã nguyên nhân (Drill-down theo kênh, nhóm sản phẩm).
- **Predictive (Dự đoán)**: Hồi quy chuỗi thời gian kèm kiểm tra điều kiện (chỉ chạy khi có đủ mốc thời gian).
- **Prescriptive (Khuyến nghị)**: Mô phỏng kịch bản tối ưu hóa 80/20.

### 7. Hệ thống Checkpoint 4 Lớp & Cơ chế Lặp (Bước 7)
- *Data Quality Check*, *Calculation Check*, *Analytic Check*, *Decision Check*.
- Nút kích hoạt *Loop-back* quay lại Bước 4 hoặc Bước 5 khi cần điều chỉnh.

### 8. Diễn giải Minh bạch & Phân định Căn cứ (Bước 8)
- Gắn nhãn phân định rõ ràng:
  - `[SỐ LIỆU THỰC TẾ]`
  - `[CHẨN ĐOÁN NGUYÊN NHÂN]`
  - `[DỰ BÁO ƯỚC LƯỢNG]`
- Biểu đồ tương tác thời gian thực: Đường liền (dữ liệu thật) và Đường nét đứt (dự báo tương lai).

### 9. Báo cáo & Phê duyệt Quyết định (Bước 9)
- Ma trận hành động ưu tiên (Mức độ, Hành động, Tác động kỳ vọng, Điều kiện áp dụng, Giới hạn kết luận).
- Nút Phê duyệt kế hoạch (Human-in-the-loop sign-off).
- Xuất bản dữ liệu sạch (CSV) và in báo cáo quản trị.

---

## 💻 Cách khởi chạy và Sử dụng

### Cách 1: Xem trực tiếp trong Antigravity
Mở tệp Artifact đã được tích hợp tại bảng điều khiển Artifact Viewer:
`C:\Users\admin\.gemini\antigravity\brain\b7d529ef-6b17-483c-a63c-91dc25638d72\ai_analytics_agent.html`

### Cách 2: Mở trực tiếp trên Trình duyệt (Chrome, Edge, Brave)
Nhấp đúp hoặc mở tệp:
`d:\AGENT DA301\index.html`

---
*Phát triển cho hệ thống Agentic Data Analytics - Tự động hóa thông minh, kiểm soát minh bạch.*
