# Phân tích và thiết kế: thiết bị dùng chung

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `shared_devices` | `logins`: `list[tuple[str, str]]` (mỗi phần tử là `(mã tài khoản, mã thiết bị)`)<br>`limit`: `int` (ngưỡng số tài khoản tối thiểu) | `dict[str, list[str]]` ánh xạ `mã thiết bị` → danh sách các `mã tài khoản` khác nhau (thứ tự gặp lần đầu), chỉ giữ thiết bị có số tài khoản $\ge$ `limit`. Thứ tự thiết bị theo lần xuất hiện đầu tiên. | - `limit < 2`: báo `ValueError: Ngưỡng phải từ 2 trở lên`.<br>- `logins` rỗng (`[]`): trả `{}`.<br>- Đăng nhập lại cùng `(account, device)`: chỉ tính 1 lần.<br>- Viết hoa/thường hoặc có khoảng trắng: chuẩn hóa `.strip().upper()` trước khi lưu. |
| `suspicious_accounts` | `logins`: `list[tuple[str, str]]`<br>`limit`: `int` | `list[str]` chứa các mã tài khoản thuộc các thiết bị đáng ngờ, không trùng lặp, giữ thứ tự gặp lần đầu trong kết quả của `shared_devices`. | - `limit < 2`: báo `ValueError: Ngưỡng phải từ 2 trở lên`.<br>- `logins` rỗng hoặc không có thiết bị đạt ngưỡng: trả `[]`.<br>- Tài khoản xuất hiện trên nhiều thiết bị đáng ngờ: chỉ xuất hiện 1 lần. |
| `alert_lines` | `logins`: `list[tuple[str, str]]`<br>`limit`: `int` | `list[str]` gồm các dòng cảnh báo theo định dạng `"Thiết bị <DEV>: <số lượng> tài khoản (<KH1>, <KH2>, ...)"`, mỗi thiết bị đáng ngờ 1 dòng. | - `limit < 2`: báo `ValueError: Ngưỡng phải từ 2 trở lên`.<br>- `logins` rỗng hoặc không có thiết bị đạt ngưỡng: trả `["Không có thiết bị đáng ngờ"]`. |

## 2. Chạy tay shared_devices(logins, 3)

| Lượt | Cặp đã gặp | Tài khoản theo thiết bị |
|---|---|---|
| 1. `("KH001", "dev-a1")` → `("KH001", "DEV-A1")` | `{("KH001", "DEV-A1")}` | `{"DEV-A1": ["KH001"]}` |
| 2. `("KH002", "DEV-B7")` → `("KH002", "DEV-B7")` | `{("KH001", "DEV-A1"), ("KH002", "DEV-B7")}` | `{"DEV-A1": ["KH001"], "DEV-B7": ["KH002"]}` |
| 3. `("KH003", "DEV-A1")` → `("KH003", "DEV-A1")` | `{..., ("KH003", "DEV-A1")}` | `{"DEV-A1": ["KH001", "KH003"], "DEV-B7": ["KH002"]}` |
| 4. `("KH001", "DEV-A1")` *(bỏ qua vì đã có trong set)* | Giữ nguyên | `{"DEV-A1": ["KH001", "KH003"], "DEV-B7": ["KH002"]}` |
| 5. `("KH004", "DEV-A1 ")` → `("KH004", "DEV-A1")` | `{..., ("KH004", "DEV-A1")}` | `{"DEV-A1": ["KH001", "KH003", "KH004"], "DEV-B7": ["KH002"]}` |
| 6. `("KH005", "DEV-C3")` → `("KH005", "DEV-C3")` | `{..., ("KH005", "DEV-C3")}` | `{"DEV-A1": ["KH001", "KH003", "KH004"], "DEV-B7": ["KH002"], "DEV-C3": ["KH005"]}` |
| 7. `("KH002", "DEV-C3")` → `("KH002", "DEV-C3")` | `{..., ("KH002", "DEV-C3")}` | `{"DEV-A1": ["KH001", "KH003", "KH004"], "DEV-B7": ["KH002"], "DEV-C3": ["KH005", "KH002"]}` |
| 8. `("kh006", "DEV-B7")` → `("KH006", "DEV-B7")` | `{..., ("KH006", "DEV-B7")}` | `{"DEV-A1": ["KH001", "KH003", "KH004"], "DEV-B7": ["KH002", "KH006"], "DEV-C3": ["KH005", "KH002"]}` |
| 9. `("KH005", "DEV-B7")` → `("KH005", "DEV-B7")` | `{..., ("KH005", "DEV-B7")}` | `{"DEV-A1": ["KH001", "KH003", "KH004"], "DEV-B7": ["KH002", "KH006", "KH005"], "DEV-C3": ["KH005", "KH002"]}` |

Sau khi lọc `len(accounts) >= 3`, hàm trả về:
`{"DEV-A1": ["KH001", "KH003", "KH004"], "DEV-B7": ["KH002", "KH006", "KH005"]}` (loại `"DEV-C3"` vì chỉ có 2 tài khoản).

## 3. Khóa tuple và kiểm tra đăng nhập lại

- **Cấu trúc dùng để kiểm tra với chi phí trung bình $O(1)$:** Dùng `set` lưu các cặp `(account, device)` đã chuẩn hóa (`seen_pairs = set()`). Vì `set` trong Python được cài đặt bằng bảng băm (hash table), phép kiểm tra `pair in seen_pairs` và thêm mới `seen_pairs.add(pair)` đều đạt thời gian trung bình $O(1)$.
- **Vì sao khóa là `tuple` mà không phải `list`:** `tuple` là kiểu dữ liệu bất biến (*immutable*) và chứa các phần tử `str` (cũng bất biến) nên có giá trị băm cố định (*hashable*), dùng được làm phần tử của `set` hoặc khóa của `dict`. Ngược lại, `list` là kiểu khả biến (*mutable*), không *hashable*; nếu đưa `list` vào `set` Python sẽ báo lỗi `TypeError: unhashable type: 'list'`.

