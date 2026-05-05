# Service Boundary của nhóm

## 1. Thông tin nhóm

- Tên nhóm: Nhóm 7
- Lớp: CNTT 17 -08
- Thành viên: Vũ Ngọc Tiến , Bùi Quang Tuấn , Phong Ngọc Anh
- Service nhóm phụ trách: Xây dựng dịch vụ gửi cảnh báo đa kênh
- Sản phẩm tổng thể của lớp: A7

## 2. Actor
1. Người nhận thông báo (End User)
[Student]
[Teacher]
[Admin]
Vai trò:
    Nhận thông báo (email, app, SMS…)
    Xem, đọc, phản hồi 
2. Hệ thống phát sinh sự kiện (Event Producer)
[Camera System / AI Vision]
[Access Gate]
[Core Business Service]
Vai trò:
    Gửi sự kiện sang Notification
## 3. System Boundary
Notification Service
Phần nhóm kiểm soát:
- API Gateway (nhận request từ hệ thống khác)
- Notification Controller (xử lý request đầu vào)

- Notification Core (logic trung tâm)

- Rule Engine (quyết định gửi cho ai, khi nào)
- Template Engine (tạo nội dung thông báo)
- User Preference Service (kiểm tra cài đặt người dùng)

- Message Queue (xử lý bất đồng bộ)

- Channel Sender:
  + Email Sender
  + SMS Sender
  + Push Notification Sender
  + Telegram Sender

- Notification Database (lưu lịch sử, trạng thái)

Phần nhóm chỉ tích hợp:
- IoT System (gửi dữ liệu cảm biến)
- Camera / AI Vision (gửi sự kiện nhận diện)
- Access Gate (gửi log ra/vào)
- CRM System (gửi thông báo nghiệp vụ)
- AI Feedback System (gửi cảnh báo thông minh)

- Email Server (SMTP)
- SMS Gateway
- Firebase Push Notification
- Telegram API

- End Users (Student, Teacher, Admin)
## 4. Service Boundary

Service của nhóm có trách nhiệm gì?

- Nhận sự kiện (event) từ các hệ thống khác (IoT, Camera, CRM, AI…)

- Xử lý logic gửi thông báo:
  + Xác định có gửi hay không (Rule Engine)
  + Xác định người nhận
  + Xác định kênh gửi (Email, SMS, App…)

- Tạo nội dung thông báo (Template Engine)

- Kiểm tra cài đặt người dùng (User Preference)

- Quản lý và phân phối thông báo:
  + Đưa vào hàng đợi (Queue)
  + Gửi qua nhiều kênh (đa kênh)

- Lưu trữ thông báo:
  + Lịch sử gửi
  + Trạng thái (thành công / thất bại)

- Hỗ trợ retry khi gửi thất bại (nếu có)

Service KHÔNG làm gì?
- Không xử lý dữ liệu gốc:
  + Không xử lý AI (nhận diện khuôn mặt)
  + Không xử lý dữ liệu IoT

- Không quyết định nghiệp vụ chính:
  + Không quyết định "có sự kiện hay không"
  + Chỉ nhận kết quả từ hệ thống khác

- Không quản lý người dùng:
  + Không xử lý đăng nhập, phân quyền
  + Không lưu thông tin user chính

- Không trực tiếp gửi thông báo vật lý:
  + Không tự gửi Email/SMS
  + Chỉ gọi đến các dịch vụ bên ngoài (SMTP, SMS Gateway…)

- Không thay thế các hệ thống khác:
  + Không phải CRM
  + Không phải hệ thống AI
## 5. Input / Output

### Input

- Event từ các hệ thống khác:
  + Camera / AI Vision (phát hiện người lạ, bất thường)
  + Access Gate (log vào/ra)
  + CRM System (thông báo nghiệp vụ, nhắc lịch)
  + AI Feedback System (cảnh báo thông minh)

- Dữ liệu sự kiện (event payload):
  + eventType (loại sự kiện)
  + message / data (nội dung)
  + severity (mức độ)
  + timestamp (thời gian)

- Cấu hình từ Admin:
  + Rule gửi thông báo
  + Kênh gửi (Email, SMS, App…)
  + Template nội dung

- Cài đặt người dùng:
  + Bật/tắt nhận Email, SMS, Push

### Output

- Thông báo gửi đến người dùng qua các kênh:
  + Email (SMTP)
  + SMS (SMS Gateway)
  + Push Notification (Firebase)
  + Telegram

- Nội dung thông báo:
  + Tiêu đề
  + Nội dung
  + Thời gian
  + Mức độ cảnh báo

- Trạng thái gửi:
  + Thành công / Thất bại
  + Retry (nếu lỗi)

- Dữ liệu lưu trữ:
  + Lịch sử thông báo
  + Log hệ thống
