 1. Phân tích Input / Output

Giả sử `queue` là `list[tuple[str, str]]` đã được xếp tăng dần theo tuple `(giờ hẹn, mã đơn)`. Giờ và `now` có định dạng `"HH:MM"`. Các hàm thay đổi trực tiếp list này.

| Hàm | Đầu vào | Kết quả thường | Trường hợp biên / bẫy |
|---|---|---|---|
| `add(queue, time, code)` | `queue`: list tuple; `time`, `code`: `str` | Chèn `(time, code)` theo thứ tự tuple và trả về vị trí kiểu `int` | Cùng giờ được xếp theo mã. Nếu đúng tuple đã tồn tại, không đổi hàng chờ và trả chuỗi `Đơn đã có trong hàng chờ: {code}`. |
| `cancel(queue, time, code)` | `queue`: list tuple; `time`, `code`: `str` | Trả `True` và xóa đúng tuple | Trả `False` nếu tuple không tồn tại, kể cả hàng chờ rỗng, hủy lần hai, hoặc mã có tồn tại nhưng giờ khác. |
| `pop_due(queue, now)` | `queue`: list tuple; `now`: `str` | Trả `list[str]` mã đơn có giờ nhỏ hơn `now`, theo thứ tự hàng chờ; đồng thời xóa các đơn đó | Giờ bằng `now` chưa đến lượt nên được giữ lại. Nếu `now` sớm hơn mọi đơn, trả `[]` và giữ nguyên; nếu muộn hơn mọi đơn, lấy hết. |

 2. Vì sao `cancel` cần kiểm tra tuple

`bisect_left(queue, (time, code))` trả về vị trí mà tuple cần tìm sẽ được chèn để giữ thứ tự. Vị trí này không chứng minh rằng đơn đang tồn tại: tuple vắng mặt vẫn có một vị trí chèn hợp lệ. Vì vậy, sau khi tìm vị trí cần kiểm tra `index < len(queue)` và `queue[index] == (time, code)` trước khi xóa. So sánh toàn bộ tuple cũng tránh xóa nhầm mã đơn có giờ hẹn khác.

Chạy tay trên hàng chờ của kịch bản trước thao tác hủy:

```text
queue = [
    ("08:30", "GH201"),
    ("09:00", "GH203"),
    ("09:00", "GH205"),
    ("10:15", "GH209"),
]
bisect_left(queue, ("10:00", "GH209")) == 3
queue[3] == ("10:15", "GH209") != ("10:00", "GH209")
```

Chỉ số `3` là điểm chèn trước đơn `10:15`, không phải đơn cần hủy. Do đó `cancel(queue, "10:00", "GH209")` trả `False` và hàng chờ không đổi.

 3. Mẹo tuple `(now,)`

Trên hàng chờ của kịch bản:

```text
bisect_left(queue, ("09:00",)) == 1
bisect_left(queue, ("09:00", "")) == 1
```

Chỉ số `1` là vị trí đầu tiên của giờ `09:00`, sau đơn `08:30`. Tuple một phần tử `("09:00",)` là tiền tố ngắn hơn mọi tuple hai phần tử cùng giờ, nên chắc chắn đứng trước toàn bộ đơn lúc `09:00`; nhờ đó chỉ số trả về chính là số đơn có giờ trước `09:00`. Với dữ liệu kịch bản, `("09:00", "")` cũng cho chỉ số `1` vì chuỗi mã `"GH..."` lớn hơn chuỗi rỗng. Tuy nhiên, nếu có mã rỗng thì tuple `("09:00", "")` có thể trùng với một đơn thực tế, nên dạng tiền tố `("09:00",)` mới diễn đạt ranh giới đúng một cách tổng quát.

 4. Thiết kế thuật toán

 `add(queue, time, code)`

1. **B1:** Tạo tuple `order = (time, code)`.
2. **B2:** Tìm `index = bisect_left(queue, order)`.
3. **B3:** Nếu `index` còn trong list và `queue[index] == order`, trả thông báo trùng, không sửa list.
4. **B4:** Nếu chưa có tuple, chèn `order` tại `index` bằng `insert` và trả `index`.

Lưu đồ:

```text
   Bắt đầu
      |
 Tạo tuple order
      |
 Tìm index bằng bisect_left
      |
 index < len(queue) và queue[index] == order?
    / Có                         \ Không
Trả thông báo                 insert(index, order)
không thay đổi queue          Trả index
    \                             /
              Kết thúc
```

