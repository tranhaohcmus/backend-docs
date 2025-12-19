# 🎯 BACKEND LEARNING CHECKLIST - LEVEL 1, 2, 3

---

## 📘 LEVEL 1 – BEGINNER

### 1️⃣ MỤC TIÊU HỌC (Outcome)

Sau khi hoàn thành Level 1, bạn phải làm được:
- Viết được REST API đơn giản với Express + TypeScript
- Kết nối và thao tác database (PostgreSQL/MySQL) với SQL thuần
- Hiểu flow của một request từ client → server → database → response
- Debug được lỗi cơ bản và đọc hiểu error stack trace
- Deploy được app NodeJS lên server đơn giản

---

### 2️⃣ CHECKLIST KIẾN THỨC

#### **A. Nền tảng JavaScript/TypeScript**

- [ ] Hiểu rõ async/await, Promise, callback hell
- [ ] Biết cách xử lý lỗi với try-catch trong async function
- [ ] Nắm được `this` binding trong JS (arrow function vs regular function)
- [ ] Hiểu các Array methods: map, filter, reduce, find, some, every
- [ ] Biết destructuring, spread operator, rest parameters
- [ ] TypeScript: Định nghĩa được interface, type, enum
- [ ] TypeScript: Sử dụng được generic cơ bản `T`, `Promise<T>`
- [ ] TypeScript: Hiểu khi nào dùng `unknown` vs `any`
- [ ] Biết cách import/export module (CommonJS vs ES6)

#### **B. HTTP & Web Fundamentals**

- [ ] Hiểu HTTP methods: GET, POST, PUT, PATCH, DELETE
- [ ] Biết các status code phổ biến: 200, 201, 400, 401, 403, 404, 500
- [ ] Hiểu request gồm: headers, body, query params, path params
- [ ] Hiểu response gồm: status code, headers, body
- [ ] Biết Content-Type: application/json, application/x-www-form-urlencoded, multipart/form-data
- [ ] Hiểu CORS là gì và tại sao cần thiết
- [ ] Biết cách đọc HTTP request trong DevTools/Postman

#### **C. NodeJS & Express**

- [ ] Cài đặt và chạy được NodeJS project với npm/yarn
- [ ] Khởi tạo Express server với `app.listen()`
- [ ] Định nghĩa được route: `app.get()`, `app.post()`, `app.put()`, `app.delete()`
- [ ] Đọc được request params: `req.params`, `req.query`, `req.body`
- [ ] Trả về JSON response với `res.json()`, `res.status()`
- [ ] Sử dụng middleware: `express.json()`, `express.urlencoded()`
- [ ] Tổ chức code: tách route ra file riêng với `express.Router()`
- [ ] Xử lý lỗi cơ bản với middleware error handler
- [ ] Đọc environment variables với `process.env` hoặc `dotenv`

#### **D. Database & SQL Cơ Bản**

- [ ] Cài đặt và chạy được PostgreSQL hoặc MySQL local
- [ ] Kết nối database từ NodeJS với library (pg, mysql2)
- [ ] Viết được câu query cơ bản: SELECT, INSERT, UPDATE, DELETE
- [ ] Sử dụng WHERE, AND, OR, LIKE, IN
- [ ] Sử dụng ORDER BY, LIMIT, OFFSET
- [ ] Hiểu JOIN: INNER JOIN, LEFT JOIN
- [ ] Biết primary key, foreign key là gì
- [ ] Hiểu khái niệm normalization cơ bản (1NF, 2NF, 3NF)
- [ ] Chạy được raw SQL query từ NodeJS
- [ ] Biết cách xem execution plan cơ bản (EXPLAIN)

---

### 3️⃣ BÀI TẬP / MINI PROJECT BẮT BUỘC

#### **Project 1: Task Management API**

**Yêu cầu:**
- Tạo REST API quản lý task (todo list)
- Endpoints:
  - `POST /tasks` - Tạo task mới
  - `GET /tasks` - Lấy danh sách tasks (có filter theo status)
  - `GET /tasks/:id` - Lấy chi tiết 1 task
  - `PUT /tasks/:id` - Cập nhật task
  - `DELETE /tasks/:id` - Xóa task
- Database: 1 bảng `tasks` với columns: id, title, description, status, created_at, updated_at
- Sử dụng raw SQL (không dùng ORM)
- TypeScript + Express

**Deliverable:**
- Source code có thể chạy được
- README với hướng dẫn setup
- Postman collection để test API

---

#### **Project 2: Simple Blog API**

**Yêu cầu:**
- API quản lý posts và comments
- Endpoints:
  - `POST /posts` - Tạo bài viết
  - `GET /posts` - Lấy danh sách posts (có pagination)
  - `GET /posts/:id` - Lấy chi tiết post kèm comments
  - `POST /posts/:id/comments` - Thêm comment vào post
- Database: 2 bảng `posts` và `comments` (có foreign key)
- Implement pagination: `?page=1&limit=10`
- Xử lý lỗi khi post không tồn tại (404)

**Deliverable:**
- API hoạt động đúng với các edge cases
- SQL schema file để tạo database

---

### 4️⃣ TIÊU CHÍ TỰ ĐÁNH GIÁ

**Tự hỏi bản thân:**
1. ❓ Tôi có thể giải thích được flow của 1 API request từ đầu đến cuối không?
2. ❓ Khi gặp lỗi 500, tôi biết cách debug từ đâu? (log, stack trace)
3. ❓ Tôi có thể viết SQL query để lấy data từ 2 bảng có quan hệ không?
4. ❓ Tôi hiểu được params, query, body khác nhau như thế nào không?
5. ❓ Tôi có thể tự setup 1 project NodeJS + Express + DB từ đầu không?

**Dấu hiệu đã đủ level:**
- ✅ Code 2 mini project trên mà không cần search Google liên tục
- ✅ Đọc error message và biết ngay vấn đề ở đâu (syntax, logic, connection)
- ✅ Tự tin giải thích code cho người khác nghe
- ✅ Không còn nhầm lẫn giữa async/await và callback

---

### 5️⃣ THỜI GIAN HỌC KHUYẾN NGHỊ

- **Thời lượng:** 3-4 tuần
- **Cường độ:** 10-15 giờ/tuần
- **Phân bổ:**
  - Tuần 1-2: Học lý thuyết + code examples nhỏ
  - Tuần 3: Làm Project 1
  - Tuần 4: Làm Project 2 + review lại kiến thức

---

---

## 📗 LEVEL 2 – JUNIOR

### 1️⃣ MỤC TIÊU HỌC (Outcome)