## 6. API dự kiến
1.API dự kiến – Notification Service
| Method | Endpoint                 | Mục đích                         |
| ------ | ------------------------ | -------------------------------- |
| GET    | /health                  | Kiểm tra trạng thái service      |
| POST   | /notifications           | Nhận event và tạo thông báo mới  |
| GET    | /notifications           | Lấy danh sách thông báo của user |
| GET    | /notifications/{id}      | Xem chi tiết 1 thông báo         |
| PATCH  | /notifications/{id}/read | Đánh dấu đã đọc                  |
| DELETE | /notifications/{id}      | Xoá thông báo (optional)         |
2.API cho xử lý hệ thống (event-driven)
| Method | Endpoint            | Mục đích                                      |
| ------ | ------------------- | --------------------------------------------- |
| POST   | /events             | Nhận sự kiện từ IoT, Camera, CRM              |
| POST   | /notifications/send | Gửi thông báo ngay (bỏ qua rule - admin dùng) |
3.API quản lý cấu hình (Admin)
| Method | Endpoint    | Mục đích               |
| ------ | ----------- | ---------------------- |
| GET    | /rules      | Lấy danh sách rule     |
| POST   | /rules      | Tạo rule gửi thông báo |
| PUT    | /rules/{id} | Cập nhật rule          |
| DELETE | /rules/{id} | Xoá rule               |
4.API User Preference
| Method | Endpoint     | Mục đích                          |
| ------ | ------------ | --------------------------------- |
| GET    | /preferences | Lấy cài đặt nhận thông báo        |
| PUT    | /preferences | Cập nhật bật/tắt Email, SMS, Push |
5.API Template
| Method | Endpoint        | Mục đích               |
| ------ | --------------- | ---------------------- |
| GET    | /templates      | Lấy danh sách template |
| POST   | /templates      | Tạo template           |
| PUT    | /templates/{id} | Cập nhật template      |


## 7. Phụ thuộc service khác

Service này gọi đến service nào?
- Email Service (SMTP)
  → Gửi email thông báo

- SMS Gateway
  → Gửi tin nhắn SMS

- Push Notification Service (Firebase)
  → Gửi thông báo đến mobile/web app

- Telegram API
  → Gửi cảnh báo qua Telegram

- Message Broker (RabbitMQ / Kafka)
  → Đẩy message vào queue để xử lý bất đồng bộ

Service nào gọi đến service này?
- Camera / AI Vision Service
  → Gửi sự kiện phát hiện (người lạ, bất thường)

- Access Gate Service
  → Gửi log ra/vào

- CRM Service
  → Gửi thông báo nghiệp vụ (nhắc lịch, khách hàng)

- AI Feedback Service
  → Gửi cảnh báo thông minh

- Admin / Frontend App
  → Cấu hình rule, xem thông báo
## 8. Sơ đồ minh họa

Có thể vẽ bằng Mermaid, draw.io, Ludichart hoặc ảnh chụp sơ đồ.

