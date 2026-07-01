# BÀI TẬP 1
## Phương án lựa chọn: 
**Phương án B (Antigravity Workspace + Index toàn bộ Guai-api)**


## Phương án B là lựa chọn tối ưu nhất

### Lý do 1: AI có đầy đủ ngữ cảnh (Full Project Context)

Đặc tả Checkout Flow không tồn tại trong một file duy nhất mà phân tán ở nhiều lớp:

* Controller
* Service
* Repository
* Entity
* DTO
* Security Filter
* JWT Authentication
* Exception Handler
* Config

Antigravity sau khi **index toàn bộ project** sẽ xây dựng được mối liên hệ giữa các thành phần trên thay vì chỉ nhìn từng file riêng lẻ.

AI có thể lần theo toàn bộ call chain:

```text
HTTP Request
      │
      ▼
JWT Filter
      │
      ▼
CheckoutController
      │
      ▼
CheckoutService
      │
      ▼
PaymentService
      │
      ▼
InventoryService
      │
      ▼
Repository
      │
      ▼
Database
```

Điều này cực kỳ quan trọng đối với việc viết tài liệu SRS.

---

## Lý do 2: Phân tích theo luồng nghiệp vụ thay vì theo từng file

Prompt:

> Act as a System Analyst...

không yêu cầu AI giải thích code.

Mà yêu cầu AI:

* đọc toàn bộ luồng
* hiểu nghiệp vụ
* chuyển đổi thành tài liệu SRS

Đây chính là năng lực mạnh nhất của Antigravity:

> Code Understanding → Business Understanding → Documentation

---

## Lý do 3: Không bị giới hạn Context Window bởi từng file

Sau khi index project:

AI biết được

* class nào gọi class nào
* method nào được invoke
* dependency injection
* interface implementation
* inheritance
* annotation
* Spring Bean
* transaction flow

Do đó AI có thể nối toàn bộ business flow chính xác.


## Lý do 4: Tự động truy vết Dependency

Ví dụ
CheckoutController

↓

CheckoutService

↓

PaymentService

↓

OrderRepository

↓

InventoryRepository

↓

JWT Filter

↓

SecurityConfig

Antigravity có khả năng tự truy vết dependency này.

Github Copilot Chat gần như không làm được nếu người dùng không mở từng file.

---

## Lý do 5: Phù hợp đúng mục tiêu Session 10

Session 10 hướng tới:

* AI hiểu project lớn
* AI đọc nhiều file
* AI phân tích kiến trúc
* AI tạo tài liệu

Đó chính là workflow của Antigravity Workspace.

---

## Lý do 6: Sinh tài liệu SRS có tính nhất quán

AI có thể tạo đầy đủ:

* Use Case
* Actor
* Preconditions
* Trigger
* Main Flow
* Alternative Flow
* Exception Flow
* Post-condition

vì AI nhìn được toàn bộ nghiệp vụ.

---

# Loại trừ Phương án A

## Phương án A

Mở từng file trong VSCode + Github Copilot Chat

---

## Ưu điểm

* Nhanh
* Không cần index project
* Phù hợp khi debug một hàm nhỏ

---

## Nhược điểm

### 1. Mất ngữ cảnh giữa các file (Context Loss)

Copilot chỉ nhìn:

```java
CheckoutService.java
```

Nó không tự biết:

```text
Controller gọi gì?

↓

JWT Filter xử lý gì?

↓

Repository lưu ở đâu?

↓

Transaction rollback khi nào?
```

Người dùng phải tự ghép lại.

---

### 2. Không hiểu business flow

Copilot chủ yếu:

> Explain this code.

Nó giải thích:

* if
* else
* for
* repository.save()

nhưng không tự chuyển thành:

> Business Requirement

---

### 3. Người phân tích phải tổng hợp thủ công

Quy trình sẽ là:

20 file

↓

20 lần hỏi

↓

20 câu trả lời

↓

Tự đọc

↓

Tự ghép

↓

Viết SRS

Khối lượng công việc rất lớn.

---

### 4. Dễ bỏ sót nghiệp vụ

Ví dụ:

```text
CheckoutService

↓

PaymentService

↓

PromotionService

↓

CouponService
```

Nếu quên mở PromotionService

AI sẽ không biết.

Tài liệu SRS sẽ thiếu logic giảm giá.

---

# Loại trừ Phương án C

## Phương án C

Copy 5 file

↓

Dán vào ChatGPT/Gemini

↓

Viết SRS

