1. Phân tích vì sao prompt thô dễ bỏ sót lỗi

Prompt chung chung như "Mã này bị lỗi gì?" thường khiến AI chỉ kiểm tra các lỗi dễ thấy như:

Lỗi cú pháp (syntax error).
Lỗi biên dịch (compile error).
Cảnh báo của IDE.
Các vấn đề coding convention.

Trong đoạn mã trên:

Code biên dịch thành công.
Không có lỗi cú pháp.
Không xuất hiện exception khi chạy.
IDE cũng không cảnh báo nghiêm trọng.

Do đó, nếu chỉ hỏi chung chung, AI có thể kết luận rằng mã nguồn "không có lỗi" hoặc chỉ đưa ra nhận xét bề mặt.

Trong thực tế, đây là lỗi logic (logical bug). Vòng lặp bên trong khởi tạo:

for (int j = i; j < arr.length; j++)

Khi đó ở lần lặp đầu tiên:

i = 0
j = 0

Điều kiện:

arr[i] == arr[j]

trở thành:

arr[0] == arr[0]

luôn đúng.

Vì vậy hàm luôn trả về:

return arr[0];

ngay lần kiểm tra đầu tiên, kể cả khi mảng không hề có phần tử trùng lặp.

Ví dụ:

int[] arr = {1, 2, 3, 4};

Kết quả mong muốn:

null

Nhưng chương trình lại trả về:

1

Để phát hiện dạng lỗi này, prompt cần yêu cầu AI:

Thực hiện code tracing.
Chạy thử bằng test case cụ thể.
Phân tích từng vòng lặp.
Kiểm tra tính đúng đắn của thuật toán.
Đề xuất giải pháp tối ưu hơn. 2. Prompt tối ưu mới thiết kế
Bạn là một Senior Java Code Auditor và chuyên gia phân tích lỗi thuật toán.

Hãy phân tích đoạn mã Java dưới đây:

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

Không chỉ kiểm tra lỗi cú pháp hoặc compile.
Thực hiện code tracing từng bước.
Sử dụng test case:
int[] arr = {1, 2, 3, 4};
Giải thích chi tiết vì sao chương trình vẫn trả về 1 mặc dù mảng không có phần tử trùng lặp.
Xác định chính xác dòng mã gây lỗi logic.
Mô tả ảnh hưởng của việc khởi tạo biến j bằng i.
Đề xuất cách sửa.
Sau đó viết lại thuật toán bằng HashSet để:
Tìm phần tử trùng lặp đầu tiên.
Độ phức tạp thời gian O(N).
Độ phức tạp không gian O(N).
So sánh độ phức tạp giữa phiên bản cũ O(N²) và phiên bản mới O(N).
Xuất ra mã nguồn Java hoàn chỉnh đã sửa. 3. Mã nguồn Java đã sửa hoàn chỉnh (sử dụng HashSet)
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    /**
     * Tìm phần tử trùng lặp đầu tiên xuất hiện trong mảng.
     * Nếu không có phần tử trùng lặp thì trả về null.
     */
    public static Integer findDuplicate(int[] arr) {

        if (arr == null || arr.length == 0) {
            return null;
        }

        Set<Integer> seen = new HashSet<>();

        for (int num : arr) {

            if (seen.contains(num)) {
                return num;
            }

            seen.add(num);
        }

        return null;
    }

    public static void main(String[] args) {

        int[] arr1 = {1, 2, 3, 4};
        int[] arr2 = {1, 2, 3, 2, 5};

        System.out.println(findDuplicate(arr1));
        // Output: null

        System.out.println(findDuplicate(arr2));
        // Output: 2
    }

}
