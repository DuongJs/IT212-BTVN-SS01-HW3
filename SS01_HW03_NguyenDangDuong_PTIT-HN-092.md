# SS01 - Bài 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

**Họ và tên:** Nguyễn Đăng Dương  
**Mã sinh viên:** PTIT-HN-092  
**Lớp:** SS01 - AI Application

---

## Đề bài

Thiết kế một prompt mới gửi kèm đoạn code tính thuế VAT bên dưới, chỉ rõ bối cảnh rủi ro (khi `amount` là số âm hoặc bằng 0) và yêu cầu AI chỉnh sửa lại code Java để chặn lỗi này.

```java
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        return amount * 0.1;
    }
}
```

---

## Prompt mới do tôi thiết kế

> **"Đây là hàm tính thuế VAT 10% cho hóa đơn sản phẩm. Hiện tại hàm đang bị lỗi logic nghiệp vụ: nếu `amount` là số âm hoặc bằng 0, hàm vẫn trả về kết quả VAT (âm hoặc 0) — điều này vô nghĩa trong thực tế kế toán vì số tiền hóa đơn không thể âm hoặc bằng 0. Hãy sửa lại code Java này: thêm kiểm tra `amount`, nếu `amount <= 0` thì ném ra `IllegalArgumentException` với thông báo lỗi phù hợp. Trả về code đã sửa trong khối code markdown."**

---

## Đoạn code Java đã được AI sửa đổi

```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Số tiền hóa đơn không hợp lệ: amount = " + amount
                + ". Amount phải là số dương lớn hơn 0."
            );
        }
        return amount * 0.1;
    }

}
```

---

**Nhận xét:** Với prompt được thiết kế rõ ràng, nêu đúng bối cảnh rủi ro nghiệp vụ và yêu cầu cụ thể, AI đã sửa đúng trọng tâm: thêm bước kiểm tra `amount <= 0` và ném ngoại lệ `IllegalArgumentException` kèm thông báo rõ ràng — đảm bảo hàm không còn bỏ sót lỗi logic biên như trước.
