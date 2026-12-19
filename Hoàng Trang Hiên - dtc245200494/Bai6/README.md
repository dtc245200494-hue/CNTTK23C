# Bài 6 – Xử lý bất đồng bộ với hàng đợi RabbitMQ và Worker Service

- **Sinh viên:** Hoàng Trang Hiên
- **MSSV:** `dtc245200494`
- **Lớp:** CNTT K23C – Phát triển ứng dụng phân tán

---

## 1. Cấu trúc thư mục

```text
Bai6/
├── README.md
├── .gitignore
├── anh/                                     # Ảnh minh chứng chấm điểm (CD1, CD2, PT1–PT4b, mỗi ảnh ≤ 1 MB)
│   ├── CD1.png                              # Chạy đúng: Submission.Api (:5000) + Grading.Worker (Da cham, priority=3)
│   ├── CD2.png                              # Chạy đúng: RabbitMQ tab Queues (edusubmit.grading.jobs: Ready, Unacked)
│   ├── PT1.png                              # PT1: POST thiếu answerText (API 202, worker lỗi trước ack, Unacked = 1)
│   ├── PT2.png                              # PT2: Tắt RabbitMQ rồi POST (500 BrokerUnreachableException)
│   ├── PT3a.png                             # PT3a: W1 đang chấm #1005 (30s) chưa ack -> Unacked = 1, Ready = 0
│   ├── PT3b.png                             # PT3b: Tắt W1 -> Ready = 1; bật W2 -> in GIAO LAI & Da cham
│   ├── PT4a.png                             # PT4a: Tắt worker, nộp 3 bài (#1002–#1004) -> Ready = 3, Unacked = 0
│   └── PT4b.png                             # PT4b: Bật lại worker -> chấm đủ 3 bài, Ready 3 -> 0
├── images/                                  # 15 ảnh minh chứng chi tiết TaskQueueDemo (Bước 1–8)
├── TaskQueueDemo/                           # Phần 2 – MessageSender & TaskProcessor
│   ├── TaskQueueDemo.slnx
│   └── src/
│       ├── Messaging.Contracts/
│       ├── MessageSender/
│       └── TaskProcessor/
└── AsyncQueueSubmissionSystem/              # Phần 3 – EduSubmit (Submission.Api & Grading.Worker, có BT1)
    ├── AsyncQueueSubmissionSystem.slnx
    ├── requests.http                        # 9 request kiểm thử (mỗi request có dòng # Mong đợi: ...)
    └── src/
        ├── EduSubmit.Contracts/
        ├── Submission.Api/
        └── Grading.Worker/
```

---

## 2. Hướng dẫn chạy hệ thống

### Cửa sổ 1 – RabbitMQ (chạy xuyên suốt)
```bash
docker run --name edusubmit-rabbitmq --rm -p 5672:5672 -p 15672:15672 rabbitmq:3-management
```
Trang quản trị: `http://localhost:15672` (tài khoản `guest` / `guest`).

### 2.1. Chạy `TaskQueueDemo` (`MessageSender` & `TaskProcessor`)
```bash
cd TaskQueueDemo
dotnet build TaskQueueDemo.slnx

# Worker W1 & W2
dotnet run --project src/TaskProcessor
dotnet run --project src/TaskProcessor -- --Worker:Name=W2 --Worker:DelaySeconds=1

# Gửi 5 việc thường, 1 lỗi tạm, 1 JSON hỏng
dotnet run --project src/MessageSender -- 5
dotnet run --project src/MessageSender -- 1 tam-thoi
dotnet run --project src/MessageSender -- hong
```

### 2.2. Chạy `AsyncQueueSubmissionSystem` (`Submission.Api` & `Grading.Worker`)
```bash
cd AsyncQueueSubmissionSystem
dotnet build AsyncQueueSubmissionSystem.slnx

# Cửa sổ 2 – Submission.Api (:5000)
dotnet run --project src/Submission.Api

# Cửa sổ 3 – Grading.Worker (có thể chạy song song W1, W2, W3)
WORKER_NAME=W1 dotnet run --project src/Grading.Worker
```
Kiểm thử toàn bộ API bằng [AsyncQueueSubmissionSystem/requests.http](AsyncQueueSubmissionSystem/requests.http).

---

## 3. Minh chứng chạy đúng (`CD1`, `CD2`)

- **`CD1`:** `Submission.Api` chạy trên `http://localhost:5000`, nhận `POST /api/submissions` (`priority = 3`) trả ngay **`HTTP/1.1 202 Accepted`** kèm `Location: /api/submissions/1001`; `GET /api/submissions/1001` trả `200 OK` (`Processing`); `Grading.Worker` (W1) nhận `#1001`, chấm 2 giây và in `[17:16:02] [W1] Da cham submission 1001: score=8, student=dtc245200494, priority=3 (tong 1)` rồi `BasicAckAsync`.