Sau khi hoàn thành Level 2, bạn phải làm được:
- Tổ chức code theo kiến trúc 3 layer: Controller → Service → Repository
- Validate input đúng cách và xử lý lỗi có structure
- Implement authentication với JWT
- Thiết kế database schema đúng chuẩn với index, transaction
- Viết migration để quản lý database schema changes
- Hiểu và áp dụng security practices cơ bản

---

### 2️⃣ CHECKLIST KIẾN THỨC

#### **A. Kiến trúc Code (Layered Architecture)**

- [ ] Hiểu vai trò của từng layer: Controller, Service, Repository (Data Access)
- [ ] Controller: Chỉ nhận request, validate, gọi service, trả response
- [ ] Service: Chứa business logic, orchestrate các operations
- [ ] Repository: Chỉ làm việc với database, không có business logic
- [ ] Biết cách inject dependency giữa các layer
- [ ] Tổ chức folder structure rõ ràng: `/controllers`, `/services`, `/repositories`
- [ ] Hiểu Single Responsibility Principle trong từng layer
- [ ] Biết khi nào cần tách logic ra service riêng

#### **B. Validation & Error Handling**

- [ ] Sử dụng validation library (Joi, Zod, class-validator)
- [ ] Validate ở controller layer trước khi gọi service
- [ ] Định nghĩa custom error classes: `BadRequestError`, `NotFoundError`, `UnauthorizedError`
- [ ] Implement global error handler middleware
- [ ] Trả về error response có structure chuẩn: `{ message, code, details }`
- [ ] Phân biệt operational error vs programmer error
- [ ] Log error đúng cách (không expose sensitive info cho client)
- [ ] Validate data types, required fields, string length, email format, số điện thoại
- [ ] Handle database constraint errors (unique, foreign key) và convert thành user-friendly message

#### **C. Authentication & Security Cơ Bản**

- [ ] Hiểu flow authentication: login → verify credentials → generate token → return token
- [ ] Implement JWT: sign, verify, decode
- [ ] Hash password với bcrypt (không lưu plain text)
- [ ] Tạo middleware `authenticate` để protect routes
- [ ] Lưu token ở đâu: header `Authorization: Bearer <token>`
- [ ] Handle token expired, invalid token
- [ ] Implement refresh token (optional nhưng nên biết)
- [ ] Hiểu HTTP-only cookie vs localStorage để lưu token
- [ ] Implement rate limiting cơ bản (express-rate-limit)
- [ ] Validate CORS configuration đúng (không dùng `*` trên production)
- [ ] Prevent SQL injection bằng parameterized query
- [ ] Sanitize user input (XSS prevention cơ bản)

#### **D. Database Nâng Cao**

- [ ] **Index:** Hiểu khi nào cần index (WHERE, JOIN, ORDER BY columns)
- [ ] **Index:** Biết trade-off của index (speed up read, slow down write)
- [ ] **Index:** Tạo được index trên 1 hoặc nhiều columns
- [ ] **Transaction:** Hiểu ACID properties
- [ ] **Transaction:** Sử dụng BEGIN, COMMIT, ROLLBACK
- [ ] **Transaction:** Implement transaction trong NodeJS (pg.transaction, connection.beginTransaction)
- [ ] **Transaction:** Biết khi nào cần transaction (multiple related operations)
- [ ] **Migration:** Sử dụng migration tool (Knex.js, TypeORM migrations, Sequelize migrations)
- [ ] **Migration:** Viết migration để tạo/sửa/xóa table, column
- [ ] **Migration:** Version control cho database schema
- [ ] **Query Optimization:** Đọc EXPLAIN output cơ bản
- [ ] **Query Optimization:** Tránh N+1 query problem
- [ ] **Relationship:** Implement one-to-many, many-to-many với junction table

---

### 3️⃣ BÀI TẬP / MINI PROJECT BẮT BUỘC

#### **Project 3: E-commerce API (Core)**

**Yêu cầu:**
- Hệ thống quản lý sản phẩm, đơn hàng, users
- **Kiến trúc:** Phải tách rõ Controller → Service → Repository
- **Authentication:**
  - Register: hash password
  - Login: verify password → return JWT
  - Protected routes: Get user profile, Create order
- **Entities:**
  - Users: id, email, password_hash, role, created_at
  - Products: id, name, price, stock, created_at
  - Orders: id, user_id, total_amount, status, created_at
  - Order_Items: id, order_id, product_id, quantity, price
- **Endpoints:**
  - `POST /auth/register`
  - `POST /auth/login`
  - `GET /products` (public)
  - `GET /products/:id` (public)
  - `POST /orders` (protected) - Tạo đơn hàng, trừ stock
  - `GET /orders/my` (protected) - Lấy đơn hàng của user
- **Validation:**
  - Email phải đúng format
  - Password >= 8 ký tự
  - Stock >= 0
  - Quantity > 0
- **Transaction:**
  - Khi tạo order: phải insert vào `orders`, `order_items` và update `products.stock` trong 1 transaction
- **Migration:**
  - Viết migration để tạo tất cả bảng
  - Viết seed data (fake products)

**Deliverable:**
- Source code có kiến trúc rõ ràng
- Migration files
- Postman collection có flow: register → login → create order
- README giải thích kiến trúc

---

#### **Project 4: Social Media API (Auth + Relationships)**

**Yêu cầu:**
- API cho mạng xã hội đơn giản: posts, comments, likes
- **Authentication & Authorization:**
  - User chỉ sửa/xóa được post của mình
  - Implement middleware `authorize` để check ownership
- **Entities:**
  - Users: id, username, email, password_hash, bio, avatar_url
  - Posts: id, user_id, content, created_at
  - Comments: id, post_id, user_id, content, created_at
  - Likes: id, post_id, user_id (unique constraint)
- **Endpoints:**
  - `POST /posts` (protected)
  - `GET /posts` (public) - Kèm số lượng likes và comments
  - `PUT /posts/:id` (protected, owner only)
  - `DELETE /posts/:id` (protected, owner only)
  - `POST /posts/:id/like` (protected) - Toggle like
  - `POST /posts/:id/comments` (protected)
- **Error Handling:**
  - 404 nếu post không tồn tại
  - 403 nếu user không phải owner
  - 400 nếu validation fail
- **Database:**
  - Index trên `posts.user_id`, `comments.post_id`
  - Unique constraint trên `likes(post_id, user_id)`
- **Query Optimization:**
  - Lấy posts kèm like count, comment count trong 1 query (JOIN + GROUP BY)

**Deliverable:**
- Full API với authentication & authorization
- Error handling chuẩn
- Query optimization cho list posts

---

### 4️⃣ TIÊU CHÍ TỰ ĐÁNH GIÁ

