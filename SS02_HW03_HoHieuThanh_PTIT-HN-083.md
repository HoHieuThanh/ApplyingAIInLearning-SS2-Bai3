1. Giải thích nguyên lý sinh lỗi ảo giác (Hallucination)

AI tạo ra câu trả lời dựa trên các mẫu dữ liệu đã học thay vì thực sự biên dịch hoặc kiểm tra mã nguồn trên môi trường Java. Khi người dùng đưa vào prompt một thông tin có vẻ hợp lý như StringUtils.hasSpecialCharacters(), AI có thể cho rằng đây là một API có thật vì:

Tên phương thức nghe rất phù hợp với chức năng kiểm tra ký tự đặc biệt.
Lớp StringUtils của Apache Commons Lang là một thư viện phổ biến và chứa rất nhiều phương thức xử lý chuỗi.
Prompt đã vô tình "mớm mồi" (leading prompt), khiến AI ưu tiên xây dựng lời giải dựa trên giả định đó thay vì kiểm chứng sự tồn tại của phương thức.

Kết quả là AI có thể sinh ra mã nguồn gọi một API không tồn tại, dẫn đến lỗi biên dịch. Đây là một dạng hallucination - AI tạo ra thông tin có vẻ đúng nhưng thực tế không có thật.

2. Prompt tối ưu mới

Hãy viết một hàm Java kiểm tra xem một chuỗi có chứa ký tự đặc biệt hay không. Chỉ sử dụng các API chính thức của Java Standard Library hoặc các thư viện phổ biến có tài liệu chính thức. Trước khi viết code, hãy nêu rõ phương thức hoặc lớp sẽ sử dụng và giải thích ngắn gọn tại sao nó tồn tại trong thư viện đó. Nếu sử dụng thư viện bên ngoài, hãy chỉ ra tài liệu hoặc API chính thức chứng minh phương thức đó có thật. Không được tự tạo hoặc giả định sự tồn tại của bất kỳ phương thức nào chưa được kiểm chứng.

3. Đoạn mã nguồn Java do AI sinh ra sau khi chạy prompt

Giải thích ngắn gọn:

Giải pháp dưới đây sử dụng lớp Pattern của package java.util.regex, là API chính thức của Java Standard Library. Phương thức Pattern.compile() và Matcher.find() đều tồn tại trong tài liệu Java và được sử dụng để kiểm tra chuỗi có khớp với biểu thức chính quy hay không.

import java.util.regex.Pattern;

public class SpecialCharacterChecker {

    private static final Pattern SPECIAL_CHARACTER_PATTERN =
            Pattern.compile("[^a-zA-Z0-9 ]");

    public static boolean hasSpecialCharacter(String text) {

        if (text == null) {
            return false;
        }

        return SPECIAL_CHARACTER_PATTERN
                .matcher(text)
                .find();
    }

    public static void main(String[] args) {

        System.out.println(
                hasSpecialCharacter("HelloWorld")
        ); // false

        System.out.println(
                hasSpecialCharacter("Hello@World")
        ); // true

        System.out.println(
                hasSpecialCharacter("Java#2025")
        ); // true
    }
}
Cơ sở kiểm chứng

Các API được sử dụng đều là API chính thức của Java:

java.util.regex.Pattern
Pattern.compile(String regex)
Pattern.matcher(CharSequence input)
Matcher.find()

Nhờ yêu cầu AI phải nêu rõ API sử dụng và cơ sở kiểm chứng, prompt mới giúp giảm đáng kể nguy cơ sinh ra mã nguồn dựa trên các phương thức không tồn tại (hallucination).