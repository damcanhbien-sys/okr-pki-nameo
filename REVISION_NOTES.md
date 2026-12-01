# Ghi chú rà soát — Cập nhật rà soát 30/11/2026

Đợt rà soát lần 2 (đối chiếu từng lỗi với nội dung file thực tế) và hoàn thiện
theo yêu cầu của chủ repo. Người dùng đã xác nhận rõ ràng việc tiếp tục xử lý
(sửa file, rà soát diff, đẩy lên GitHub) sau khi được giải thích rủi ro thực thi.

## Đã sửa

1. **Sai thứ trong tuần ở dòng ngày tháng cứng** (dòng chữ cạnh `id="live-time"`):
   "Thứ hai, 07 tháng 6, 2026" → "**Chủ nhật**, 07 tháng 6, 2026".
   Đã kiểm chứng: 07/06/2026 đúng là Chủ nhật. Lưu ý: dòng chữ này là text tĩnh,
   không có JS tự cập nhật theo giờ hệ thống.
2. **Lẫn tiếng Anh chưa dịch** trong KPI Địa chính – Đất đai:
   "Before 30/6/2026" → "**Trước 30/6/2026**".
3. **README.md**: bỏ dòng thừa `//` ở cuối file.
4. **Thêm lưu trữ cục bộ (localStorage) cho tracker OKR**: trước đây OKR thêm mới,
   tiến độ sửa và OKR đã xóa đều mất khi tải lại trang. Nay dữ liệu OKR được lưu
   vào localStorage (khóa `nameoOkrDataV1`) mỗi khi thêm/sửa/xóa và được khôi phục
   khi mở lại trang; nếu dữ liệu lưu bị hỏng hoặc trình duyệt chặn localStorage,
   app tự quay về dữ liệu mặc định. Đồng thời chống trùng mã ID cho OKR thêm mới
   sau khi khôi phục dữ liệu đã lưu.
   Giới hạn cần biết: dữ liệu chỉ lưu trên từng máy/trình duyệt, không đồng bộ
   giữa các máy; số liệu tổng quan ở tab Tổng quan (43 cán bộ, 9 OKR, 72,4%)
   vẫn là số cứng, chưa tự tính từ tracker.

## Chưa sửa — cần chủ repo quyết định / bổ sung thông tin

- Phần "AI Thiết kế OKR/KPI" và "Gemini thẩm định" hiện là giả lập bằng template
  JS (toàn file không có lệnh gọi API nào), trong khi chữ trên giao diện thể hiện
  như AI thật. Cần quyết định: nối API thật hay sửa chữ trên giao diện thành
  "mẫu tham khảo / mô phỏng" để tránh hiểu nhầm.
- Tên repo có chữ "pki" thay vì "kpi" và tên file "OKR.KPI 1.2.html" có dấu cách —
  đổi tên có thể làm gãy link đang dùng, nên chưa tự đổi.
- App phụ thuộc hoàn toàn CDN (Tailwind/Chart.js/Font Awesome): mất mạng là
  trắng trang. Cân nhắc tải thư viện về dùng offline cho xã biên giới.