**Tự hỏi bản thân:**
1. ❓ Tôi có thể giải thích được tại sao cần tách Controller/Service/Repository không?
2. ❓ Khi user gửi invalid data, API của tôi trả về error message rõ ràng không?
3. ❓ Tôi có thể implement authentication flow từ đầu mà không copy-paste code không?
4. ❓ Tôi biết khi nào cần dùng transaction và khi nào không cần không?
5. ❓ Tôi có thể tự viết migration khi thêm column mới vào bảng không?
6. ❓ Tôi có check authorization (user chỉ sửa data của mình) trong code không?

**Dấu hiệu đã đủ level:**
- ✅ Code có structure rõ ràng, người khác đọc dễ hiểu
- ✅ Không còn lưu password dạng plain text
- ✅ Biết cách debug JWT issues (expired, invalid signature)
- ✅ Tự tin xử lý transaction với nhiều bảng
- ✅ Error response nhất quán và có ý nghĩa
- ✅ Đọc hiểu EXPLAIN output và biết query có dùng index không

---

### 5️⃣ THỜI GIAN HỌC KHUYẾN NGHỊ

- **Thời lượng:** 4-5 tuần
- **Cường độ:** 12-18 giờ/tuần
- **Phân bổ:**
  - Tuần 1: Layered architecture + refactor project cũ
  - Tuần 2: Validation, Error handling, Authentication
  - Tuần 3: Database advanced (index, transaction, migration)
  - Tuần 4-5: Làm 2 mini projects

---

---

## 📙 LEVEL 3 – MID

### 1️⃣ MỤC TIÊU HỌC (Outcome)

Sau khi hoàn thành Level 3, bạn phải làm được:
- Thiết kế và implement business logic phức tạp (payment flow, booking system, order workflow)
- Optimize performance với caching strategies (Redis)
- Thiết kế system architecture cho application có traffic trung bình
- Xử lý async operations: queue, background jobs, scheduled tasks
- Hiểu trade-offs khi design system (consistency vs availability, normalization vs denormalization)
- Debug performance issues (slow queries, memory leaks)

---

### 2️⃣ CHECKLIST KIẾN THỨC

#### **A. Business Logic & Nghiệp Vụ**

- [ ] **State Machine:** Implement order/booking status transitions (pending → processing → completed)
- [ ] **Validation Rules:** Business validation khác với format validation (số dư >= số tiền giao dịch)
- [ ] **Idempotency:** Đảm bảo API call nhiều lần không tạo duplicate (payment, booking)
- [ ] **Soft Delete:** Implement soft delete với `deleted_at` column
- [ ] **Audit Log:** Ghi lại lịch sử thay đổi (ai làm gì, khi nào)
- [ ] **Domain Events:** Trigger actions sau khi business event xảy ra (order created → send email)
- [ ] **Concurrency Control:** Xử lý race condition (2 users book cùng 1 slot)
- [ ] **Optimistic Locking:** Dùng version field để detect conflicts
- [ ] **Pessimistic Locking:** Dùng `SELECT ... FOR UPDATE`
- [ ] **Saga Pattern (cơ bản):** Xử lý distributed transaction (ví dụ: trừ tiền → tạo order → update stock)

#### **B. Performance & Caching**

- [ ] **Redis Basics:** Connect, SET, GET, EXPIRE, DEL
- [ ] **Cache Strategy:** Cache-aside (lazy loading) pattern
- [ ] **Cache Invalidation:** Khi nào cần clear cache
- [ ] **Cache Key Design:** Đặt tên key có cấu trúc `entity:id`, `user:123:profile`
- [ ] **TTL (Time-to-Live):** Set expire time hợp lý cho từng loại data
- [ ] **Cache Stampede:** Hiểu vấn đề và cách giải quyết (lock, stale-while-revalidate)
- [ ] **Database Query Optimization:**
  - Dùng index đúng chỗ
  - Tránh SELECT * (chỉ lấy columns cần thiết)
  - Batch queries thay vì N+1
  - Use EXISTS thay vì COUNT khi chỉ cần check existence
- [ ] **Pagination:** Implement cursor-based pagination cho large dataset
- [ ] **Connection Pooling:** Config connection pool size cho database
- [ ] **Profiling:** Dùng tool để measure response time (NewRelic, DataDog, hoặc custom middleware)

#### **C. System Design Cơ Bản**

- [ ] **Scaling:** Hiểu horizontal vs vertical scaling
- [ ] **Load Balancer:** Biết vai trò (distribute traffic, health check)
- [ ] **Stateless Application:** Thiết kế app không lưu state trong memory (dùng Redis, DB)
- [ ] **Database Replication:** Hiểu primary-replica pattern (write vào primary, read từ replica)
- [ ] **CAP Theorem:** Hiểu trade-off giữa Consistency, Availability, Partition Tolerance
- [ ] **API Design:**
  - RESTful best practices
  - Versioning: `/v1/users` hoặc header `Accept-Version: v1`
  - Rate limiting strategy
  - Pagination, filtering, sorting cho list endpoints
- [ ] **Message Queue (cơ bản):** Hiểu khi nào cần queue (decouple, async processing)
- [ ] **Circuit Breaker (concept):** Hiểu pattern để handle downstream service failures

#### **D. Async / Queue / Background Jobs**

- [ ] **Message Queue:** Sử dụng Redis pub/sub hoặc BullMQ
- [ ] **Job Queue:** Implement job queue cho task chạy lâu (send email, export CSV, resize images)
- [ ] **Job Properties:**
  - Priority
  - Retry with exponential backoff
  - Timeout
  - Dead letter queue
- [ ] **Worker Process:** Tách worker ra process riêng (không block API server)
- [ ] **Scheduled Jobs:** Dùng cron job hoặc scheduler (node-cron, agenda)
- [ ] **Event-Driven Architecture:** Publish event khi có action → consumers lắng nghe và xử lý
- [ ] **Graceful Shutdown:** Xử lý SIGTERM để finish jobs trước khi shutdown
- [ ] **Job Monitoring:** Track job status (pending, processing, completed, failed)

---

### 3️⃣ BÀI TẬP / MINI PROJECT BẮT BUỘC

#### **Project 5: Booking System API**

**Yêu cầu:**
- Hệ thống đặt lịch (hotel, meeting room, appointment)
- **Business Logic:**
  - Check availability trước khi book
  - Prevent double booking (concurrency control)
  - Status flow: pending → confirmed → cancelled
  - Tự động cancel booking nếu không thanh toán sau 15 phút
- **Entities:**
  - Users
  - Rooms: id, name, capacity
  - Bookings: id, room_id, user_id, start_time, end_time, status, version
- **Endpoints:**
  - `GET /rooms/available?start_time=...&end_time=...`
  - `POST /bookings` - Tạo booking (check overlap, lock room)
  - `POST /bookings/:id/confirm`
  - `POST /bookings/:id/cancel`
  - `GET /bookings/my`
