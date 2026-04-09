## F: GỠ LỖI

---

### 1. KIỂM TRA NHANH KHI docker compose up -d có lỗi

`docker compose ps`

- Lệnh này giúp xác định 

1. container nào đang Up

2. container nào Restarting

3. container nào Exited

<img width="1098" height="175" alt="{660FCF48-7865-49A8-A95A-C0D20CA013ED}" src="https://github.com/user-attachments/assets/f41e7368-8dda-4fae-bbc1-568f2528306b" /></p>

--> Nếu có container lỗi, xem log ngay: 

`docker logs mynginx`

`docker logs myapi`

`docker logs mynodered`

- Cách phân tích nhanh

1. **mynginx Restarting** → thường lỗi ở nginx.conf

2. **myapi Exited** → thường lỗi ở app.py, requirements.txt, Dockerfile
   
3. **mynodered Restarting** → thường lỗi settings.js hoặc quyền thư mục nodered

### 2. THÊM HEALTHCHECK CHO myapi

- Mở file: docker-compose.yml

`nano ~/myapp/docker-compose.yml`

- Sửa thành:

<img width="1101" height="628" alt="{7EC3A43C-9E2D-4EAF-82E2-4AEB124E0F4A}" src="https://github.com/user-attachments/assets/979b5185-506e-47bd-9f17-60489f128159" /></p>

**Lưu ý**: Để healthcheck này chạy được, trong image myapi phải có curl. Với python:3.9-slim, nhiều khi chưa có sẵn. Nếu healthcheck báo lỗi dù app vẫn chạy, hãy sửa Dockerfile để cài curl.

- Mở Dockerfile: `nano ~/myapp/myapi/Dockerfile`

- Sửa thành

<img width="1108" height="622" alt="{9D3FDB47-0054-4054-B7C4-520CC9122AB2}" src="https://github.com/user-attachments/assets/a05f6e32-d971-4360-ba21-3734bc5da30c" /></p>

- Sau đó build lại: `docker compose up -d --build`

<img width="1102" height="631" alt="{D71E75C4-48BE-41D9-AF1A-4EAABDB026BB}" src="https://github.com/user-attachments/assets/4947b2e3-ca1e-4e65-ab29-ecac52a1b65e" /></p>

### 3. GIỚI HẠN RAM CHO 1 SERVICE

- Mở file: docker-compose.yml `nano ~/myapp/docker-compose.yml`

- Thêm

<img width="1033" height="591" alt="{1D63A709-35A3-4C78-9DDD-A584FB25801A}" src="https://github.com/user-attachments/assets/0ca4c91f-720b-4772-934d-6513818bf2a5" /></p>

### 4. DÙNG docker compose stats

- Dùng docker compose stats để quan sát lượng RAM sử dụng bởi mỗi service

`docker compose stats`

<img width="1116" height="639" alt="{5AB795CF-ABDC-4688-88F3-5EF4DEA80D2F}" src="https://github.com/user-attachments/assets/25592471-4814-4eaf-a725-75adc67d8455" /></p>


## KẾT LUẬN:

- Ở phần F, em sử dụng docker compose ps để kiểm tra nhanh trạng thái các container, dùng docker logs để phân tích lỗi khi container bị restart hoặc exited. Sau đó em bổ sung healthcheck cho service myapi để kiểm tra API nội bộ ở cổng 9630, thêm giới hạn RAM 512MB để tránh service chiếm quá nhiều bộ nhớ, và dùng docker compose stats để quan sát mức sử dụng tài nguyên của từng service.


