# Pháp luật kinh doanh

Trang học cụm Doanh nghiệp – thương mại (8 môn: Chủ thể KD, Luật Thương mại, Cạnh tranh, Thương mại điện tử, Đầu tư, Đấu thầu, Ngân hàng, Trái phiếu). Đợt 1: môn Chủ thể KD (Kiến thức 3 tầng, Nhận định, Case study 21 tình huống).

- App: https://vuquangphat.github.io/phap-luat-kinh-doanh/
- Bộ não dữ liệu: Google Sheet `1djUeu4HSqTMoz1_3OrRs-QYK4BWd163fdCTwTdsP3nA` (tab MUC, NOI_DUNG, CSPL, HUONG_DAN)

## Quy tắc
- Sửa nội dung ở Sheet, không sửa cứng trong `index.html`.
- Trang đọc Sheet qua gviz CSV (Sheet phải để "Bất kỳ ai có đường liên kết – Người xem"); không đọc được thì dùng bản lưu nhúng trong `<script id="snap">`.
- Phần đọc Sheet dùng bộ đọc chung (LT-09, 25/12/2026): `/Ky-nang-lap-luan-phap-ly/bo-doc/bo-doc.js` (xem CLAUDE.md repo Ky-nang-lap-luan-phap-ly). Trang chỉ khai `SHEET_ID`, `CUM='DNTM'`, `TABS`. Không chép lại hàm đọc vào trang.
- Liên kết sâu: `#mã nhóm`, `#mã mục`, `#ND-…`, `#CS-…`. Kiểm liên kết gãy: mở trang với `?kiem=1`. Chữ dạng DS:mã, KN:mã thành liên kết sang trang cụm đó.
- Đáp án chấm theo văn bản hiện hành; mỗi căn cứ gắn nhãn "quy định rõ" / "quan điểm hoặc thực tiễn áp dụng" / "chưa xác minh".
- Câu hỏi giảng viên giữ nguyên văn.
- Bài tập (`loai = bai_tap`): thẻ tách bằng dòng `---`, đáp án sau dòng `>>>`, hiện trong "Xem đáp án".
- Sửa CSS phải kiểm tra lại toàn trang ở 360, 768, 1440, 2560 px.

## Lỗi đã gặp
- 2026-12-01: ô `bang` trong Sheet tách cột bằng `|` (không có dấu cách). Bộ đọc cũ tách theo ` | ` nên cả dòng dồn vào một ô (thấy rõ ở 360px). Bộ đọc nay tách theo `/\s*\|\s*/`, nhận cả hai kiểu.
