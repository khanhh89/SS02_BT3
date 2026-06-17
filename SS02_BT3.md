# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện Ảo giác AI - Hallucination)

## Giải thích nguyên lý sinh lỗi ảo giác của AI

AI tạo sinh mã nguồn dựa trên xác suất từ dữ liệu đã học thay vì thực sự kiểm tra thư viện hoặc biên dịch chương trình. Khi người dùng đưa vào prompt một phương thức có vẻ hợp lý như `StringUtils.hasSpecialCharacters()`, AI có thể cho rằng phương thức đó tồn tại và tiếp tục sinh mã nguồn xung quanh nó mà không xác minh được tính chính xác.

Hiện tượng này được gọi là **hallucination (ảo giác AI)**. AI tạo ra thông tin hoặc API có vẻ đúng về mặt ngữ pháp và logic nhưng thực tế không tồn tại trong thư viện. Nếu lập trình viên không kiểm chứng lại tài liệu chính thức, mã nguồn sinh ra có thể bị lỗi biên dịch hoặc hoạt động không đúng như mong đợi.

## Prompt tối ưu mới

```text
Hãy viết một hàm Java kiểm tra xem một chuỗi có chứa ký tự đặc biệt hay không.

Yêu cầu:
- Chỉ sử dụng các API chính thức của Java Standard Library hoặc các thư viện phổ biến đã được kiểm chứng.
- Không được tự tạo hoặc giả định sự tồn tại của bất kỳ phương thức nào.
- Trước khi viết code, hãy nêu rõ lớp, phương thức hoặc API sẽ sử dụng và giải thích ngắn gọn lý do lựa chọn.
- Hãy cho biết API đó thuộc thư viện nào và chứng minh rằng nó thực sự tồn tại trong tài liệu chính thức.
- Sau đó viết mã nguồn Java hoàn chỉnh và giải thích cách hoạt động của chương trình.
```

## Đoạn mã nguồn Java do AI sinh ra

```java
import java.util.regex.Pattern;

public class StringValidator {

    // Ký tự đặc biệt: bất kỳ ký tự nào không phải chữ cái, chữ số hoặc khoảng trắng
    private static final Pattern SPECIAL_CHARACTER_PATTERN =
            Pattern.compile("[^a-zA-Z0-9\\s]");

    public static boolean containsSpecialCharacter(String text) {

        if (text == null) {
            return false;
        }

        return SPECIAL_CHARACTER_PATTERN.matcher(text).find();
    }

    public static void main(String[] args) {

        System.out.println(containsSpecialCharacter("HelloWorld"));
        System.out.println(containsSpecialCharacter("Hello@World"));
    }
}
```

## Cơ sở xác minh API

Đoạn mã trên sử dụng:

* `java.util.regex.Pattern`
* `Pattern.compile(String regex)`
* `matcher(CharSequence input)`
* `find()`

Đây đều là các API chính thức của Java Standard Library thuộc gói `java.util.regex`. Các phương thức này được tài liệu Java SE chính thức công bố và sử dụng để kiểm tra chuỗi theo biểu thức chính quy (Regular Expression).

Nhờ yêu cầu AI giải thích và xác minh API trước khi viết mã, nguy cơ sinh ra các phương thức không tồn tại như `StringUtils.hasSpecialCharacters()` được giảm đáng kể, giúp hạn chế hiện tượng hallucination và tăng độ tin cậy của kết quả.
