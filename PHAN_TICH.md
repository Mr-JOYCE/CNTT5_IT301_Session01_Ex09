# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | `text: str` (chuỗi thời điểm dạng `"HH:MM"`) | `int` trong đoạn `0..23` (ví dụ `"20:15"` -> `20`) | - Thừa khoảng trắng (`" 09:05 "`): vẫn trả về `9`<br>- Sai định dạng / ngoài khoảng (`"24:10"`, `"07:60"`, `"9:05"`, `"ab:cd"`, `""`, `"12-30"`, `"123:4"`): trả về `None` |
| `count_by_hour(times)` | `times: list[str]` (danh sách các chuỗi thời điểm đặt hàng) | `tuple[list[int], int]` gồm list đúng 24 số đếm (`counts[0..23]`) và số dòng lỗi (`invalid_count`) | - Dòng thừa khoảng trắng: được đếm bình thường vào đúng giờ<br>- Dòng lỗi: không cộng vào `counts`, tăng `invalid_count` lên 1, không gây ngoại lệ<br>- Danh sách rỗng `[]`: trả về `([0]*24, 0)` |
| `peak_hour_message(times)` | `times: list[str]` (danh sách các chuỗi thời điểm đặt hàng) | `str`: `"Giờ cao điểm: HH:00 - HH:59 (X đơn). Bỏ qua Y dòng lỗi."` | - Hai khung giờ bằng nhau: chọn khung giờ sớm hơn<br>- Giờ 1 chữ số (0..9): định dạng 2 chữ số với số 0 ở đầu (`00:00 - 00:59`, `08:00 - 08:59`)<br>- Danh sách rỗng hoặc toàn dòng lỗi: `"Chưa có đơn hàng hợp lệ. Bỏ qua Y dòng lỗi."` |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

- Một ngày chỉ có đúng **24 khung giờ cố định** từ `0` đến `23`, và bài toán chỉ cần biết **số lượng đơn** trong mỗi khung giờ (không cần biết phút cụ thể hay danh sách từng đơn).
- Do đó, dùng một mảng cố định `counts = [0] * 24` để cộng dồn trực tiếp khi duyệt từng phần tử là đủ để xác định giờ cao điểm mà không cần lưu lại hàng trăm nghìn đơn vào bộ nhớ.

Sau khi xử lý danh sách trong kịch bản chạy thử:
`["20:15", " 09:05 ", "20:47", "13:30", "24:10", "21:02", "07:60", "20:59", "9:05", "13:01", "21:40"]`
(bỏ qua 3 dòng lỗi: `"24:10"`, `"07:60"`, `"9:05"`), các ô khác 0 là:

| Giờ | Số đơn |
|---|---|
| 9 (`09:00 - 09:59`) | 1 |
| 13 (`13:00 - 13:59`) | 2 |
| 20 (`20:00 - 20:59`) | 3 |
| 21 (`21:00 - 21:59`) | 2 |

*(Các ô còn lại từ 0 đến 23 đều có giá trị `0`.)*

## 3. Các bước kiểm tra trong parse_hour

Thứ tự kiểm tra một chuỗi `text`:
1. Kiểm tra kiểu dữ liệu là `str` (nếu không phải thì trả về `None`).
2. Xóa khoảng trắng hai đầu: `cleaned = text.strip()`.
3. Kiểm tra độ dài phải đúng 5 ký tự (`len(cleaned) == 5`) và ký tự ở chỉ số 2 phải là dấu `:` (`cleaned[2] == ":"`).
4. Tách phần giờ `hour_str = cleaned[:2]` và phần phút `minute_str = cleaned[3:]`, kiểm tra cả hai đều chỉ gồm các chữ số ASCII `0..9`.
5. Chuyển sang số nguyên `hour = int(hour_str)` và `minute = int(minute_str)`.
6. Kiểm tra miền giá trị hợp lệ: `0 <= hour <= 23` và `0 <= minute <= 59`. Nếu thỏa mãn trả về `hour`, ngược lại trả về `None`.

