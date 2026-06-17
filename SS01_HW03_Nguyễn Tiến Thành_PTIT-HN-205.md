## BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

### 1. Ý tưởng/Yêu cầu thiết kế prompt:

Thiết kế một prompt có bối cảnh cụ thể, chỉ rõ điều kiện biên nguy hiểm (`amount <= 0`) mà hệ thống cần phòng tránh,
đồng thời yêu cầu AI cung cấp giải pháp xử lý ngoại lệ (Exception) hoặc chặn dữ liệu sai để đảm bảo tính toàn vẹn của
nghiệp vụ tính thuế.

* **Nội dung Prompt sau khi tối ưu:**

> "Hàm Java dưới đây đang thực hiện tính thuế VAT (10%) nhưng lại gặp lỗi logic nghiệp vụ khi giá trị hóa đơn đầu vào
`amount` là số âm hoặc bằng 0. Hãy tối ưu và viết lại hàm này để chặn lỗi biên trên, đồng thời ném ra ngoại lệ
`IllegalArgumentException` kèm thông báo lỗi rõ ràng nếu dữ liệu không hợp lệ."

---

### 2. Minh chứng lịch sử trò chuyện (Text Block):

```text
[BẠN]:
Hàm Java dưới đây đang thực hiện tính thuế VAT (10%) nhưng lại gặp lỗi logic nghiệp vụ khi giá trị hóa đơn đầu vào 
`amount` là số âm hoặc bằng 0. Hãy tối ưu và viết lại hàm này để chặn lỗi biên trên, đồng thời ném ra ngoại lệ 
`IllegalArgumentException` kèm thông báo lỗi rõ ràng nếu dữ liệu không hợp lệ.

public class TaxCalculator {
    public static double calculateVAT(double amount) {
        return amount * 0.1;
    }
}

[AI]:
Chào bạn, để giải quyết lỗi logic nghiệp vụ khi giá trị hóa đơn (`amount`) đầu vào không hợp lệ (nhỏ hơn hoặc bằng 0), 
chúng ta cần thêm một bước kiểm tra điều kiện (validation) trước khi tính toán.

Dưới đây là đoạn code Java đã được sửa đổi và tối ưu:

public class TaxCalculator {
    public static double calculateVAT(double amount) {
        // Kiểm tra điều kiện biên: hóa đơn phải lớn hơn 0
        if (amount <= 0) {
            throw new IllegalArgumentException("Giá trị hóa đơn (amount) phải lớn hơn 0.");
        }
        
        // Tiến hành tính toán nếu dữ liệu hợp lệ
        return amount * 0.1;
    }
}

Giải thích phần sửa đổi:
- Câu lệnh `if (amount <= 0)` giúp phát hiện ngay lập tức các trường hợp dữ liệu sai (số âm hoặc bằng 0) 
trước khi tính toán.
- `throw new IllegalArgumentException(...)` sẽ dừng chương trình và cảnh báo cho lập trình viên hoặc hệ thống biết 
chính xác lỗi nghiệp vụ đang xảy ra, tránh việc hệ thống tính ra số tiền thuế bị âm một cách phi lý.