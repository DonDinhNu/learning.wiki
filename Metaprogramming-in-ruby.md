What?
cách viết code tự thay đổi và vận hành trong thời gian chạy

class method: dc gọi trên 1 lớp
instance method: gọi trên thực thể của class (Class.new)
các method của object cũng là các instance method của class của nó. Các method của class cũng chính là các instance method của nó.

Khi ta chạy đoạn sau, Ruby sẽ lần lượt chạy qua 3 bước:

obj.do_method(param)
Chuyển self thành receiver (obj)
Tìm method do_method(param) trong class của self
Thực thi method do_method(param)