## 4. So sánh list và set các cặp

Giả sử một thiết bị đang có $m$ tài khoản khác nhau:
- **Dùng `account in accounts_of[device]` (kiểu `list`):** Python phải duyệt tuần tự từng phần tử trong list để so sánh, nên mỗi lần kiểm tra tốn **$O(m)$** (trường hợp xấu nhất khi không có hoặc nằm cuối list). Nếu thiết bị có nhiều tài khoản đăng nhập lặp lại, tổng chi phí tăng lên bậc hai **$O(m^2)$**.
- **Dùng `(account, device) in seen_pairs` (kiểu `set`):** Python tính mã băm của cặp `(account, device)` và nhảy thẳng tới ô tương ứng trong bảng băm, nên mỗi lần kiểm tra chỉ tốn trung bình **$O(1)$** (không phụ thuộc vào $m$). Điều này giúp xử lý 400.000 lượt đăng nhập trong chưa đầy 1 giây.

## 5. Vị trí kiểm tra limit

Kiểm tra `if limit < 2: raise ValueError("Ngưỡng phải từ 2 trở lên")` phải nằm ở ngay đầu hàm `shared_devices` vì:
1. **Thất bại sớm (*fail-fast*):** Tránh tốn CPU và bộ nhớ duyệt toàn bộ `logins` (có thể lên tới 400.000 dòng) rồi mới phát hiện `limit` không hợp lệ.
2. **Đảm bảo tính nhất quán khi `logins` rỗng:** Nếu đặt sau hoặc trong vòng lặp duyệt `logins`, khi `logins = []` và `limit = 1`, vòng lặp không chạy và hàm sẽ trả về `{}` thay vì báo lỗi `ValueError`.
3. **Tái sử dụng chung:** Cả `suspicious_accounts` và `alert_lines` đều gọi lại `shared_devices` đầu tiên nên tự động kế thừa việc kiểm tra ngưỡng này.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| **Bẫy 1 (Đăng nhập lại):** `shared_devices([("KH1", "DEV-1"), ("KH1", "DEV-1"), ("KH1", "DEV-1")], 2)` | `{}` | `{}` |
| **Bẫy 2 (Viết khác kiểu & khoảng trắng):** `shared_devices([("kh1", " dev-1 "), ("KH2", "DEV-1"), ("kh1", "DEV-1")], 2)` | `{"DEV-1": ["KH1", "KH2"]}` | `{"DEV-1": ["KH1", "KH2"]}` |
| **Bẫy 3 (Tài khoản ở nhiều thiết bị):** `suspicious_accounts([("KH1", "DEV-1"), ("KH2", "DEV-1"), ("KH1", "DEV-2"), ("KH3", "DEV-2")], 2)` | `["KH1", "KH2", "KH3"]` | `["KH1", "KH2", "KH3"]` |
| **Bẫy 4a (Ngưỡng sai):** `shared_devices([("KH1", "DEV-1")], 1)`, `limit = 0`, `limit = -3` | Báo `ValueError: Ngưỡng phải từ 2 trở lên` | Báo `ValueError: Ngưỡng phải từ 2 trở lên` |
| **Bẫy 4b (Nhật ký rỗng):** `shared_devices([], 2)`, `suspicious_accounts([], 2)`, `alert_lines([], 2)` | `{}`, `[]`, `["Không có thiết bị đáng ngờ"]` | `{}`, `[]`, `["Không có thiết bị đáng ngờ"]` |
| **Bẫy 5 (Dữ liệu lớn):** 400.000 lượt đăng nhập trên 50.000 thiết bị | Chạy xong dưới 3 giây | Đạt (độ phức tạp $O(N)$ trung bình) |

## 7. Độ phức tạp

Gọi $N$ là số lượt đăng nhập trong `logins`, $D$ là số thiết bị khác nhau, $K$ là số cặp `(tài khoản, thiết bị)` duy nhất ($K \le N$).

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `shared_devices` | **Trung bình $O(N)$** — duyệt `logins` đúng 1 lần, mỗi thao tác chuẩn hóa chuỗi, tra/thêm `set` và `dict` trung bình $O(1)$, cuối cùng lọc qua $D$ thiết bị ($D \le N$). | **$O(K)$** (xấu nhất $O(N)$) — lưu `seen_pairs` chứa tối đa $K$ tuple và `accounts_by_device` chứa tối đa $K$ mã tài khoản. |
| `suspicious_accounts` | **Trung bình $O(N)$** — gọi `shared_devices` tốn $O(N)$, sau đó duyệt qua tối đa $K$ tài khoản trong các thiết bị đáng ngờ, kiểm tra trùng bằng `seen_accounts` (`set`) trung bình $O(1)$. | **$O(K)$** (xấu nhất $O(N)$) — lưu kết quả từ `shared_devices`, tập `seen_accounts` và danh sách `result`. |
| `alert_lines` | **Trung bình $O(N)$** — gọi `shared_devices` tốn $O(N)$, sau đó định dạng chuỗi cho tối đa $D$ thiết bị với tổng cộng tối đa $K$ mã tài khoản. | **$O(K)$** (xấu nhất $O(N)$) — lưu kết quả từ `shared_devices` và danh sách chuỗi cảnh báo `lines`. |