---

## Ưu điểm

* Nhanh
* Không cần cài công cụ
* AI viết tài liệu rất tốt

---

## Nhược điểm

### 1. Context Window bị giới hạn

Project thực tế có thể:

* 100 file
* 300 file
* 1000 file

Không thể copy toàn bộ.

AI chỉ nhìn:

5 file.

---

### 2. Thiếu Dependency

Ví dụ:

```text
CheckoutService
```

gọi

```text
InventoryService
```

nhưng người dùng không copy file đó.

AI sẽ:

* đoán
* suy luận
* hoặc bỏ qua

Tài liệu không đầy đủ.

---

### 3. Rất dễ thiếu Security Flow

Ví dụ:

JWT Filter

↓

Authentication

↓

Authorization

↓

Role Check

↓

Permission

Nếu không copy SecurityConfig

AI sẽ không biết:

* request cần login
* request cần token
* request cần role

Pre-condition của Use Case sẽ sai.

---

### 4. Copy thủ công dễ sai

Người dùng phải tự quyết định:

File nào liên quan?

Nếu thiếu chỉ một file:

```text
ExceptionHandler
```

thì AI không biết:

* lỗi nào trả về
* HTTP Status
* Exception Flow

---

### 5. Không mở rộng được

Nếu hôm sau:

Checkout

↓

Order

↓

Shipment

↓

Invoice

lại phải copy lại toàn bộ.

Không phù hợp với dự án lớn.

---

# So sánh ba phương án

| Tiêu chí                     | Phương án A | Phương án B ⭐ | Phương án C                 |
| ---------------------------- | ----------- | ------------- | --------------------------- |
| Hiểu toàn bộ project         | ❌           | ✅             | ❌                           |
| Theo dõi call chain          | ❌           | ✅             | ⚠️ Phụ thuộc file được copy |
| Hiểu business flow           | ⚠️          | ✅             | ⚠️                          |
| Tạo tài liệu SRS hoàn chỉnh  | ⚠️          | ✅             | ⚠️                          |
| Nguy cơ Context Loss         | Cao         | Thấp          | Cao                         |
| Phù hợp dự án lớn            | ❌           | ✅             | ❌                           |
| Khả năng tái sử dụng         | Thấp        | Cao           | Thấp                        |
| Tự động phân tích dependency | ❌           | ✅             | ❌                           |

---

# Kết luận

**Lựa chọn tối ưu: Phương án B – Khởi tạo Workspace trong Antigravity và index toàn bộ dự án Guai-api.**

### Lý do lựa chọn

* AI có **toàn bộ ngữ cảnh của dự án**, giảm tối đa hiện tượng **context loss**.
* Có khả năng **truy vết xuyên suốt** từ API → Security Filter → Controller → Service → Repository → Database.
* Hiểu **logic nghiệp vụ** thay vì chỉ giải thích từng đoạn mã nguồn.
* Tự động phân tích **dependency**, quan hệ giữa các lớp và luồng xử lý.
* Có thể chuyển trực tiếp từ mã nguồn sang **tài liệu SRS** (Use Case, Preconditions, Main Flow, Exceptions, Postconditions) với độ đầy đủ và nhất quán cao.
* Phù hợp với các dự án có quy mô lớn, nhiều module và nhiều lập trình viên cùng phát triển.

### Lý do loại trừ

* **Phương án A (VSCode + GitHub Copilot Chat):** Chỉ phân tích từng file riêng lẻ, không duy trì được ngữ cảnh toàn dự án, người phân tích phải tự tổng hợp thủ công và rất dễ bỏ sót nghiệp vụ.
* **Phương án C (Copy code vào ChatGPT/Gemini):** Bị giới hạn bởi lượng mã nguồn có thể đưa vào, phụ thuộc vào việc chọn đúng các file liên quan, dễ thiếu luồng bảo mật, xử lý ngoại lệ hoặc các dependency quan trọng, dẫn đến tài liệu SRS không đầy đủ.

**Kết luận cuối cùng:** Đối với nhiệm vụ tài liệu hóa logic nghiệp vụ từ một dự án Java/Spring Boot có quy mô lớn, **Antigravity Workspace (Phương án B)** là giải pháp tối ưu vì tận dụng được khả năng lập chỉ mục toàn bộ mã nguồn, bảo toàn ngữ cảnh và phân tích xuyên suốt luồng nghiệp vụ để tạo ra tài liệu SRS có chất lượng cao và đáng tin cậy.