- **Performance:**
  - Cache danh sách rooms (TTL 5 phút)
  - Index trên `bookings(room_id, start_time, end_time)`
  - Dùng `SELECT ... FOR UPDATE` khi check availability
- **Background Job:**
  - Scheduled job chạy mỗi phút để auto-cancel unpaid bookings
- **Optimistic Locking:**
  - Dùng `version` column để detect conflict khi update booking

**Deliverable:**
- Full API với concurrency control
- Background job cho auto-cancel
- Test case cho race condition (2 users book cùng lúc)

---

#### **Project 6: Payment & Order System**

**Yêu cầu:**
- API xử lý payment flow cho e-commerce
- **Business Logic:**
  - Order status: draft → pending_payment → paid → processing → shipped → completed
  - Payment status: pending → processing → success/failed
  - Inventory management: lock stock khi create order, release khi cancel
  - Idempotent payment endpoint (dùng idempotency key)
- **Entities:**
  - Orders: id, user_id, total_amount, status, version
  - Order_Items: id, order_id, product_id, quantity, price
  - Products: id, name, price, stock
  - Payments: id, order_id, amount, status, payment_method, idempotency_key
- **Endpoints:**
  - `POST /orders` - Tạo order (lock stock)
  - `POST /orders/:id/pay` - Xử lý payment (requires idempotency_key header)
  - `POST /orders/:id/cancel` - Hủy order (release stock)
  - `GET /orders/:id`
- **Transaction & Saga:**
  - Create order: BEGIN → insert order → insert order_items → update product stock → COMMIT
  - Payment success: update order status → update payment status → send email (queue)
  - Payment failed: rollback hoặc compensate
- **Queue:**
  - Send email confirmation (async)
  - Generate invoice PDF (async)
  - Update analytics (async)
- **Cache:**
  - Cache product details (TTL 10 phút)
  - Invalidate cache khi product updated

**Deliverable:**
- Complete payment flow với idempotency
- Queue implementation cho email
- Transaction handling đúng

---

#### **Project 7: Event-Driven Notification System**

**Yêu cầu:**
- System gửi notification qua nhiều channel (email, SMS, push)
- **Architecture:**
  - Event Publisher: Services publish events (user.registered, order.created)
  - Event Consumer: Notification service lắng nghe events
  - Message Queue: Redis pub/sub hoặc BullMQ
- **Events:**
  - `user.registered` → send welcome email
  - `order.created` → send order confirmation
  - `payment.success` → send receipt
- **Features:**
  - Retry failed notifications (3 attempts với exponential backoff)
  - Dead letter queue cho notifications failed nhiều lần
  - Store notification history trong database
  - Support template rendering (Handlebars, EJS)
- **Monitoring:**
  - Track notification status (sent, failed, pending)
  - Expose metrics endpoint: `/metrics` (số notification sent, failed, pending)

**Deliverable:**
- Event-driven architecture working
- Retry mechanism
- Monitoring dashboard (simple HTML page hiển thị metrics)

---

### 4️⃣ TIÊU CHÍ TỰ ĐÁNH GIÁ

**Tự hỏi bản thân:**
1. ❓ Tôi có thể thiết kế state machine cho business flow phức tạp không?
2. ❓ Khi API chậm, tôi biết cách identify bottleneck không? (slow query, N+1, no cache)
3. ❓ Tôi có thể implement idempotent API để tránh duplicate operations không?
4. ❓ Tôi hiểu khi nào nên dùng cache và khi nào không nên không?
5. ❓ Tôi có thể xử lý race condition với locking mechanism không?
6. ❓ Tôi biết cách tách long-running tasks ra background jobs không?
7. ❓ Tôi có thể giải thích trade-offs của các caching strategies không?

**Dấu hiệu đã đủ level:**
- ✅ Implement được payment flow end-to-end mà không bị duplicate charge
- ✅ Biết cách optimize query để giảm response time từ 2s xuống 200ms
- ✅ Tự tin thiết kế database schema cho business logic phức tạp
- ✅ Hiểu khi nào cần transaction, khi nào cần queue, khi nào cần cache
- ✅ Có thể vẽ system diagram cho một feature (boxes and arrows)
- ✅ Debug được memory leak hoặc connection pool exhausted

---

### 5️⃣ THỜI GIAN HỌC KHUYẾN NGHỊ

- **Thời lượng:** 6-8 tuần
- **Cường độ:** 15-20 giờ/tuần
- **Phân bổ:**
  - Tuần 1-2: Business logic patterns, state machine, concurrency control
  - Tuần 3: Caching strategies with Redis
  - Tuần 4: System design fundamentals + database optimization
  - Tuần 5-6: Queue, background jobs, event-driven
  - Tuần 7-8: Build 3 mini projects

---

# 🎯 BACKEND LEARNING CHECKLIST - LEVEL 4 & 5

---

## 📕 LEVEL 4 – SENIOR

### 1️⃣ MỤC TIÊU HỌC (Outcome)

Sau khi hoàn thành Level 4, bạn phải làm được:
- Thiết kế system architecture cho ứng dụng scale lớn (millions users)
- Implement security theo chuẩn OWASP, RBAC/ABAC
- Tối ưu database ở mức chuyên sâu (partitioning, sharding, replication)
- Setup observability stack hoàn chỉnh (logging, monitoring, tracing)
- Deploy application lên cloud với Docker, CI/CD pipeline
- Review code và mentor junior developers
- Make technical decisions với trade-offs analysis

---

### 2️⃣ CHECKLIST KIẾN THỨC

#### **A. System Design Nâng Cao**

- [ ] **Architecture Patterns:**
  - Microservices vs Monolith (khi nào dùng gì)
  - Event-driven architecture
  - CQRS (Command Query Responsibility Segregation)
  - Saga pattern cho distributed transactions
- [ ] **Scalability:**
  - Horizontal scaling strategies
  - Database sharding (range-based, hash-based)
  - Read replicas và write/read splitting
  - CDN cho static assets
- [ ] **Availability & Reliability:**
  - Design cho high availability (99.9%, 99.99%)
  - Redundancy và failover mechanisms
  - Circuit breaker implementation (Hystrix pattern)
  - Retry strategies: exponential backoff, jitter
  - Bulkhead pattern (resource isolation)
- [ ] **Data Consistency:**
  - Strong consistency vs eventual consistency
  - Distributed transactions (2PC, Saga)
  - Conflict resolution strategies
- [ ] **API Gateway Pattern:**
  - Rate limiting per user/IP
  - Request aggregation
  - Authentication/authorization at gateway
  - API versioning strategies
- [ ] **Service Communication:**
  - Synchronous (HTTP/REST, gRPC)
  - Asynchronous (message queues, event bus)
  - Trade-offs giữa sync vs async
