


BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp) (100 điểm)
Bối cảnh: Một lập trình viên viết hàm tìm phần tử trùng lặp đầu tiên trong một mảng số nguyên. Tuy nhiên, do viết sai vòng lặp bên trong, hàm luôn luôn trả về phần tử đầu tiên của mảng (arr[0]) bất kể mảng đó có phần tử trùng lặp thực sự hay không.
Mã nguồn lỗi (Java):
public class DuplicateFinder {

    // Lỗi logic: j bắt đầu từ i dẫn đến việc phần tử tự so sánh với chính nó (arr[i] == arr[i] luôn đúng)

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

 

Đề bài:
Phân tích tại sao prompt chung chung như "Mã này bị lỗi gì?" lại dễ khiến AI bỏ sót lỗi logic biên (do code hoàn toàn đúng cú pháp và không bị cảnh báo compile).
Thiết kế một prompt mới gửi kèm đoạn code lỗi trên. Trong prompt, bạn hãy đặt vai trò AI làm Code Auditor, đưa ra một ca kiểm thử cụ thể (ví dụ: mảng {1, 2, 3, 4} - không có phần tử trùng nhưng code chạy vẫn trả về 1), và yêu cầu AI sửa lại mã nguồn bằng cách sử dụng cấu trúc dữ liệu HashSet để nâng cao hiệu năng từ độ phức tạp O(N2) xuống O(N).
Yêu cầu đầu ra:
Đoạn phân tích lý do prompt thô dễ bỏ sót lỗi.
Nội dung Prompt tối ưu mới thiết kế.
Mã nguồn Java đã sửa hoàn chỉnh sử dụng HashSet do AI sinh ra (nằm trong khối code markdown).