```mermaid
flowchart LR
    User[Actor] --> Service[Service của nhóm]
    Service --> DB[(Database)]
    Service --> Other[Service khác]
1.Actor
@startuml
title ACTOR - Notification System (Detailed Interaction)

left to right direction

' =========================
' USER (NHẬN THÔNG BÁO)
' =========================
actor Student
actor Teacher
actor Admin

' =========================
' SYSTEM (GỬI SỰ KIỆN)
' =========================
actor "IoT Device" as IoT
actor "Camera / AI Vision" as Camera
actor "Access Gate" as Gate
actor "CRM System" as CRM
actor "AI Feedback System" as AI

' =========================
' EXTERNAL PLATFORM
' =========================
actor "Email Server" as Email
actor "SMS Gateway" as SMS
actor "Firebase Push" as Push
actor "Telegram API" as Tele

' =========================
' SYSTEM (TARGET)
' =========================
rectangle "Notification Service" {

}

' =========================
' INTERACTIONS (RẤT QUAN TRỌNG)
' =========================

' ---- USER ----
Student --> "Notification Service" : Xem thông báo\nĐánh dấu đã đọc
Teacher --> "Notification Service" : Nhận thông báo học tập
Admin --> "Notification Service" : Cấu hình rule\nQuản lý thông báo

' ---- EVENT PRODUCER ----
IoT --> "Notification Service" : Gửi dữ liệu cảm biến\n(Cảnh báo nhiệt độ)
Camera --> "Notification Service" : Gửi sự kiện phát hiện người lạ
Gate --> "Notification Service" : Gửi log vào/ra
CRM --> "Notification Service" : Gửi thông báo nghiệp vụ
AI --> "Notification Service" : Gửi cảnh báo thông minh

' ---- PLATFORM ----
"Notification Service" --> Email : Gửi Email
"Notification Service" --> SMS : Gửi SMS
"Notification Service" --> Push : Gửi Push Notification
"Notification Service" --> Tele : Gửi Telegram

' ---- USER RECEIVE ----
Email --> Student : Nhận Email
Push --> Student : Nhận thông báo App
SMS --> Teacher : Nhận SMS
Tele --> Admin : Nhận cảnh báo

@enduml
2. Boundary
@startuml
title ACTOR + BOUNDARY (Correct UML)

left to right direction

' =========================
' USER (ACTOR)
' =========================
actor Student
actor Teacher
actor Admin

' =========================
' EXTERNAL SYSTEM (KHÔNG DÙNG ACTOR)
' =========================
rectangle "IoT Device" as IoT
rectangle "Camera / AI Vision" as Camera
rectangle "Access Gate" as Gate
rectangle "CRM System" as CRM
rectangle "AI Feedback System" as AI

rectangle "Email Server" as Email
rectangle "SMS Gateway" as SMS
rectangle "Firebase Push" as Push
rectangle "Telegram API" as Tele

' =========================
' BOUNDARY
' =========================
rectangle "NOTIFICATION SERVICE" {

    component "Receive Event"
    component "Process Logic"
    component "Send Notification"
}

' =========================
' FLOW
' =========================

IoT --> "Receive Event"
Camera --> "Receive Event"
Gate --> "Receive Event"
CRM --> "Receive Event"
AI --> "Receive Event"

Student --> "Receive Event" : Xem thông báo
Admin --> "Process Logic" : Cấu hình

"Send Notification" --> Email
"Send Notification" --> SMS
"Send Notification" --> Push
"Send Notification" --> Tele

@enduml
3.Service
@startuml
title SERVICE - Notification Internal Architecture

left to right direction

' =========================
' SYSTEM BOUNDARY
' =========================
rectangle "NOTIFICATION SERVICE" {

  ' =========================
  ' LAYER 1: API
  ' =========================
  package "API Layer" {
    component "API Gateway" as API
    component "Notification Controller" as Controller
  }

  ' =========================
  ' LAYER 2: CORE LOGIC
  ' =========================
  package "Processing Layer" {
    component "Notification Core" as Core
    component "Rule Engine" as Rule
    component "Template Engine" as Template
    component "User Preference Service" as Pref
  }

  ' =========================
  ' LAYER 3: DISPATCH
  ' =========================
  package "Dispatch Layer" {
    component "Message Queue" as Queue
    component "Email Sender" as Email
    component "SMS Sender" as SMS
    component "Push Sender" as Push
    component "Telegram Sender" as Tele
  }

  ' =========================
  ' LAYER 4: STORAGE
  ' =========================
  package "Storage Layer" {
    database "Notification DB" as DB
  }

  ' =========================
  ' FLOW NỘI BỘ
  ' =========================
  API --> Controller
  Controller --> Core

  Core --> Rule
  Core --> Template
  Core --> Pref

  Core --> Queue

  Queue --> Email
  Queue --> SMS
  Queue --> Push
  Queue --> Tele

  Email --> DB
  SMS --> DB
  Push --> DB
  Tele --> DB
}

@enduml
4.Platfrom
@startuml
title PLATFORM - Notification Service Deployment

left to right direction

' =========================
' NOTIFICATION SERVICE
' =========================
rectangle "Notification Service" {
  component "API Gateway"
  component "Notification Core"
  component "Message Queue"
  database "Notification DB"
}

' =========================
' PLATFORM (CÔNG NGHỆ)
' =========================
rectangle "Platform Layer" {

  package "Backend Runtime" {
    component "NodeJS / Spring Boot"
  }

  package "Database" {
    database "MySQL / PostgreSQL"
  }

  package "Message Broker" {
    component "RabbitMQ / Kafka"
  }

  package "External Services" {
    component "SMTP Email Server"
    component "SMS Gateway"
    component "Firebase Push"
    component "Telegram API"
  }

  package "Infrastructure" {
    component "Docker"
    component "Cloud (AWS / GCP)"
  }

  package "Monitoring & Security" {
    component "Logging System"
    component "JWT Auth"
  }
}

' =========================
' MAPPING SERVICE -> PLATFORM
' =========================
"API Gateway" --> "NodeJS / Spring Boot"
"Notification Core" --> "NodeJS / Spring Boot"

"Notification DB" --> "MySQL / PostgreSQL"
"Message Queue" --> "RabbitMQ / Kafka"

"Notification Core" --> "SMTP Email Server"
"Notification Core" --> "SMS Gateway"
"Notification Core" --> "Firebase Push"
"Notification Core" --> "Telegram API"

"NodeJS / Spring Boot" --> "Docker"
"Docker" --> "Cloud (AWS / GCP)"

@enduml