- [ ] **Data Modeling:**
  - Denormalization for performance
  - Materialized views
  - Time-series data modeling
  - Multi-tenancy data isolation

#### **B. Security Nâng Cao**

- [ ] **OWASP Top 10:**
  - Injection attacks (SQL, NoSQL, Command)
  - Broken authentication
  - Sensitive data exposure
  - XML External Entities (XXE)
  - Broken access control
  - Security misconfiguration
  - XSS (Cross-Site Scripting)
  - Insecure deserialization
  - Using components with known vulnerabilities
  - Insufficient logging & monitoring
- [ ] **RBAC (Role-Based Access Control):**
  - Design role hierarchy
  - Permission matrix
  - Implement middleware cho permission check
- [ ] **ABAC (Attribute-Based Access Control):**
  - Policy-based authorization
  - Dynamic permission based on context
- [ ] **OAuth 2.0 & OpenID Connect:**
  - Authorization code flow
  - Implement OAuth provider hoặc integrate với provider (Google, GitHub)
  - PKCE for mobile apps
- [ ] **API Security:**
  - API key management
  - HMAC signature verification
  - Request signing
  - Prevent replay attacks (nonce, timestamp)
- [ ] **Encryption:**
  - Encrypt data at rest (database encryption)
  - Encrypt data in transit (TLS/SSL)
  - Key management (rotate keys, use KMS)
  - Hash vs Encryption (khi nào dùng gì)
- [ ] **Security Headers:**
  - Content-Security-Policy
  - X-Frame-Options
  - Strict-Transport-Security
  - X-Content-Type-Options
- [ ] **Input Sanitization:**
  - Validate & sanitize tất cả user input
  - Prevent command injection
  - File upload security (validate type, size, scan malware)
- [ ] **Secrets Management:**
  - Không hardcode secrets trong code
  - Use environment variables hoặc secret vault (HashiCorp Vault, AWS Secrets Manager)

#### **C. Database Chuyên Sâu**

- [ ] **Query Optimization:**
  - Analyze execution plan (EXPLAIN ANALYZE)
  - Index strategies: B-tree, Hash, GiST, GIN
  - Composite index optimization
  - Covering index
  - Partial index
- [ ] **Database Tuning:**
  - Connection pool sizing
  - Memory configuration (shared_buffers, work_mem)
  - Checkpoint tuning
  - Vacuum và maintenance
- [ ] **Partitioning:**
  - Range partitioning (by date)
  - List partitioning
  - Hash partitioning
  - Partition pruning
- [ ] **Sharding:**
  - Horizontal sharding strategies
  - Shard key selection
  - Cross-shard queries
  - Resharding strategies
- [ ] **Replication:**
  - Primary-replica setup
  - Streaming replication
  - Logical replication
  - Read scaling với replicas
  - Replication lag monitoring
- [ ] **Backup & Recovery:**
  - Full backup vs incremental backup
  - Point-in-time recovery (PITR)
  - Backup automation
  - Disaster recovery plan
- [ ] **Transaction Isolation Levels:**
  - Read Uncommitted
  - Read Committed
  - Repeatable Read
  - Serializable
  - Trade-offs của từng level
- [ ] **Database Migrations at Scale:**
  - Zero-downtime migrations
  - Online schema changes
  - Backward compatible changes

#### **D. Observability (Logging, Monitoring, Tracing)**

- [ ] **Logging:**
  - Structured logging (JSON format)
  - Log levels (DEBUG, INFO, WARN, ERROR, FATAL)
  - Correlation ID để trace requests
  - Log aggregation (ELK stack, Loki, CloudWatch)
  - Sensitive data masking trong logs
- [ ] **Monitoring:**
  - Metrics collection (Prometheus, StatsD)
  - Key metrics:
    - Request rate (requests/second)
    - Error rate (%)
    - Response time (p50, p95, p99)
    - Database connection pool usage
    - Memory usage, CPU usage
  - Alerting rules (Alertmanager, PagerDuty)
  - Dashboard creation (Grafana)
- [ ] **Distributed Tracing:**
  - OpenTelemetry implementation
  - Trace context propagation
  - Jaeger hoặc Zipkin setup
  - Trace sampling strategies
- [ ] **Health Checks:**
  - Liveness probe (app đang chạy không)
  - Readiness probe (app sẵn sàng nhận traffic không)
  - Dependency health checks (database, Redis, external APIs)
- [ ] **Error Tracking:**
  - Sentry, Rollbar integration
  - Error grouping và deduplication
  - Source map cho stack traces
- [ ] **Performance Profiling:**
  - CPU profiling
  - Memory profiling (heap dump analysis)
  - Flame graphs
  - Identify memory leaks

#### **E. Infrastructure (Docker, CI/CD, Cloud Basic)**

- [ ] **Docker:**
  - Viết Dockerfile optimized (multi-stage builds)
  - Docker Compose cho local development
  - Container orchestration concepts (Kubernetes basics)
  - Image security scanning
  - Layer caching optimization
- [ ] **CI/CD:**
  - Setup CI pipeline (GitHub Actions, GitLab CI, CircleCI)
  - Automated testing trong pipeline
  - Build Docker image
  - Deploy to staging/production
  - Rollback strategies
  - Blue-green deployment
  - Canary deployment
- [ ] **Cloud Basics (AWS/GCP/Azure):**
  - Compute: EC2, Cloud Run, App Service
  - Database: RDS, Cloud SQL, Aurora
  - Object Storage: S3, GCS, Blob Storage
  - Load Balancer
  - Auto Scaling
  - VPC và networking basics
  - IAM (Identity and Access Management)
- [ ] **Infrastructure as Code:**
  - Terraform basics
  - CloudFormation, ARM templates (tùy cloud provider)
  - Version control infrastructure
- [ ] **Environment Management:**
  - Dev, Staging, Production environments
  - Environment variables management
  - Feature flags (LaunchDarkly, Unleash)
- [ ] **Deployment Strategies:**
  - Rolling deployment
  - Blue-green deployment
  - Canary deployment
  - A/B testing infrastructure

---

### 3️⃣ BÀI TẬP / MINI PROJECT BẮT BUỘC

#### **Project 8: Microservices E-commerce Platform**

**Yêu cầu:**
- Tách monolith thành microservices
- **Services:**
  - User Service (auth, profile)
  - Product Service (catalog, inventory)
  - Order Service (order management)
  - Payment Service (payment processing)
  - Notification Service (email, SMS)
- **Architecture:**
  - API Gateway (rate limiting, routing, auth)
  - Message Queue (RabbitMQ, Kafka) cho inter-service communication
  - Service discovery (Consul) hoặc hardcode endpoints
