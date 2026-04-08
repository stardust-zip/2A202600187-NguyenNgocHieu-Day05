# UX exercise — Vietnam Airlines Chatbot

## Sản phẩm: VNA Chatbot (Hỗ trợ Khách hàng)

## 4 paths

### 1. AI đúng (Happy Path)

- **Tình huống:** User hỏi "Hành lý xách tay hạng phổ thông được mang bao nhiêu kg?"
- **Kết quả:** Bot trả lời hoàn toàn chính xác, cung cấp đủ thông số về cân nặng, số kiện và phân loại theo khu vực bay.
- **Vấn đề UI/UX:** Cung cấp một "bức tường chữ" (wall of text). User phải tự đọc một đoạn văn dài để lọc ra thông tin áp dụng cho mình (trước/sau 05/05/2025, bay Úc hay bay nội địa). Thiếu tính cá nhân hóa ngay từ bước đầu.

### 2. AI thiếu ngữ cảnh (Ambiguous Path)

- **Tình huống:** User hỏi ngắn gọn "Tôi muốn đổi vé" (không có mã PNR).
- **Kết quả:** Bot không hỏi lại thông tin chuyến bay mà liệt kê tất cả các phương án: tự đổi qua web, app, email, gọi hotline.
- **Vấn đề UI/UX:** Trải nghiệm giống hệt việc dùng công cụ tìm kiếm bài viết FAQ. Bot không đóng vai trò "người hướng dẫn" từng bước, mà đẩy trách nhiệm tự giải quyết lại cho user bằng một loạt link và số điện thoại.

### 3. AI xử lý cứng nhắc / Không hiểu nghiệp vụ sâu (Rigid Path)

- **Tình huống:** User báo chuyến bay delay, muốn hủy vé và hoàn tiền suất ăn.
- **Kết quả:** Rất khen cho Bot vì đã bóc tách được cả 2 ý (Hủy vé & Hoàn suất ăn). Tuy nhiên, Bot áp dụng luật một cách máy móc: báo suất ăn LotusDeli không được hoàn tiền.
- **Vấn đề UI/UX:** Chuyến bay bị delay (thường là lỗi của hãng), theo nghiệp vụ hàng không, user có quyền được bồi thường hoặc hoàn toàn bộ dịch vụ đi kèm. Bot thiếu khả năng nối thông tin "delay" vào điều kiện "hoàn tiền", dẫn đến đưa ra chính sách gây thiệt thòi cho khách hàng. Vẫn tiếp tục điều hướng user sang điền form thay vì xử lý tại chỗ.

### 4. User mất niềm tin (Fallback/Exit Path)

- **Tình huống:** User gõ "Bạn sai rồi, tôi sẽ không sử dụng dịch vụ của bạn nữa".
- **Kết quả:** Bot lập tức nhận diện được ý định (intent) tiêu cực hoặc bế tắc và chuyển hướng "chờ một lát, nhân viên... sẽ hỗ trợ".
- **Đánh giá:** Đây là một điểm sáng trong luồng UX. Fallback rõ ràng, ngắt luồng AI đúng lúc để xoa dịu khách hàng bằng con người thật.

## Path yếu nhất: Path 2 & Path 3

- Bot hoạt động hoàn toàn như một "Từ điển chính sách" một chiều thay vì một trợ lý ảo đàm thoại.
- Không có luồng thu thập dữ liệu (thu thập PNR, xác thực thông tin) để cá nhân hóa câu trả lời.
- Việc điều hướng user ra khỏi khung chat bằng các link web làm đứt gãy trải nghiệm.

## Gap marketing vs thực tế

- **Marketing (Kỳ vọng):** Trợ lý thông minh hỗ trợ giải quyết các vấn đề đặt vé, hành trình nhanh chóng và tiện lợi ngay trên khung chat.
- **Thực tế:** Auto-reply dựa trên từ khóa. Trải nghiệm đứt gãy vì bot chỉ đóng vai trò "người chỉ đường" (đưa link, đưa số điện thoại) chứ không phải "người giải quyết vấn đề" (không thao tác đổi vé/hoàn vé giùm khách ngay trong giao diện chat).

## Sketch (Đề xuất cải thiện)

- **As-is:** User hỏi chung chung ➝ Bot quăng một đoạn văn bản dài chứa link chính sách ➝ User phải thoát bot, tự click link, tự đăng nhập lại để điền form đổi/hủy vé.
- **To-be:** User gõ "Tôi muốn đổi vé" ➝ Bot phản hồi: _"Chào bạn, vui lòng cung cấp Mã đặt chỗ (PNR) gồm 6 chữ cái để tôi kiểm tra chuyến bay"_ ➝ User nhập PNR ➝ Bot gọi API hệ thống, hiển thị Card giao diện chuyến bay ngay trong chat kèm các nút bấm Quick Action (Hủy vé | Đổi chuyến) ➝ User thao tác trực tiếp bằng cách bấm nút mà không cần rời khỏi cuộc hội thoại.
