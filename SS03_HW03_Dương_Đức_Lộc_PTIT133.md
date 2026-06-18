# 1. Phân tích lý do thất bại của prompt thô

Prompt:

> "Code này có chạy được không?"

là một prompt quá chung chung nên thường dẫn AI đến việc chỉ thực hiện **kiểm tra cú pháp (Syntax Checking)** thay vì **phân tích hành vi thực thi (Behavior Analysis)** hoặc **kiểm thử biên (Boundary Testing)**.

### Các vấn đề của prompt thô

| Thành phần | Tình trạng | Hệ quả                                                            |
| ---------- | ---------- | ----------------------------------------------------------------- |
| Role       | Không có   | AI không biết cần suy nghĩ như lập trình viên, QA hay reviewer.   |
| Goal       | Mơ hồ      | "Có chạy được không?" thường chỉ khiến AI kiểm tra lỗi biên dịch. |
| Context    | Không có   | AI không được yêu cầu xem xét các trường hợp đầu vào đặc biệt.    |
| Constraint | Không có   | Không yêu cầu tìm lỗi logic, lỗi runtime hay edge cases.          |
| Format     | Không có   | AI không biết cần đưa ra phân tích, bản sửa lỗi hay test case.    |

### Kết quả

AI dễ kết luận:

* Code biên dịch được.
* Vòng lặp for-each hợp lệ.
* Phép chia hợp lệ về mặt cú pháp.

Nhưng bỏ sót các lỗi runtime:

#### Trường hợp 1: numbers == null

```java
calculateAverage(null);
```

Gây:

```java
NullPointerException
```

tại:

```java
for (int num : numbers)
```

---

#### Trường hợp 2: numbers.isEmpty()

```java
calculateAverage(List.of());
```

Khi đó:

```java
sum = 0
numbers.size() = 0
```

Thực hiện:

```java
0.0 / 0
```

Kết quả:

```java
NaN
```

(trong Java với kiểu double)

Đây là lỗi logic nghiêm trọng vì giá trị trung bình của danh sách rỗng không có ý nghĩa.

---

# 2. Prompt tối ưu mới

```text
Bạn hãy đóng vai một Chuyên gia Kiểm thử phần mềm (QA/Tester) và Code Reviewer nhiều kinh nghiệm trong Java.

Nhiệm vụ:
Phân tích đoạn mã Java dưới đây và tìm tất cả các lỗi tiềm ẩn có thể gây lỗi runtime, lỗi logic hoặc làm chương trình hoạt động sai trong các trường hợp biên.

Bối cảnh:
Đây là hàm dùng để tính giá trị trung bình của một danh sách số nguyên.

Yêu cầu:

1. Phân tích từng bước luồng thực thi của chương trình.

2. Chỉ ra tất cả các edge cases có thể làm chương trình lỗi hoặc trả về kết quả không hợp lệ.

3. Giải thích nguyên nhân gây lỗi.

4. Đề xuất cách xử lý phù hợp theo thực tiễn Java hiện đại.

5. Sinh lại mã nguồn Java đã sửa lỗi hoàn chỉnh.

6. Sinh bộ JUnit 5 test case để kiểm thử:
   - Danh sách null
   - Danh sách rỗng
   - Danh sách 1 phần tử
   - Danh sách nhiều phần tử
   - Danh sách chứa số âm

7. Trình bày kết quả bằng:
   - Phân tích lỗi
   - Mã nguồn đã sửa
   - JUnit test case

Mã nguồn cần kiểm tra:

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        int sum = 0;

        for (int num : numbers) {

            sum += num;

        }

        return (double) sum / numbers.size();

    }

}
```

---

# 3. Mã nguồn Java đã sửa lỗi

````markdown
```java
import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        if (numbers == null) {
            throw new IllegalArgumentException(
                    "Danh sách numbers không được null");
        }

        if (numbers.isEmpty()) {
            throw new IllegalArgumentException(
                    "Danh sách numbers không được rỗng");
        }

        int sum = 0;

        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }
}
```
````

---

# 4. JUnit 5 Test Case

````markdown
```java
import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class AverageCalculatorTest {

    @Test
    void shouldThrowExceptionWhenListIsNull() {

        IllegalArgumentException exception =
                assertThrows(
                        IllegalArgumentException.class,
                        () -> AverageCalculator.calculateAverage(null)
                );

        assertEquals(
                "Danh sách numbers không được null",
                exception.getMessage()
        );
    }

    @Test
    void shouldThrowExceptionWhenListIsEmpty() {

        IllegalArgumentException exception =
                assertThrows(
                        IllegalArgumentException.class,
                        () -> AverageCalculator.calculateAverage(List.of())
                );

        assertEquals(
                "Danh sách numbers không được rỗng",
                exception.getMessage()
        );
    }

    @Test
    void shouldCalculateAverageForSingleElement() {

        double result =
                AverageCalculator.calculateAverage(
                        List.of(10)
                );

        assertEquals(10.0, result);
    }

    @Test
    void shouldCalculateAverageForMultipleElements() {

        double result =
                AverageCalculator.calculateAverage(
                        List.of(10, 20, 30, 40)
                );

        assertEquals(25.0, result);
    }

    @Test
    void shouldCalculateAverageForNegativeNumbers() {

        double result =
                AverageCalculator.calculateAverage(
                        List.of(-10, -20, -30)
                );

        assertEquals(-20.0, result);
    }
}
```
````

### Kết luận

Prompt mới thành công vì nó cung cấp đầy đủ **5 thành phần cốt lõi**:

* **Role:** Chuyên gia QA/Tester và Code Reviewer.
* **Goal:** Tìm lỗi runtime, lỗi logic và sửa mã.
* **Context:** Hàm tính trung bình danh sách số nguyên.
* **Constraint:** Phải phân tích edge cases, sửa lỗi và tạo test case.
* **Format:** Trả về phân tích lỗi, mã nguồn đã sửa và JUnit test hoàn chỉnh.

Nhờ đó AI không chỉ kiểm tra cú pháp mà còn thực hiện tư duy kiểm thử và phân tích các trường hợp biên, giúp phát hiện những lỗi mà prompt thô đã bỏ sót.