- **Database:**
  - Mỗi service có database riêng
  - Event sourcing cho Order Service
- **Security:**
  - JWT authentication ở API Gateway
  - Service-to-service authentication với API keys
  - RBAC: Admin, Customer roles
  - Rate limiting: 100 req/min per user
- **Observability:**
  - Centralized logging với correlation ID
  - Distributed tracing (OpenTelemetry + Jaeger)
  - Metrics dashboard (Prometheus + Grafana)
- **Infrastructure:**
  - Docker Compose cho local development
  - Dockerfile cho từng service
  - CI/CD pipeline (GitHub Actions)
  - Deploy lên cloud (AWS ECS, GCP Cloud Run, hoặc Digital Ocean)

**Deliverable:**
- 5 microservices hoạt động độc lập
- API Gateway working
- Distributed tracing visualization
- CI/CD pipeline deploy được lên cloud
- Architecture diagram (draw.io, Excalidraw)

---

#### **Project 9: High-Performance Analytics API**

**Yêu cầu:**
- API phục vụ analytics dashboard (e-commerce, SaaS metrics)
- **Features:**
  - Real-time metrics (dashboard auto-refresh)
  - Historical data queries (last 30 days, 90 days)
  - Aggregation: revenue by date, top products, conversion rate
- **Database:**
  - Time-series data optimization
  - Table partitioning by date
  - Materialized views cho pre-computed aggregations
  - Read replica cho analytics queries
- **Caching:**
  - Redis cho real-time metrics (TTL 30s)
  - Cache pre-computed results (TTL 5 phút)
  - Cache warming strategy
- **Performance:**
  - Response time < 200ms cho dashboard APIs
  - Support 1000 concurrent users
  - Index optimization (covering index)
- **Endpoints:**
  - `GET /analytics/revenue?start_date=...&end_date=...&group_by=day`
  - `GET /analytics/top-products?period=30d`
  - `GET /analytics/conversion-rate?period=7d`
  - `GET /analytics/real-time` (SSE hoặc WebSocket)
- **Observability:**
  - Query performance monitoring
  - Cache hit rate tracking
  - Slow query alerting (>500ms)

**Deliverable:**
- High-performance API đáp ứng được yêu cầu
- Database schema với partitioning
- Cache implementation
- Performance benchmark report (Apache Bench, k6)

---

#### **Project 10: Multi-Tenant SaaS Backend**

**Yêu cầu:**
- Backend cho SaaS app (project management, CRM, etc.)
- **Multi-tenancy:**
  - Database per tenant (recommended) hoặc shared database với tenant_id
  - Tenant isolation (không thể access data tenant khác)
  - Subdomain routing: `tenant1.app.com`, `tenant2.app.com`
- **Features:**
  - Tenant registration & provisioning
  - Subscription management (trial, paid, cancelled)
  - Usage tracking (API calls, storage used)
  - Billing integration (Stripe webhook)
- **Security:**
  - RBAC per tenant (Owner, Admin, Member roles)
  - Row-level security (tenant_id check)
  - API rate limiting per tenant
- **Observability:**
  - Per-tenant metrics (requests, errors, latency)
  - Usage analytics per tenant
  - Billing alerts (usage exceeds quota)
- **Infrastructure:**
  - Docker deployment
  - Auto-scaling based on load
  - Database backup per tenant

**Deliverable:**
- Multi-tenant architecture working
- Tenant isolation verified (security test)
- Subscription & billing flow
- Monitoring dashboard per tenant

---

#### **Project 11: Security-Hardened API**

**Yêu cầu:**
- Build API với focus vào security
- **Security Implementation:**
  - OAuth 2.0 authentication (Google, GitHub)
  - RBAC với 5+ roles, 20+ permissions
  - Input validation & sanitization (all endpoints)
  - SQL injection prevention (parameterized queries)
  - XSS prevention
  - CSRF protection
  - Rate limiting (per IP, per user)
  - Request signing (HMAC-SHA256)
  - API key rotation mechanism
- **Encryption:**
  - Encrypt sensitive fields trong database (PII)
  - TLS/SSL for all communications
- **Audit:**
  - Audit log cho tất cả sensitive operations
  - Log: who, what, when, from where (IP)
- **Security Headers:**
  - Implement tất cả security headers
- **Testing:**
  - Penetration testing với OWASP ZAP
  - Security checklist validation

**Deliverable:**
- API pass OWASP Top 10 checklist
- Audit log system working
- Security test report
- Documentation về security measures

---

### 4️⃣ TIÊU CHÍ TỰ ĐÁNH GIÁ

**Tự hỏi bản thân:**
1. ❓ Tôi có thể thiết kế system architecture cho 1 triệu users không?
2. ❓ Khi có security incident, tôi biết cách investigate và mitigate không?
3. ❓ Tôi có thể explain trade-offs giữa microservices vs monolith không?
4. ❓ Khi database chậm, tôi biết cách tune và optimize không?
5. ❓ Tôi có thể setup observability stack từ đầu không?
6. ❓ Tôi có thể review code của junior và đưa ra feedback xây dựng không?
7. ❓ Tôi có thể deploy application lên production một cách an toàn không?
8. ❓ Tôi hiểu CAP theorem và apply vào real-world scenarios không?

**Dấu hiệu đã đủ level:**
- ✅ Tự tin thiết kế system cho large-scale applications
- ✅ Có thể identify và fix security vulnerabilities
- ✅ Biết cách optimize database cho millions records
- ✅ Setup được complete observability stack
- ✅ Deploy production-ready applications
- ✅ Mentor được junior developers
- ✅ Make technical decisions dựa trên trade-offs analysis
- ✅ Write technical documentation và architecture diagrams
- ✅ Conduct effective code reviews

---

### 5️⃣ THỜI GIAN HỌC KHUYẾN NGHỊ

- **Thời lượng:** 10-12 tuần
- **Cường độ:** 20-25 giờ/tuần
- **Phân bổ:**
  - Tuần 1-2: System design patterns, architecture
  - Tuần 3-4: Security (OWASP, RBAC, OAuth)
  - Tuần 5-6: Database advanced (partitioning, sharding, replication)
  - Tuần 7-8: Observability stack setup
  - Tuần 9-10: Infrastructure (Docker, CI/CD, Cloud)
  - Tuần 11-12: Build 4 projects

---

---

## 🚀 LEVEL 5 – BACKEND HIỆN ĐẠI (AI-POWERED)

### 1️⃣ MỤC TIÊU HỌC (Outcome)

