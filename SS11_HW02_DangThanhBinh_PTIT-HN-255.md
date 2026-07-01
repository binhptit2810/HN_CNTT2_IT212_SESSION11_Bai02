# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

## 1. Phân tích lỗ hổng của Prompt cũ

Prompt hiện tại:

> "Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"

**Lỗ hổng:**

- Không chỉ định vai trò của AI nên câu trả lời thiếu góc nhìn của một lập trình viên bảo trì.
- Không cung cấp ngữ cảnh nghiệp vụ của dự án.
- Không yêu cầu AI ánh xạ ý nghĩa của các biến.
- Không quy định chuẩn Javadoc cần sử dụng.
- Không yêu cầu comment cho các đoạn logic phức tạp.
- Không quy định định dạng đầu ra nên AI có thể giải thích dài dòng hoặc trả về nhiều nội dung không cần thiết.

---

## 2. Prompt tối ưu

```text
Đóng vai Senior Java Developer có nhiều kinh nghiệm bảo trì hệ thống Enterprise.

Nhiệm vụ:
Phân tích đoạn mã Java dưới đây, giải thích logic xử lý và bổ sung tài liệu cho mã nguồn.

Ngữ cảnh:
Đây là hàm tính chiết khấu trong hệ thống bán hàng. Code được viết bởi developer cũ đã nghỉ việc. Các biến đặt tên không có ý nghĩa và hiện tại nhóm phát triển cần hiểu rõ logic trước khi chỉnh sửa để tránh regression bug.

Ràng buộc:
- Giải thích ngắn gọn chức năng của hàm.
- Ánh xạ ý nghĩa các biến:
  - b = 1 là khách hàng Silver.
  - b = 2 là khách hàng Gold.
  - c là voucher FreeShip.
- Sinh Javadoc đầy đủ cho hàm.
- Thêm comment inline cho các đoạn xử lý phức tạp.
- Không thay đổi logic của chương trình.
- Giữ nguyên ngôn ngữ Java.

Định dạng đầu ra:
- Phần 1: Giải thích logic của hàm.
- Phần 2: Mã nguồn Java đã được bổ sung Javadoc và comment.
```

---

## 3. Kết quả AI sinh

```java
/**
 * Tính số tiền được giảm cho đơn hàng.
 *
 * @param a Giá trị đơn hàng.
 * @param b Loại khách hàng.
 *          1 = Silver
 *          2 = Gold
 * @param c Có sử dụng voucher FreeShip hay không.
 * @return Tổng số tiền được giảm.
 */
public double cD(double a, int b, boolean c) {

    double discount = 0;

    // Khách hàng Silver được giảm 5%
    if (b == 1) {
        discount = a * 0.05;
    }

    // Khách hàng Gold được giảm 10%
    else if (b == 2) {
        discount = a * 0.10;
    }

    // Nếu có voucher FreeShip thì cộng thêm ưu đãi cố định
    if (c) {
        discount += 30000;
    }

    return discount;
}
```

---

## 4. Nhận xét

- Prompt mới đáp ứng đầy đủ 5 thành phần gồm **Vai trò (Role), Mục tiêu (Task), Ngữ cảnh (Context), Ràng buộc (Constraints) và Định dạng đầu ra (Output Format)**.
- AI hiểu đúng nghiệp vụ, ánh xạ chính xác ý nghĩa của các biến và sinh Javadoc cùng comment theo chuẩn bảo trì phần mềm.
- Kết quả rõ ràng, dễ đọc và thuận tiện cho việc bảo trì hoặc nâng cấp hệ thống sau này.
