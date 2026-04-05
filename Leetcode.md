Để biến LeetCode từ một "nỗ lực hành xác" thành một lộ trình thăng tiến kỹ năng C++ chuyên nghiệp, bạn cần thay đổi chiến thuật. Thay vì cố giải cho ra (rồi thôi), hãy coi mỗi bài toán là một cơ hội để **Refactor** (tối ưu hóa) và **Học mẫu hình** (Pattern).

Dưới đây là quy trình 4 bước giúp bạn "lột xác" từ code basic sang chuyên nghiệp:

---

## 1. Chiến thuật "30 Phút Vàng"
Đừng ngồi cả buổi để nghĩ một bài. Nếu sau **30 phút** bạn vẫn không có hướng giải:
* **Dừng lại:** Mở mục **Editorial** hoặc **Solutions**.
* **Cách học:** Đừng chép code. Hãy đọc ý tưởng (tư duy thuật toán) trước. Sau đó quay lại tự gõ code theo ý tưởng đó.
* **Ghi chú:** Lưu lại tên bài đó vào một file Excel/Notion để giải lại sau 1 tuần.

---

## 2. Cách "soi" Solution của các Pro (Quan trọng nhất)
Sau khi bài của bạn báo **Accepted**, đừng vội chuyển bài. Hãy vào mục **Solutions**, chọn ngôn ngữ **C++**, và tìm các bài có tiêu đề như *"Clean", "Short", "STL", "Modern C++"*.

**Hãy soi 3 thứ này:**
* **Cấu trúc dữ liệu:** Họ dùng `unordered_map` hay dùng một mảng `int[26]` để tiết kiệm bộ nhớ?
* **Hàm thư viện:** Họ dùng hàm gì mà mình chưa biết? (Ví dụ: `std::accumulate` thay vì vòng lặp cộng dồn).
* **Cú pháp:** Họ dùng `auto`, `lambda`, hay `bit manipulation` (toán tử bit) như thế nào?



---

## 3. Quy trình "Luyện Cú Pháp" qua từng bài
Mỗi khi giải xong bằng cách "basic" (kiểu C cũ), hãy ép mình viết lại (Refactor) bằng **Modern C++**.

**Ví dụ bài: "Tìm ký tự không lặp lại đầu tiên trong chuỗi"**

* **Code kiểu "Gà" (C-style):**
    ```cpp
    int firstUniqChar(string s) {
        int count[256] = {0};
        for(int i = 0; i < s.length(); i++) {
            count[(int)s[i]]++;
        }
        for(int i = 0; i < s.length(); i++) {
            if(count[(int)s[i]] == 1) return i;
        }
        return -1;
    }
    ```

* **Code kiểu "Pro" (Modern C++):**
    ```cpp
    int firstUniqChar(string s) {
        unordered_map<char, int> m;
        for (char c : s) m[c]++; // Range-based for + Hash map
        
        for (int i = 0; i < s.size(); ++i) {
            if (m[s[i]] == 1) return i;
        }
        return -1;
    }
    ```

---

## 4. Lộ trình học "Cuốn chiếu" (Topic-based)
Đừng giải bài ngẫu nhiên. Hãy giải theo từng chủ đề để hình thành "phản xạ cú pháp":

1.  **Array & String:** Luyện `std::vector`, `std::string`, `std::sort`, `std::reverse`.
2.  **Hash Table:** Luyện `std::unordered_map`, `std::unordered_set`. Đây là "bài tủ" của LeetCode.
3.  **Two Pointers / Sliding Window:** Học cách dùng `std::max`, `std::min`, và quản lý chỉ số thông minh.
4.  **Stack / Queue:** Học `std::stack`, `std::deque`, `std::priority_queue`.

---

## 5. Những "Trick" nhỏ nhưng cực lợi hại trong C++
Để code súc tích và chạy nhanh hơn trên LeetCode:

* **Tăng tốc I/O:** Thêm 2 dòng này vào đầu hàm `solution` để code chạy nhanh gấp đôi (vì mặc định C++ đồng bộ với C, làm chậm tốc độ đọc/ghi):
    ```cpp
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    ```
* **Dùng `emplace_back` thay vì `push_back`:** Giúp thêm phần tử vào vector nhanh hơn vì nó khởi tạo trực tiếp tại chỗ, tránh copy.
* **Dùng `{}` để trả về kết quả:** * Basic: `vector<int> res; res.push_back(i); res.push_back(j); return res;`
    * Pro: `return {i, j};`

---

### Tóm lại, công thức của bạn là:
> **Làm (Basic) $\rightarrow$ Xem Solution (Pro) $\rightarrow$ Ghi chú hàm mới $\rightarrow$ Làm lại (Modern Style).**