Sau khi hoàn thành Level 5, bạn phải làm được:
- Integrate AI models vào backend application (OpenAI, Claude, Gemini)
- Implement RAG (Retrieval-Augmented Generation) system
- Work với vector databases (Pinecone, Weaviate, pgvector)
- Build AI-powered features: chatbot, recommendation, search, content generation
- Combine AI với business logic một cách hiệu quả
- Design data pipeline cho AI applications
- Optimize cost và performance cho AI APIs

---

### 2️⃣ CHECKLIST KIẾN THỨC

#### **A. AI as a Service (API Integration)**

- [ ] **LLM APIs:**
  - OpenAI API (GPT-4, GPT-3.5)
  - Anthropic API (Claude)
  - Google Gemini API
  - Open-source models (Llama, Mistral via Replicate, Together AI)
- [ ] **API Best Practices:**
  - Rate limiting handling
  - Retry logic với exponential backoff
  - Streaming responses (SSE)
  - Token usage tracking và cost estimation
  - Timeout configuration
- [ ] **Prompt Engineering:**
  - System prompt design
  - Few-shot learning
  - Chain-of-thought prompting
  - Prompt templates với variables
  - Context length management (truncation strategies)
- [ ] **Function Calling:**
  - Define functions cho LLM
  - Parse function call từ LLM response
  - Execute functions và return results to LLM
- [ ] **Content Moderation:**
  - OpenAI Moderation API
  - Filter harmful content
  - Implement safety guardrails

#### **B. RAG (Retrieval-Augmented Generation)**

- [ ] **RAG Architecture:**
  - Document ingestion pipeline
  - Text chunking strategies (fixed-size, semantic)
  - Embedding generation
  - Vector storage
  - Retrieval mechanism
  - LLM generation với context
- [ ] **Text Chunking:**
  - Chunk size optimization (256, 512, 1024 tokens)
  - Overlap strategy
  - Semantic chunking (by paragraph, section)
  - Metadata preservation
- [ ] **Embedding Models:**
  - OpenAI embeddings (text-embedding-3-small, text-embedding-3-large)
  - Open-source embeddings (Sentence Transformers)
  - Dimensionality (384, 768, 1536, 3072)
  - Embedding caching
- [ ] **Retrieval Strategies:**
  - Semantic search (cosine similarity)
  - Hybrid search (semantic + keyword)
  - Re-ranking (Cohere Rerank, cross-encoders)
  - Multi-query retrieval
  - Metadata filtering
- [ ] **Context Construction:**
  - Top-K retrieval (K = 3-5)
  - Context length limits
  - Citation generation
  - Source attribution
- [ ] **RAG Optimization:**
  - Chunking strategy tuning
  - Retrieval quality metrics (precision, recall)
  - Response quality evaluation
  - Cost optimization (cache embeddings, batch processing)

#### **C. Vector Database**

- [ ] **Vector DB Options:**
  - Pinecone (managed)
  - Weaviate (open-source)
  - Qdrant (open-source)
  - pgvector (PostgreSQL extension)
  - Chroma (lightweight, local)
- [ ] **Vector DB Operations:**
  - Insert vectors với metadata
  - Query by vector (similarity search)
  - Filter by metadata
  - Update và delete vectors
  - Batch operations
- [ ] **Indexing:**
  - HNSW (Hierarchical Navigable Small World)
  - IVF (Inverted File Index)
  - Trade-offs: accuracy vs speed
- [ ] **Metadata Filtering:**
  - Pre-filtering vs post-filtering
  - Combine vector search với metadata filters
- [ ] **Scaling:**
  - Sharding strategies
  - Replication
  - Performance tuning

#### **D. AI + Business Logic**

- [ ] **AI-Powered Features:**
  - Chatbot với memory
  - Document Q&A
  - Semantic search
  - Content generation (email, blog post)
  - Summarization
  - Classification
  - Sentiment analysis
  - Recommendation system
- [ ] **Hybrid Approach:**
  - Combine rule-based logic với AI
  - Fallback strategies (AI fail → rule-based)
  - Validation của AI outputs
- [ ] **Memory Management:**
  - Conversation history storage
  - Context window sliding
  - Summary-based memory (summarize old messages)
- [ ] **Personalization:**
  - User preferences trong prompts
  - User-specific context retrieval
  - Personalized recommendations
- [ ] **AI Evaluation:**
  - Ground truth dataset
  - Evaluation metrics (accuracy, F1, BLEU, ROUGE)
  - A/B testing AI features
  - Human feedback loop
- [ ] **Cost Management:**
  - Token usage tracking per user/request
  - Caching AI responses
  - Fallback to cheaper models khi có thể
  - Rate limiting per user

#### **E. Data Pipeline cho AI**

- [ ] **Data Ingestion:**
  - Support multiple formats: PDF, DOCX, TXT, HTML, Markdown
  - Text extraction (pdfplumber, mammoth, BeautifulSoup)
  - Batch processing vs streaming
- [ ] **Data Preprocessing:**
  - Cleaning (remove noise, formatting)
  - Normalization
  - Deduplication
  - Language detection
- [ ] **ETL Pipeline:**
  - Extract: từ databases, APIs, files
  - Transform: chunking, embedding
  - Load: vào vector database
  - Incremental updates (chỉ process changed documents)
- [ ] **Data Quality:**
  - Validation rules
  - Quality metrics
  - Error handling và retry
- [ ] **Monitoring:**
  - Pipeline success rate
  - Processing time
  - Error logs
  - Data freshness

#### **F. Advanced AI Patterns**

- [ ] **Agents:**
  - ReAct pattern (Reasoning + Acting)
  - Tool use (function calling)
  - Multi-step planning
- [ ] **Multi-Agent Systems:**
  - Specialized agents cho different tasks
  - Agent coordination
- [ ] **Fine-tuning (concepts):**
  - Khi nào nên fine-tune
  - Prepare training data
  - Evaluation
- [ ] **Prompt Caching:**
  - Cache prompts với Anthropic
  - Cost savings
- [ ] **Structured Outputs:**
  - JSON mode (OpenAI, Gemini)
  - Pydantic validation
  - Retry on invalid JSON

---

### 3️⃣ BÀI TẬP / MINI PROJECT BẮT BUỘC

#### **Project 12: RAG-Powered Documentation Assistant**

**Yêu cầu:**
- AI assistant trả lời câu hỏi dựa trên internal documentation
- **Features:**
  - Upload documents (PDF, DOCX, Markdown)
  - Document processing pipeline:
    - Extract text
    - Chunk into smaller pieces (512 tokens, overlap 50)
    - Generate embeddings
    - Store vào vector database
  - Chat interface:
    - User ask question
    - Retrieve relevant chunks (top 5)
    - Generate answer với LLM + context
    - Show sources (citations)
- **Architecture:**
  - Document Service: handle uploads, processing
  - Embedding Service: generate embeddings (OpenAI hoặc Sentence Transformers)
  - Vector DB: Pinecone hoặc pgvector
  - Chat Service: handle conversations, RAG logic