### `cancel(queue, time, code)`

1. **B1:** Tạo tuple chính xác `(time, code)`.
2. **B2:** Tìm vị trí chèn bằng `bisect_left`.
3. **B3:** Kiểm tra vị trí nằm trong list và tuple ở đó khớp toàn bộ.
4. **B4:** Nếu khớp, xóa phần tử tại vị trí và trả `True`; nếu không, giữ nguyên list và trả `False`.

### `pop_due(queue, now)`

1. **B1:** Tìm `index = bisect_left(queue, (now,))`, tức ranh giới đầu tiên của các tuple có giờ bằng hoặc sau `now`.
2. **B2:** Lấy các tuple trong lát `queue[:index]` và trích mã theo thứ tự.
3. **B3:** Xóa lát `queue[:index]` khỏi list.
4. **B4:** Trả list mã vừa lấy. Các đơn đúng giờ `now` trở đi vẫn nằm trong hàng chờ.

 5. Bộ dữ liệu thử

Kết quả mong đợi dưới đây được tính theo thứ tự tuple và quy tắc “trước `now`”, trước khi đối chiếu bằng chương trình. Kết quả chạy thật được xác nhận bằng `pytest -q` (5 test đạt) và chạy trực tiếp kịch bản mẫu.

| # | Đầu vào / thao tác | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|---|
| 1 — Cùng giờ | Thêm lần lượt `("09:00","GH9")`, `("09:00","GH1")`, `("09:00","GH5")` | Vị trí lần lượt `0, 0, 1`; hàng chờ: `GH1, GH5, GH9` lúc `09:00` | Đạt; test `test_cung_gio_xep_theo_ma` |
| 2 — Thêm trùng | Thêm hai lần `("09:00","GH203")` | Lần đầu trả vị trí `0`; lần hai trả `Đơn đã có trong hàng chờ: GH203`; list chỉ có một tuple | Đạt; test `test_kich_ban_cua_de` |
| 3 — Hủy chính xác và không khớp | Hàng chờ `[("08:00","A"),("09:00","B")]`; hủy `("09:00","B")`, lặp lại, hủy `("09:00","A")`; cũng thử list rỗng | Trả lần lượt `True`, `False`, `False`, `False`; không xóa nhầm `("08:00","A")` | Đạt; test `test_huy_bien` và kịch bản mẫu |
| 4 — Biên lấy đơn | Hàng chờ `[("08:00","A"),("09:00","B")]`; gọi `pop_due` với `07:00`, `09:00`, rồi `23:59` | Lần lượt `[]` (giữ cả hai), `["A"]` (giữ `B` đúng giờ), `["B"]` (list rỗng) | Đạt; test `test_pop_due_bien` |
| 5 — Kịch bản giao | Hàng chờ mẫu; sau khi hủy `GH205`, gọi `pop_due` với `09:00` rồi `09:01` | Lần lượt `["GH201"]`, `["GH203"]`; còn `("10:15","GH209")` | Đạt; đầu ra chạy script khớp kịch bản yêu cầu |
| 6 — Dữ liệu lớn | 50.000 thao tác thêm/hủy sinh ngẫu nhiên theo seed cố định | Kết thúc dưới 2 giây; hàng chờ cuối bằng danh sách đã sắp của tập mô hình | Đạt; test `test_ngau_nhien_50000_thao_tac`; toàn bộ 5 test chạy trong `0.36s` |

 6. Độ phức tạp

Gọi `n` là số đơn hiện có và `k` là số đơn được lấy ra:

| Thao tác | Tìm vị trí | Chèn / xóa / lấy | Tổng thời gian |
|---|---:|---:|---:|
| `add` | `O(log n)` với `bisect_left` | Chèn giữa list phải dịch chuyển phần tử phía sau: tối đa `O(n)` | Tệ nhất `O(n)` |
| `cancel` | `O(log n)` với `bisect_left` | Xóa giữa list phải dịch chuyển phần tử phía sau: tối đa `O(n)` | Tệ nhất `O(n)` |
| `pop_due` | `O(log n)` với `bisect_left` | Trích `k` mã và xóa tiền tố, dịch chuyển phần còn lại: `O(n)` | `O(n)` |

