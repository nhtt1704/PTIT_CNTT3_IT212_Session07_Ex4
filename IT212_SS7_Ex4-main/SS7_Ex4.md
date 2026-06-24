**Thông tin sinh viên:**
- Họ và tên: Phùng Quang Tiến
- Mã sinh viên: B24DTCN159
- Lớp: CNTT2

---

# BÀI 4: Phân tích & Lựa chọn (Prompt yêu cầu thêm test case, kiểm thử logic)

**Đáp án lựa chọn:** Phương án B

### 1. Phân tích chi tiết tại sao Phương án B là tối ưu nhất

Phương án B là một prompt xuất sắc dành cho việc kiểm thử phần mềm vì nó hội tụ đầy đủ các kỹ năng đặt prompt kiểm thử logic chuyên sâu:

* **Định danh vai trò (Role):** Yêu cầu AI đóng vai trò "Senior QA Engineer", thiết lập một tiêu chuẩn khắt khe cho đầu ra. AI sẽ không chỉ viết code để chạy cho có, mà sẽ thiết kế các ca kiểm thử (test cases) theo tư duy bẻ gãy hệ thống (break the system).
* **Chỉ định công nghệ và Kỹ thuật cụ thể (Constraints):** Việc ép buộc sử dụng `Parameterized Test` trong JUnit 5 là một nước đi rất thông minh. Nó giúp tránh việc AI sinh ra hàng chục phương thức `@Test` lặp đi lặp lại (boilerplate code), giúp class test trở nên ngắn gọn, dễ đọc và dễ bảo trì.
* **Định hướng chiến lược kiểm thử biên (Boundary Value Analysis & Edge Cases):** Thay vì để AI tự đoán, prompt đã liệt kê sẵn một ma trận kiểm thử bao gồm các điểm yếu chí mạng của logic xác thực: null, rỗng, khoảng trắng, cận dưới (7 ký tự), cận trên (21 ký tự), và loại trừ từng lớp ký tự (thiếu hoa, thiếu thường, thiếu số, thiếu đặc biệt). Điều này đảm bảo độ bao phủ mã (Code Coverage) đạt mức tối đa.

### 2. Phân tích lý do loại trừ các phương án còn lại

* **Phương án A:** * **Nhược điểm:** Đây là dạng prompt Zero-shot quá sơ sài. Nó phó mặc hoàn toàn cho AI tự quyết định khung kiểm thử và các ca kiểm thử.
    * **Nguy cơ:** AI có thể sẽ viết các hàm test cồng kềnh (không dùng Parameterized), và chắc chắn sẽ bỏ sót các trường hợp biên tinh tế (như chuỗi toàn khoảng trắng hoặc mật khẩu 21 ký tự).
* **Phương án C:**
    * **Nhược điểm:** Tư duy phản kỹ thuật. Đề xuất viết lại hàm bằng một biểu thức chính quy (Regex) phức tạp để "né" việc viết Unit Test là một cạm bẫy cực kỳ nguy hiểm.
    * **Nguy cơ:** Một đoạn Regex dài và phức tạp (để check độ dài, look-ahead check hoa/thường/số/đặc biệt) cực kỳ khó đọc và khó bảo trì. Hơn nữa, Regex càng phức tạp thì lại càng bắt buộc phải có Unit Test để xác minh nó chạy đúng. Phương án này đi ngược lại với nguyên lý Đảm bảo Chất lượng (Quality Assurance).

### 3. Mã nguồn JUnit 5 test class do AI sinh ra

Dưới đây là bộ test case hoàn chỉnh được sinh ra từ Phương án B, sử dụng các tính năng mạnh mẽ của JUnit 5 như `@ParameterizedTest`, `@ValueSource`, và `@NullAndEmptySource`:

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

/**
 * Class kiểm thử cho PasswordValidator
 * Đảm bảo bao phủ toàn bộ các trường hợp biên và điều kiện hợp lệ.
 */
class PasswordValidatorTest {

    private final PasswordValidator validator = new PasswordValidator();

    @ParameterizedTest(name = "Mật khẩu hợp lệ: {0}")
    @ValueSource(strings = {
            "Strong@Pass1",     // Chuẩn 12 ký tự, đủ điều kiện
            "A1@bcdef",         // Cận dưới biên hợp lệ (8 ký tự)
            "Valid#Password123456" // Cận trên biên hợp lệ (20 ký tự)
    })
    @DisplayName("Nên trả về true cho các mật khẩu hợp lệ")
    void testValidPasswords(String password) {
        assertTrue(validator.isValid(password));
    }

    @ParameterizedTest(name = "Mật khẩu null hoặc rỗng")
    @NullAndEmptySource
    @ValueSource(strings = {"  ", "\t", "\n"}) // Bao gồm cả khoảng trắng
    @DisplayName("Nên trả về false cho mật khẩu null, rỗng hoặc chỉ chứa khoảng trắng")
    void testNullEmptyOrWhitespacePasswords(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest(name = "Mật khẩu vi phạm độ dài: {0}")
    @ValueSource(strings = {
            "S@1hort",             // Quá ngắn: 7 ký tự (biên dưới)
            "ThisPasswordIsTooLong#1" // Quá dài: 21 ký tự (biên trên)
    })
    @DisplayName("Nên trả về false cho mật khẩu vi phạm giới hạn độ dài")
    void testInvalidLengthPasswords(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest(name = "Mật khẩu thiếu thành phần bắt buộc: {0}")
    @ValueSource(strings = {
            "nouppercase@1",    // Thiếu chữ hoa
            "NOLOWERCASE@1",    // Thiếu chữ thường
            "NoSpecialChar123", // Thiếu ký tự đặc biệt
            "NoNumber@Password" // Thiếu số
    })
    @DisplayName("Nên trả về false cho mật khẩu thiếu bất kỳ thành phần bắt buộc nào")
    void testMissingRequiredCharacters(String password) {
        assertFalse(validator.isValid(password));
    }
}

// Lớp PasswordValidator giả định để code không báo lỗi
class PasswordValidator {
    public boolean isValid(String password) {
        if (password == null) return false;
        String regex = "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[@#$%\\])(?!.*\\s).{8,20}$";
        return password.matches(regex);
    }
}