- **Endpoints:**
  - `POST /documents/upload`
  - `GET /documents`
  - `DELETE /documents/:id`
  - `POST /chat` - { question, session_id }
  - `GET /chat/sessions/:id/history`
- **Advanced Features:**
  - Conversation memory (remember previous questions)
  - Multi-document search
  - Metadata filtering (search chỉ trong specific docs)
- **Evaluation:**
  - Test với ground truth Q&A pairs
  - Measure retrieval precision
  - Response quality assessment

**Deliverable:**
- Full RAG system working
- Document ingestion pipeline
- Chat API với citations
- Evaluation report

---

#### **Project 13: AI-Powered Content Platform**

**Yêu cầu:**
- Platform tạo và quản lý content với AI assistance
- **Features:**
  - **Content Generation:**
    - Generate blog post từ topic + outline
    - Generate social media posts từ blog post
    - Generate SEO metadata (title, description, keywords)
  - **Content Enhancement:**
    - Improve existing content (grammar, style, clarity)
    - Expand content (add more details)
    - Summarize long articles
  - **Content Analysis:**
    - Sentiment analysis
    - Readability score
    - Keyword extraction
    - Topic classification
- **AI Integration:**
  - Use LLM API (Claude, GPT-4)
  - Prompt templates cho từng task
  - Streaming responses (show progress)
- **Business Logic:**
  - User có quota (số lượng generations per month)
  - Track usage per user
  - Different tiers: Free (10/month), Pro (100/month), Enterprise (unlimited)
- **Endpoints:**
  - `POST /content/generate` - { type, input, params }
  - `POST /content/enhance` - { content_id, operation }
  - `POST /content/analyze` - { content_id }
  - `GET /usage/my` - xem quota còn lại
- **Optimization:**
  - Cache generated content (same input → same output)
  - Rate limiting per user tier
  - Cost tracking per request

**Deliverable:**
- Content generation API working
- Multiple AI features integrated
- Quota management system
- Cost tracking dashboard

---

#### **Project 14: Intelligent Search & Recommendation**

**Yêu cầu:**
- E-commerce search với AI (semantic search + recommendations)
- **Features:**
  - **Semantic Search:**
    - Search products bằng natural language
    - "comfortable running shoes for marathon"
    - Không cần exact keyword match
  - **Hybrid Search:**
    - Combine semantic search (vector) + keyword search (full-text)
    - Weighted ranking (70% semantic, 30% keyword)
  - **Recommendation:**
    - "Similar products" based on embeddings
    - "Customers also bought" based on purchase history + embeddings
    - Personalized recommendations (user preference + embeddings)
  - **Auto-complete:**
    - AI-powered query suggestions
- **Architecture:**
  - Product embeddings: generate từ (title + description + category)
  - Vector DB: store product embeddings
  - Search Service: handle queries, retrieval, ranking
- **Endpoints:**
  - `GET /search?q=...` - semantic search
  - `GET /products/:id/similar` - similar products
  - `GET /recommendations/personalized` - for logged-in user
  - `GET /search/suggest?q=...` - auto-complete
- **Optimization:**
  - Cache embeddings
  - Batch embedding generation
  - Re-ranking với business rules (prioritize in-stock, high-margin)
- **Evaluation:**
  - Click-through rate (CTR)
  - Conversion rate
  - Search relevance metrics (NDCG)

**Deliverable:**
- Semantic search working
- Recommendation engine
- Performance metrics dashboard
- A/B test results (semantic vs keyword search)

---

#### **Project 15: Multi-Modal AI Backend**

**Yêu cầu:**
- Backend xử lý cả text, image, audio với AI
- **Features:**
  - **Image Analysis:**
    - Image classification (GPT-4V, Gemini Vision)
    - OCR (extract text from images)
    - Image description generation
  - **Audio Processing:**
    - Speech-to-text (Whisper API)
    - Audio transcription với timestamps
    - Speaker diarization (optional)
  - **Document Processing:**
    - PDF → Text extraction
    - Image in PDF → OCR
    - Table extraction
  - **Cross-Modal Search:**
    - Search images by text description
    - Search documents by image (find similar diagrams)
- **Use Cases:**
  - Receipt scanning → extract data
  - Meeting recording → transcription → summary → action items
  - Product image → generate product description
- **Endpoints:**
  - `POST /images/analyze` - upload image, get analysis
  - `POST /audio/transcribe` - upload audio, get transcript
  - `POST /documents/extract` - upload PDF, extract structured data
  - `POST /search/multi-modal` - { query, type: 'text'|'image' }
- **Storage:**
  - Object storage (S3) cho files
  - Metadata + embeddings trong database
- **Optimization:**
  - Async processing cho long-running tasks
  - Progress tracking
  - Caching results

**Deliverable:**
- Multi-modal AI features working
- File processing pipeline
- Async job system
- Demo với real use cases

---

### 4️⃣ TIÊU CHÍ TỰ ĐÁNH GIÁ

**Tự hỏi bản thân:**
1. ❓ Tôi có thể build RAG system từ đầu không?
2. ❓ Tôi hiểu khi nào nên dùng AI và khi nào không nên không?
3. ❓ Tôi có thể optimize cost cho AI APIs không? (caching, batching, model selection)
4. ❓ Tôi biết cách evaluate chất lượng của AI outputs không?
5. ❓ Tôi có thể integrate multiple AI services (LLM, embeddings, vision) không?
6. ❓ Tôi hiểu vector database và similarity search không?
7. ❓ Tôi có thể design prompt templates hiệu quả không?
8. ❓ Tôi biết cách handle AI failures và implement fallbacks không?

**Dấu hiệu đã đủ level:**
- ✅ Build được complete RAG system working in production
- ✅ Integrate được 3+ AI services vào backend
- ✅ Optimize được AI costs (giảm 30-50% bằng caching, model selection)
- ✅ Understand trade-offs: accuracy vs cost vs latency
- ✅ Design được data pipeline cho AI applications
- ✅ Implement được evaluation metrics cho AI features
- ✅ Combine AI với business logic một cách hiệu quả
- ✅ Có thể giải thích AI architecture cho stakeholders

---

### 5️⃣ THỜI GIAN HỌC KHUYẾN NGHỊ

- **Thời lượng:** 8-10 tuần
- **Cường độ:** 15-20 giờ/tuần
- **Phân bổ:**
  - Tuần 1-2: LLM APIs, prompt engineering
  - Tuần 3-4: RAG fundamentals, embeddings
  - Tuần 5-6: Vector databases, advanced retrieval
  - Tuần 7-8: AI + business logic integration
  - Tuần 9-10: Build 4 projects

---

---
