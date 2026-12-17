| Bản | Dự đoán số vùng | Vùng đo được | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
|:---:|:---:|:---:|:---:|:---:|
| A | 0, vì toàn div | 0 vùng|Gửi file lên W3C không thấy lỗi hay cảnh báo gì  | Giống nhau |
| B | Có banner,main,nevigation,complementary,contentinfo | đo được 4 vùng không có nevigation vì nó nằm trong banner | Gửi file trên W3C không có lỗi | Gốc để so |
| C | Có banner,main,nevigation | banner,main vì nev nằm trong banner | Không thấy báo lỗi | giống nhau |

Bản C ít vùng hơn bản B vì bản C có những thẻ lồng nhau nhiều hơn bản B.
Trình kiểm không chọn vì nó chỉ kiểm tra xem file HTML có hợp lệ hay không chứ không đánh giá được cấu trúc của file.
Chọn bản B giữ lại .