![CD1](anh/CD1.png)

- **`CD2`:** Trang quản trị RabbitMQ `http://localhost:15672/#/queues` tab **Queues** hiển thị `edusubmit.grading.jobs` (`durable: true`), sau khi W1 chấm xong và `ack` có **`Ready = 0`**, **`Unacked = 0`**, **`Consumers = 1`** (khớp `rabbitmqctl list_queues`).

![CD2](anh/CD2.png)

---

## 4. Ba câu giải thích kiến trúc bất đồng bộ

### Câu 1: Vì sao `POST /api/submissions` trả `202 Accepted` thay vì `200 OK`?
- Ở **Bài 5 (gRPC đồng bộ)**, `Submission.GrpcApi` gọi `Grading.GrpcService` và chờ chấm xong (~2 giây) mới trả `200 OK`. Khi 300 sinh viên nộp cùng lúc hoặc dịch vụ chấm tắt, luồng HTTP bị giữ nghẽn hoặc trả lỗi `503`.
- Ở **Bài 6 (hàng đợi bất đồng bộ)**, `Submission.Api` chỉ cấp `submissionId`, đóng gói `GradingJobMessage` bỏ vào hàng đợi `edusubmit.grading.jobs` (`Persistent = true`) rồi trả ngay **`202 Accepted`** (~10 ms) kèm `Location` và `statusUrl` (`status: "Processing"`).
- `202 Accepted` cho biết hệ thống đã tiếp nhận bài hợp lệ nhưng việc chấm đang xử lý ở nền; máy khách hỏi lại sau qua `statusUrl`. Hàng đợi không làm thao tác chấm nhanh hơn (vẫn 2 giây), mà **tách rời thời gian (*temporal decoupling*)** và hấp thụ tải đột biến.

### Câu 2: Sơ đồ luồng 5 bước của EduSubmit bất đồng bộ

```mermaid
sequenceDiagram
    participant C as Sinh viên (Client)
    participant API as Submission.Api (:5000)
    participant MQ as RabbitMQ (edusubmit.grading.jobs)
    participant W as Grading.Worker

    C->>API: 1. POST /api/submissions (JSON bài nộp)
    API->>API: Kiểm tra đầu vào & cấp submissionId
    API->>MQ: 2. BasicPublishAsync (GradingJobMessage JSON, Persistent=true)
    API-->>C: 3. HTTP 202 Accepted + Location + status="Processing" (~10 ms)
    MQ->>W: 4. Deliver thông điệp cho 1 worker rảnh (autoAck: false, prefetch=1)
    W->>W: Chấm điểm theo độ dài câu trả lời (2 giây)
    W->>MQ: 5. BasicAckAsync sau khi chấm xong -> Broker xóa thông điệp
```

1. Máy khách gửi `POST /api/submissions` đến `Submission.Api` (:5000).
2. `Submission.Api` kiểm tra dữ liệu, cấp mã `submissionId`, tạo thông điệp tự đủ `GradingJobMessage` và publish vào hàng đợi bền `edusubmit.grading.jobs`.
3. `Submission.Api` trả ngay `HTTP 202 Accepted` cùng `statusUrl` mà không chờ chấm xong.
4. RabbitMQ đẩy thông điệp tới một `Grading.Worker` đang rảnh (`autoAck: false`, `prefetchCount: 1`).
5. `Grading.Worker` chấm bài (2 giây), in `"Da cham submission ..."` rồi mới gọi `BasicAckAsync` để RabbitMQ xóa thông điệp.

### Câu 3: Giải thích `Ready`, `Unacked` và cơ chế tin cậy
- **`Ready`:** số thông điệp đang xếp hàng trong RabbitMQ chờ được giao (ví dụ khi tắt worker rồi nộp 3 bài ở PT4a thì `Ready = 3`, bài nộp không bị mất).
- **`Unacked`:** số thông điệp RabbitMQ đã giao cho worker nhưng chưa nhận `BasicAckAsync` (ví dụ khi W1 đang chấm 30s ở PT3a thì `Unacked = 1`). Nếu worker sập trước khi `ack`, RabbitMQ đưa thông điệp từ `Unacked` quay về `Ready` và giao lại cho worker khác kèm cờ `ea.Redelivered = true` (`GIAO LAI`) — bảo đảm *at-least-once*.
- **`durable: true` + `Persistent = true` + `autoAck: false` + `prefetchCount: 1`:** bảo vệ cả hàng đợi lẫn thông điệp khi broker/worker gặp sự cố và chia tải công bằng giữa nhiều worker.

