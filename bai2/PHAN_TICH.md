# phân tích và thiết kế: định dạng số tiền trên biên lai

## 1. input / output

| hàm         | đầu vào (kiểu dữ liệu) | trả về khi hợp lệ                                       | trả về trong các bẫy                                                                                                 |
| ------------ | ---------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| format_money | amount: int                  | chuỗi có dấu chấm ngăn cách mỗi 3 chữ số từ phải | dưới 1000: giữ nguyên; nhóm 0 đầu: đủ 3 chữ số (1.005); số âm: dấu - ở đầu; số lớn: đúng mọi nhóm |
| receipt_line | name: str, amount: int       | chuỗi chuyển tiền cho tên: số tiềnđ                  | tên trống/chỉ khoảng trắng: không rõ người nhận; tên thừa khoảng trắng: gộp còn 1 dấu cách             |

## 2. ba câu hỏi kiểm tra cho format_money

trường hợp cơ sở: amount < 1000 (sau khi đã xử lý dấu âm) trả về str(amount).
phần ghép: lấy format_money(amount // 1000) nối dấu chấm nối ba chữ số cuối đã đệm đủ 3 chữ số (amount % 1000).
mỗi lần gọi: amount giảm xuống amount // 1000 nên tiến về dưới 1000.

## 3. chạy tay format_money(1005000)

| lời gọi | amount  | phần đầu | ba chữ số cuối | trả về  |
| --------- | ------- | ----------- | ----------------- | --------- |
| 1         | 1005000 | 1005        | 0                 | 1.005.000 |
| 2         | 1005    | 1           | 5                 | 1.005     |
| 3         | 1       | -           | -                 | 1         |

bước làm cách viết nhanh ra 1.5.0:
khi viết tail = str(amount % 1000) mà không đệm 0, thì 1005000 % 1000 = 0 thành 0, 1005 % 1000 = 5 thành 5, nên nối thành 1.5.0 thay vì 1.005.000.

## 4. xử lý số âm ở đâu

xử lý trước khi đệ quy: nếu amount < 0 thì return - + format_money(-amount).
vì nếu để trong cơ sở hoặc phần ghép thì dấu - có thể bị chen vào giữa các nhóm hoặc lặp lại nhiều lần. xử lý một lần ở ngoài cùng giữ dấu - luôn ở đầu chuỗi.

## 5. số lời gọi với số có d chữ số

khoảng d/3 + 1 lời gọi (mỗi lần bỏ 3 chữ số). với d nhỏ (dưới 20-30 chữ số) không lo recursionerror vì giới hạn đệ quy python khoảng 1000.

## 6. độ phức tạp

thời gian o(d) theo số chữ số d vì mỗi lời gọi xử lý 3 chữ số và có khoảng d/3 lời gọi.
cũng là o(log n) theo giá trị n vì mỗi lần chia 1000 nên số lần lặp tỷ lệ log1000(n).
hai cách ghi đều đúng vì d sấp xỉ  log10(n) + 1 nên o(d) tương đương o(log n).

cách str(amount) rồi chèn dấu chấm từ phải sang không bắt buộc đệ quy, có thể dùng vòng lặp. ưu điểm: dễ hiểu, ít lời gọi. nhược điểm: bài yêu cầu đệ quy và không dùng vòng lặp; trên thiết bị python rút gọn có thể hạn chế một số thao tác chuỗi.
