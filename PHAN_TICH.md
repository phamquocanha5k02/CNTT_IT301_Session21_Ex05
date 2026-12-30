# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

Sổ đặt cọc: `amounts = [900, 350, 1250, 600, 350, 800]`, `transfer = 700`:

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---|---|---|---|
| `0` | `900` | `[900]` | `-200` | Không |
| `1` | `350` | `[900, 350]` | `350` | Có (`seen.index(350) = 1`) $\rightarrow$ trả `((1, 1), 2)` |

## 2. Lỗi ghép một đơn với chính nó

- **Dòng gây lỗi:** `seen.append(amounts[j])` được đặt **trước** lệnh kiểm tra `if need in seen:`. Khi `amounts[j]` bằng đúng một nửa `transfer` (`350` với `700`, hoặc `900` với `1800`), `need == amounts[j]` vừa được đưa vào `seen` nên tự khớp ngay với chính đơn `j`.
- **Trái với bước nào:** Trái với thứ tự **B4 (tra `need` trong `seen`) trước, B5 (chưa có mới ghi khoản đang xét vào `seen`) sau**.
- **Vì sao khoản `1500` và `1600` không lộ lỗi:** Nửa khoản chuyển lần lượt là `750` và `800`. Trong các khoản được duyệt tới lúc khớp (`[900, 350, 1250, 600]` cho `1500` dừng ở `j = 3`; `[900, 350, 1250]` cho `1600` dừng ở `j = 2`), không có khoản nào bằng `750` hoặc `800` (đơn `800` ở tận `j = 5`), nên điều kiện tự ghép `need == amounts[j]` chưa từng xảy ra.

## 3. Vì sao một vòng lặp mà vẫn O(n²)

- Với `n = 60.000` đơn không có cặp khớp: ở mã hiện tại `seen` là một `list`. Tại bước `j` (`0..59999`), `seen` có `j + 1` phần tử và biểu thức `need in seen` phải quét tuần tự từ đầu đến cuối `list`.
- Tổng số phép so sánh phần tử xấp xỉ:
  $$1 + 2 + \dots + 60\,000 = \frac{60\,000 \times 60\,001}{2} = 1\,800\,030\,000 \approx 1{,}8 \text{ tỷ phép so.}$$
- Dù mã nguồn chỉ viết một vòng `for`, bên trong mỗi vòng lại chứa thao tác tìm kiếm tuyến tính $O(j)$ trên `list`, làm tổng thời gian thành $\sum_{j=0}^{n-1} O(j) = O(n^2)$.

## 4. Ghi gì vào từ điển

- Phải dùng từ điển `seen = {}` và ghi `seen[amounts[j]] = j` (ánh xạ **số tiền $\rightarrow$ chỉ số đơn trong sổ**) vì kế toán cần trả về đúng cặp vị trí `(i, j)` (`i < j`) để đánh dấu đã thu tiền trên sổ gốc. Nếu chỉ lưu tập số tiền (`set`), khi khớp lại phải dò ngược `amounts.index(need)` tốn thêm $O(n)$.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

- `j = 0` (`900`): `need = -200` không có trong `{}` $\rightarrow$ `seen = {900: 0}`, `steps = 1`.
- `j = 1` (`350`): `need = 350` không có trong `{900: 0}` $\rightarrow$ `seen = {900: 0, 350: 1}`, `steps = 2`.
- `j = 2` (`1250`): `need = -550` không có $\rightarrow$ `seen = {900: 0, 350: 1, 1250: 2}`, `steps = 3`.
- `j = 3` (`600`): `need = 100` không có $\rightarrow$ `seen = {900: 0, 350: 1, 1250: 2, 600: 3}`, `steps = 4`.
- `j = 4` (`350`): `need = 350` **có** trong `seen` (`seen[350] = 1`) $\rightarrow$ hàm dừng tại `j = 4`, trả về `((1, 4), 5)`.

## 6. Sổ có nhiều đơn cùng số tiền

- Với sổ có hai đơn `350` ở vị trí `1` và `4`: khi vòng lặp xét đến `j = 4`, `seen[350]` đang là `1`.
- Nếu sổ có ba đơn `350` (ví dụ ở vị trí `1, 4, 5`) và `transfer = 700`: ngay khi gặp đơn `350` thứ hai tại `j = 4`, hàm đã thấy `350 in seen` và trả ngay cặp hai đơn đầu tiên **`(1, 4)`** (dừng trước khi xét tới đơn thứ ba).

## 7. Độ phức tạp, so với hai con trỏ

- **Sau khi sửa (bảng băm một lượt):** Thời gian trung bình $O(n)$ (mỗi lần tra và ghi `dict` trung bình $O(1)$), bộ nhớ phụ $O(n)$ cho từ điển `seen`.
- **So với hai con trỏ:** Kỹ thuật hai con trỏ đòi hỏi dãy đã sắp xếp. Nếu sắp xếp lại `amounts` sẽ làm **mất vị trí ghi sổ gốc** (mà kế toán bắt buộc cần để đối soát), đồng thời bước sắp xếp kèm chỉ số cũng mất $O(n \log n)$ thời gian và $O(n)$ bộ nhớ phụ — chậm hơn duyệt một lượt với `dict` ($O(n)$).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Sổ rỗng `[]`, `transfer = 1500` | `(None, 0)` | `(None, 0)` |
| Một đơn `[900]`, `transfer = 1800` | `(None, 1)` | `(None, 1)` |
| Hai đơn cùng số tiền `[900, 350, 1250, 600, 350, 800]`, `transfer = 700` | `((1, 4), 5)` | `((1, 4), 5)` |
| Bằng 2 lần một đơn duy nhất `[900, 350, 1250, 600, 350, 800]`, `transfer = 1800` | `(None, 6)` | `(None, 6)` |
| Không có cặp nào `[900, 350, 1250, 600]`, `transfer = 5000` | `(None, 4)` | `(None, 4)` |
