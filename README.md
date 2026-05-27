
# BÁO CÁO THỰC HÀNH POSTMAN

## 1. Thông tin bài thực hành

- Môn học: Kiểm thử phần mềm
- Công cụ sử dụng: Postman
- Sinh viên thực hiện: Nguyễn Khắc Long

---

# 2. Mục tiêu bài thực hành

- Làm quen với công cụ Postman
- Thực hiện kiểm thử API
- Gửi các HTTP Request
- Kiểm tra response trả về
- Kiểm tra status code
- Viết test script cơ bản
- Export collection từ Postman

---

# 3. Giới thiệu về Postman

Postman là công cụ hỗ trợ kiểm thử API phổ biến hiện nay.

Postman giúp:
- gửi request tới server
- kiểm tra dữ liệu trả về
- kiểm tra status code
- tự động hóa kiểm thử API
- quản lý collection request

Các phương thức HTTP thường dùng:
- GET
- POST
- PUT
- DELETE

---

# 4. API sử dụng trong bài

Website API:

https://jsonplaceholder.typicode.com

Đây là API miễn phí thường được sử dụng để học và kiểm thử API.

---

# 5. Thực hiện GET Request

## 5.1 Mục đích

Lấy dữ liệu bài viết từ server.

---

## 5.2 Request

### Method

GET

### URL

https://jsonplaceholder.typicode.com/posts/1

---

## 5.3 Kết quả trả về

```json
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
  "body": "quia et suscipit suscipit recusandae consequuntur expedita et cum reprehenderit molestiae ut ut quas totam nostrum rerum est autem sunt rem eveniet architecto"
}
````

---

## 5.4 Status Code

200 OK

Ý nghĩa:

* Request gửi thành công
* Server trả dữ liệu đúng

---

## 5.5 Hình ảnh minh họa

![GET REQUEST](get.png)

---

# 6. Thực hiện POST Request

## 6.1 Mục đích

Gửi dữ liệu mới lên server.

---

## 6.2 Request

### Method

POST

### URL

[https://jsonplaceholder.typicode.com/posts](https://jsonplaceholder.typicode.com/posts)

---

## 6.3 Body JSON

```json
{
  "title": "test",
  "body": "hello",
  "userId": 1
}
```

---

## 6.4 Kết quả trả về

```json
{
  "title": "test",
  "body": "hello",
  "userId": 1,
  "id": 101
}
```

---

## 6.5 Status Code

201 Created

Ý nghĩa:

* Dữ liệu được tạo thành công trên server

---

## 6.6 Hình ảnh minh họa

![POST REQUEST](post.png)

---

# 7. Thực hiện PUT Request

## 7.1 Mục đích

Cập nhật dữ liệu trên server.

---

## 7.2 Request

### Method

PUT

### URL

[https://jsonplaceholder.typicode.com/posts/1](https://jsonplaceholder.typicode.com/posts/1)

---

## 7.3 Body JSON

```json
{
  "id": 1,
  "title": "updated title",
  "body": "updated body",
  "userId": 1
}
```

---

## 7.4 Kết quả trả về

```json
{
  "id": 1,
  "title": "updated title",
  "body": "updated body",
  "userId": 1
}
```

---

## 7.5 Status Code

200 OK

Ý nghĩa:

* Cập nhật dữ liệu thành công

---

## 7.6 Hình ảnh minh họa

![PUT REQUEST](put.png)

---

# 8. Thực hiện DELETE Request

## 8.1 Mục đích

Xóa dữ liệu trên server.

---

## 8.2 Request

### Method

DELETE

### URL

[https://jsonplaceholder.typicode.com/posts/1](https://jsonplaceholder.typicode.com/posts/1)

---

## 8.3 Kết quả trả về

```json
{}
```

---

## 8.4 Status Code

200 OK

Ý nghĩa:

* Xóa dữ liệu thành công

---

## 8.5 Hình ảnh minh họa

![DELETE REQUEST](delete.png)

---

# 9. Test Script trong Postman

## 9.1 Mục đích

Sử dụng Test Script để tự động kiểm tra:

* status code
* response time
* kiểu dữ liệu JSON

---

## 9.2 Script sử dụng

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response time is less than 1000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(1000);
});

pm.test("Response must be JSON", function () {
    pm.response.to.be.json;
});
```

---

## 9.3 Kết quả

Tất cả test đều PASS.

---

## 9.4 Hình ảnh minh họa

![TEST SCRIPT](test-script.png)

---

# 10. Export Collection

Đã export collection từ Postman dưới dạng file:

postman_collection.json

File này chứa toàn bộ request:

* GET
* POST
* PUT
* DELETE

---

# 11. Nhận xét

Qua bài thực hành:

* hiểu cách hoạt động của API
* biết sử dụng Postman
* biết gửi request bằng nhiều phương thức HTTP
* biết kiểm tra response
* biết kiểm tra status code
* biết viết test script cơ bản
* biết export collection

---

# 12. Kết luận

Bài thực hành giúp làm quen với công cụ Postman và quy trình kiểm thử API cơ bản.

Postman là công cụ hữu ích trong quá trình phát triển và kiểm thử phần mềm.

---

# 13. Video tham khảo

[https://www.youtube.com/watch?v=MFxk5BZulVU](https://www.youtube.com/watch?v=MFxk5BZulVU)

```