---

## 5. Bảng phá thử có ảnh minh chứng (`PT1` – `PT4`)

| Ca | Thao tác | Dự đoán | Kết quả thật & Giải thích | Ảnh |
|---|---|---|---|---|
| **PT1** | Gửi `POST /api/submissions` **thiếu `answerText`** (`{"assignmentId":1,"studentId":"dtc245200494"}`) | Nếu chưa kiểm tra đầu vào ở API, bài vẫn vào hàng đợi khiến worker lỗi khi chấm và không `ack` được | **Kết quả:** API vẫn trả `HTTP/1.1 202 Accepted` (`#1001`); `Grading.Worker` gặp `NullReferenceException` trong `Grade(job.AnswerText)` trước `BasicAckAsync` → `edusubmit.grading.jobs` kẹt mãi **`Ready = 0, Unacked = 1`**. <br>**Giải thích & khắc phục:** Không kiểm tra đầu vào dẫn tới tin lỗi lọt vào queue và làm kẹt `Unacked`. Trong mã nguồn BT1 cuối cùng đã bổ sung validate ở `Submission.Api` trả `400 Bad Request` và kiểm tra `null` ở worker (`nack requeue=false`). | ![PT1](anh/PT1.png) |
| **PT2** | **Tắt RabbitMQ** (`docker stop edusubmit-rabbitmq`) rồi gọi `POST /api/submissions` | `Submission.Api` không kết nối được cổng `5672` nên trả lỗi `500` | **Kết quả:** API trả **`HTTP/1.1 500 Internal Server Error`** kèm ngoại lệ **`RabbitMQ.Client.Exceptions.BrokerUnreachableException`** (`Connection failed, host 127.0.0.1:5672`, `Connection refused`). <br>**Giải thích:** Hàng đợi tách phụ thuộc thời gian khỏi worker nhưng chuyển điểm phụ thuộc sang broker; cần vận hành broker ổn định. | ![PT2](anh/PT2.png) |
| **PT3** | **Tắt `Grading.Worker` (W1) giữa lúc đang chấm** (`GRADING_DELAY_SECONDS=30`) trước khi `ack`, sau đó bật **W2** | Khi W1 đang chấm thì `Unacked = 1`; tắt W1 trước `ack` thì tin quay về `Ready = 1` để W2 nhận lại với cờ `GIAO LAI` | **Kết quả:** Trước khi tắt W1 (`PT3a`), `#1005` ở trạng thái **`Ready = 0, Unacked = 1`**. Tắt đột ngột W1 (`PT3b`), broker trả ngay về **`Ready = 1, Unacked = 0`**; khi bật W2, W2 in **`[17:20:30] [W2] Nhan #1005 (priority=1) GIAO LAI, cham 2s...`** và chấm xong `score=8`. <br>**Giải thích:** Nhờ `autoAck: false`, broker chỉ xóa thông điệp sau khi nhận `BasicAckAsync`, tránh mất bài khi worker sập giữa chừng. | ![PT3a](anh/PT3a.png) <br> ![PT3b](anh/PT3b.png) |
| **PT4** | **Tắt `Grading.Worker`**, nộp liên tiếp **3 bài** (`#1002`–`#1004`), sau đó **bật lại worker** | API vẫn trả `202` cho cả 3 bài và xếp vào hàng đợi (`Ready = 3`); khi bật worker sẽ tự chấm hết về `Ready = 0` | **Kết quả:** Khi worker tắt (`PT4a`), cả 3 lần POST trả ngay `HTTP/1.1 202 Accepted`, `edusubmit.grading.jobs` có **`Ready = 3, Unacked = 0, Consumers = 0`**. Khi bật lại W1 (`PT4b`), W1 lần lượt chấm xong cả 3 bài `#1002`, `#1003`, `#1004` (mỗi bài 2 giây) và hàng đợi về **`Ready = 0, Unacked = 0`**. <br>**Giải thích:** Minh chứng rõ tính tách rời thời gian: producer và consumer không cần chạy cùng lúc, bài nộp được giữ an toàn trong hàng đợi bền. | ![PT4a](anh/PT4a.png) <br> ![PT4b](anh/PT4b.png) |

---

## 6. Bài tập nâng cao (BT1, BT2, BT4)

