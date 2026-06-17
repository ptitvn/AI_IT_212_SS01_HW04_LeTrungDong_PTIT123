# BÀI 4: Phân tích & Lựa chọn (Tối ưu hóa hiệu năng)

### 1. Đáp án lựa chọn
**Prompt 2**

---

### 2. Lý do lựa chọn dựa trên tiêu chuẩn thiết kế prompt

**Prompt 2** mang lại kết quả tối ưu và chính xác nhất vì nó tuân thủ chặt chẽ nguyên tắc thiết kế câu lệnh có **bối cảnh cụ thể, mục tiêu rõ ràng và ràng buộc công nghệ xác định**:
* **Xác định rõ công cụ sử dụng:** Chỉ định trực tiếp AI sử dụng `Java Stream API` thay vì đoán mò giải thuật.
* **Xác định rõ mục đích cốt lõi:** Hướng tới việc làm code "ngắn gọn và dễ bảo trì hơn" (đúng với bản chất của Stream API trong trường hợp này), đồng thời yêu cầu AI cung cấp phần giải thích logic.

**Lý do Prompt 1 chưa tốt:**
* **Mơ hồ và chung chung:** Câu lệnh quá ngắn gọn, thiếu ngữ cảnh và không đưa ra bất kỳ ràng buộc hay định hướng công nghệ nào cho AI.
* **Sai lệch mục tiêu tối ưu:** Việc yêu cầu "chạy nhanh hơn" đối với một vòng lặp `for` cơ bản tìm phần tử đầu tiên (short-circuiting) là không thực tế, vì trong nhiều trường hợp, cấu trúc `for` truyền thống có hiệu năng tiệm cận hoặc thậm chí nhanh hơn một chút so với Stream API. Yêu cầu sai mục tiêu dễ khiến AI sinh ra các đoạn code phức tạp hóa vấn đề không cần thiết (over-engineering).