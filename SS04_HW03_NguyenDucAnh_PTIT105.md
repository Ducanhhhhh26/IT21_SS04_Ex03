# Bài tập 3

## BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

### 1. Phân tích lý do Prompt thô dễ bỏ sót lỗi

Một prompt chung chung như *"Mã này bị lỗi gì?"* tiềm ẩn nguy cơ cực cao khiến AI bỏ sót lỗi logic (Semantic/Logic Error) bởi những nguyên nhân sau:
- **Không có lỗi cú pháp (Syntax-Error Free):** Đoạn mã được viết chuẩn chỉ theo cú pháp Java, có thể biên dịch thành công mà không sinh ra cảnh báo (Compile Warning). Khi nhận được một prompt chung chung, AI thường ưu tiên "quét" lỗi cú pháp trước tiên. Nếu không thấy, nó dễ dàng kết luận là *"Đoạn mã của bạn hoạt động bình thường"*.
- **Thiếu Test Case làm hệ quy chiếu:** Máy tính không thể đoán được mong muốn thực tế (Business Logic) của bạn nếu bạn không đưa ra dữ liệu kiểm chứng. Hành vi phần tử thứ `i` tự so sánh với phần tử thứ `j` (khi `i == j`) là một phép toán hoàn toàn hợp lệ về mặt kỹ thuật lập trình. Nếu không có ví dụ cụ thể chỉ ra tính bất hợp lý của kết quả (ví dụ mảng `{1, 2, 3, 4}` lại trả về `1`), AI sẽ không có manh mối để phát hiện sự sai lệch về mặt nghiệp vụ.
- **Phạm vi vấn đề quá rộng:** Đặt câu hỏi mù mờ sẽ khiến AI phân tích lan man. AI có thể đi sửa cách đặt tên biến, gợi ý thêm JavaDoc, thay vì tập trung vào bắt đúng cái lỗi khởi tạo sai điều kiện lặp `int j = i`.

---

### 2. Nội dung Prompt tối ưu mới thiết kế

Để hướng dẫn AI phát hiện và giải quyết triệt để vấn đề đồng thời tối ưu hiệu năng, prompt mới được thiết kế như sau:

**[Prompt Tối Ưu]**
```text
Hãy đóng vai trò là một chuyên gia đánh giá mã nguồn (Code Auditor) dày dặn kinh nghiệm.

Đoạn mã Java dưới đây có nhiệm vụ tìm phần tử trùng lặp đầu tiên trong mảng. Tuy nhiên, nó đang dính một lỗi logic nghiêm trọng khiến kết quả trả về bị sai. 
Ví dụ (Test Case): Khi tôi truyền vào một mảng không có phần tử trùng lặp là `int[] arr = {1, 2, 3, 4}`, thay vì trả về `null` như mong đợi, hàm lại luôn trả về kết quả là `1`.

[Mã nguồn]
public class DuplicateFinder {
    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return null;
    }
}

Yêu cầu thực hiện:
1. Giải thích chi tiết nguyên nhân dẫn đến kết quả sai đối với Test Case trên.
2. Sửa lại mã nguồn trên. Đặc biệt, yêu cầu không dùng lại 2 vòng lặp lồng nhau mà hãy sử dụng cấu trúc dữ liệu `HashSet` để nâng cao hiệu năng, giảm độ phức tạp thuật toán từ O(N^2) xuống O(N).
3. Cung cấp mã nguồn Java hoàn chỉnh đã tối ưu vào trong một khối code (markdown).
```

---

### 3. Kết quả trả về mô phỏng từ AI (Theo đúng Prompt trên)

**Giải thích nguyên nhân lỗi:**
Trong Test Case với mảng `{1, 2, 3, 4}`, lỗi xảy ra ngay từ lần lặp đầu tiên do vòng lặp thứ hai khởi tạo biến `int j = i`. Khi `i = 0` và `j = 0`, phép so sánh `if (arr[0] == arr[0])` được thực thi. Vì một phần tử khi so sánh với chính nó luôn luôn bằng nhau, điều kiện này lập tức trả về `true` và hàm kích hoạt lệnh `return arr[0]` (tức là số `1`). Do đó, thuật toán bị kết thúc sớm và báo kết quả sai mà chưa kịp tiến hành bất kỳ phép so sánh chéo nào khác.

**Mã nguồn Java hoàn chỉnh và tối ưu (Sử dụng HashSet):**

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    /**
     * Tìm phần tử trùng lặp đầu tiên trong mảng.
     * Tối ưu hóa bằng HashSet để đạt độ phức tạp thời gian O(N).
     */
    public static Integer findDuplicate(int[] arr) {
        // Kiểm tra mảng rỗng hoặc null để tránh lỗi NullPointerException
        if (arr == null || arr.length == 0) {
            return null;
        }

        // Khởi tạo HashSet để ghi nhớ các phần tử đã duyệt qua
        Set<Integer> seenElements = new HashSet<>();

        for (int num : arr) {
            // Nếu phần tử đã tồn tại trong HashSet, đây chính là phần tử bị trùng đầu tiên
            if (seenElements.contains(num)) {
                return num;
            }
            // Nếu chưa có, thêm phần tử vào tập hợp để làm mốc kiểm tra cho các số tiếp theo
            seenElements.add(num);
        }

        // Đã duyệt hết mảng mà không có phần tử trùng lặp
        return null;
    }
}
```