**Vì sao phải kiểm tra độ dài và dấu `:` trước khi gọi `int()`?**
- Nếu không kiểm tra độ dài và vị trí dấu `:`, việc cắt chuỗi có thể cắt sai vị trí hoặc nhận các chuỗi sai định dạng như `"9:05"`, `"12-30"`, `"123:4"`, `""`, thậm chí chấp nhận chuỗi chứa dấu `+`/`-` như `"-1:05"` nếu không kiểm tra ký tự số.
- Nếu gọi `int()` trực tiếp trên chuỗi không phải chữ số (như `"ab"`, `""`, `"3:"`), Python sẽ phát sinh ngoại lệ `ValueError` làm dừng chương trình. Kiểm tra định dạng trước giúp loại bỏ toàn bộ chuỗi lỗi an toàn mà không cần dựa vào xử lý ngoại lệ.

## 4. Mã giả của peak_hour_message

```text
HÀM peak_hour_message(times):
    counts, invalid_count <- count_by_hour(times)

    peak_hour <- 0
    max_orders <- counts[0]

    VỚI hour TỪ 1 ĐẾN 23:
        NẾU counts[hour] > max_orders THÌ      // Chỉ cập nhật khi lớn hơn hẳn (>)
            max_orders <- counts[hour]
            peak_hour <- hour

    NẾU max_orders == 0 THÌ
        TRẢ VỀ "Chưa có đơn hàng hợp lệ. Bỏ qua {invalid_count} dòng lỗi."

    TRẢ VỀ "Giờ cao điểm: {peak_hour:02d}:00 - {peak_hour:02d}:59 ({max_orders} đơn). Bỏ qua {invalid_count} dòng lỗi."
```

**Chỗ bảo đảm chọn khung giờ sớm hơn khi bằng nhau:**
- Vòng lặp duyệt `hour` tăng dần từ `0` đến `23` và điều kiện so sánh dùng dấu lớn hơn hẳn `>` (`counts[hour] > max_orders`), **không** dùng `>=`.
- Khi một khung giờ muộn hơn có cùng số đơn với `max_orders`, điều kiện `>` sai nên `peak_hour` không bị ghi đè, giữ nguyên khung giờ sớm hơn.

## 5. Độ phức tạp

Gọi `n` là số dòng trong danh sách `times`:

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` | O(n) | O(1) |
| `peak_hour_message` | O(n) | O(1) |

*(Trong `count_by_hour`, mỗi dòng được xử lý trong O(1) và chỉ lưu cố định 24 ô đếm. Trong `peak_hour_message`, sau khi gọi `count_by_hour` tốn O(n), vòng lặp tìm cực đại chỉ chạy cố định 24 bước là O(1), nên tổng thời gian vẫn là O(n) và bộ nhớ phụ là O(1).)*

**So với cách lưu tất cả các giờ rồi sắp xếp:**
- **Về thời gian:** Lưu và sắp xếp tốn **O(n log n)**, chậm hơn rõ rệt khi `n` lên tới hàng trăm nghìn đơn; cách 24 ô đếm chỉ duyệt một lần nên đạt **O(n)**.
- **Về bộ nhớ phụ:** Lưu tất cả các giờ hợp lệ tốn **O(n)** bộ nhớ (tăng tuyến tính theo số đơn), dễ gây áp lực RAM khi chạy báo cáo đồng thời cho nhiều gian hàng; cách 24 ô đếm chỉ tốn cố định **O(1)** (24 số nguyên), không phụ thuộc `n`.

## 6. Thêm khung giờ vắng nhất

Để xem thêm **khung giờ vắng nhất** trong các khung giờ có ít nhất 1 đơn:
- **Cần thêm vào thiết kế:** Không cần thay đổi `parse_hour` hay `count_by_hour`, vì mảng `counts` 24 ô đã chứa đầy đủ số đơn của mọi khung giờ. Trong `peak_hour_message` (hoặc một hàm phụ), chỉ cần thêm 2 biến `quiet_hour = None` và `min_orders = None`, rồi ngay trong cùng vòng lặp 24 giờ (từ `0` đến `23`), với mỗi giờ có `counts[hour] > 0`, cập nhật nếu `min_orders is None or counts[hour] < min_orders` (dùng `<` để ưu tiên giờ sớm hơn nếu bằng nhau).
- **Độ phức tạp có thay đổi không?** **Không thay đổi.** Vẫn chỉ quét thêm vài phép so sánh trên đúng 24 ô đếm (O(1)) và dùng thêm 2 biến nguyên (O(1)), nên toàn bộ thuật toán giữ nguyên thời gian **O(n)** và bộ nhớ phụ **O(1)**.