### BT1 – Thêm trường `Priority` (1–3) và kiểm tra đầu vào trả `400`
- Thêm `int Priority = 1` ở cuối `SubmitAssignmentRequest` và `GradingJobMessage` (tương thích ngược).
- `Submission.Api` kiểm tra `studentId`/`answerText` bắt buộc và `priority` thuộc `1..3` (gửi `priority = 9` trả `400 Bad Request`).
- `Grading.Worker` in `priority` trong log chấm bài (xem ảnh `CD1.png`: `priority=3`).

### BT2 – Ba `Grading.Worker` chạy cùng lúc, gửi 10 bài (`1003` → `1012`)
Chạy đồng thời `W1`, `W2`, `W3` và gửi 10 bài nộp (tổng thời gian ≈ **8 giây** so với ≈ 20 giây khi chạy 1 worker; lúc đang chạy `Ready = 7, Unacked = 3, Consumers = 3`):

| Worker | Các mã bài đã chấm (`submissionId`) | Số bài | Ghi chú |
|---|---|---|---|
| **W1** | `1003 · 1006 · 1009 · 1012` | 4 | Không trùng |
| **W2** | `1004 · 1007 · 1010` | 3 | Không trùng |
| **W3** | `1005 · 1008 · 1011` | 3 | Không trùng |
| **Tổng** | `1003` → `1012` | **10** | **0 bài trùng**, hàng đợi về `Ready = 0, Unacked = 0` |

**Giải thích:** Mô hình *competing consumers* chia mỗi thông điệp cho đúng 1 worker; `prefetchCount = 1` giúp chia tải đều mà không cần sửa API.

### BT4 – `Notification.Worker` nghe cùng hàng đợi `edusubmit.grading.jobs`
- **Cả hai có cùng nhận không?** **Không.** Chung 1 hàng đợi nghĩa là chia việc (*competing consumers*): `Notification.Worker` sẽ lấy mất một phần bài nộp khiến các bài đó không tới được `Grading.Worker` và kẹt `Processing` mãi mãi.
- **Đề xuất cách sửa:** Dùng **Fanout Exchange** (Pub/Sub): phát sự kiện vào `fanout exchange`, mỗi dịch vụ (`Grading.Worker`, `Notification.Worker`, `AuditLog.Worker`) gắn một **hàng đợi riêng** để mọi dịch vụ đều nhận đủ bản sao thông điệp.

---

## 7. Phá thử bổ sung & ảnh minh chứng `TaskQueueDemo` (Bước 1 → Bước 8)

| Thao tác (`TaskQueueDemo`) | Dự đoán | Kết quả thật | Giải thích |
|---|---|---|---|
| Khai báo lại `durable: false` trên `demo.task.queue` | Broker từ chối vì hàng đợi đang là `durable: true` | Lỗi `406 PRECONDITION_FAILED` (`received 'false' but current is 'true'`) | Cùng tên hàng đợi bắt buộc phải khai báo cùng tham số |
| Bên nhận gõ sai tên hàng đợi (`demo.task.que`) | Không báo lỗi nhưng worker không nhận được tin | Worker chờ mãi; `list_queues` hiện **2 hàng đợi** (`demo.task.que` và `demo.task.queue`) | `QueueDeclareAsync` tự tạo hàng đợi mới theo tên gõ sai |
| Quên gọi `BasicAckAsync` trong `TaskProcessor` | Tin xử lý xong nhưng kẹt ở `Unacked` | `W-NO-ACK` xong `TASK-0004` nhưng kẹt mãi `Unacked = 1`; tắt worker thì tin về lại hàng đợi | Với `autoAck: false`, broker chờ xác nhận mới xóa tin |

<details>
<summary>Xem đầy đủ 15 ảnh minh chứng các bước TaskQueueDemo (Bước 1 → Bước 8)</summary>

- Bước 1: ![B1 Docker](images/b1-rabbitmq-docker.png) ![B1 UI](images/b1-rabbitmq-ui.png)
- Bước 2: ![B2 Solution](images/b2-tao-solution.png)
- Bước 3: ![B3 Hợp đồng](images/b3-hop-dong.png)
- Bước 4a–4c: ![B4a](images/b4a-connection-channel.png) ![B4b](images/b4b-khai-bao-queue.png) ![B4c](images/b4c-publish-5-viec.png) ![B4c Queues](images/b4c-queues-ready-5.png)
- Bước 5–6: ![B5](images/b5-worker-service.png) ![B6](images/b6-consumer-backgroundservice.png)
- Bước 7–8: ![B7 Test](images/b7-gui-3-ca-test.png) ![B7 Queues](images/b7-queues-ready-0.png) ![B7 Prefetch](images/b7-channels-prefetch-1.png) ![B8 Env](images/b8-cau-hinh-env-cli.png) ![B8 Recovery](images/b8-restart-rabbitmq-recovery.png)

</details>
