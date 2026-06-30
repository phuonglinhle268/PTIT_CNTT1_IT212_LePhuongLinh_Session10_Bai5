# Bài 5: KHỞI TẠO WORKFLOW SRS HOÀN CHỈNH

# 1. Đề bài

Khách hàng chỉ cung cấp yêu cầu sơ bộ:

> "Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, 
dựa trên lịch sử mua hàng của họ."

Nhiệm vụ là sử dụng AI để phân tích và xây dựng thành tài liệu SRS hoàn chỉnh.

# 2. Phân tích nghiệp vụ

## Mục tiêu

Xây dựng module **AI Product Recommendation** cho hệ thống Shop AI.

Khi người dùng đang xem một sản phẩm, hệ thống sẽ phân tích:

* sản phẩm hiện tại
* lịch sử mua hàng
* danh mục sản phẩm
* hành vi mua trước đây

để đề xuất những sản phẩm phù hợp nhất.

# 3. Input / Output

## Input

| Dữ liệu          | Mô tả                        |
| ---------------- | ---------------------------- |
| User ID          | Người đang đăng nhập         |
| Product ID       | Sản phẩm đang xem            |
| Purchase History | Danh sách đơn hàng trước đây |
| Product Catalog  | Danh sách sản phẩm hiện có   |

## Output

Danh sách sản phẩm gợi ý gồm:

* Product ID
* Product Name
* Price
* Category
* Recommendation Score
* Reason

Ví dụ

```text
1. Gateron Oil King Switch
Score: 95%

Reason:
Khách hàng đã mua Keychron Q1 và nhiều phụ kiện Linear Switch.
```

# 4. Luồng xử lý

## Logic

```text
Người dùng mở trang sản phẩm
            │
            ▼
Lấy Product ID hiện tại
            │
            ▼
Lấy User ID
            │
            ▼
Truy vấn lịch sử mua hàng
            │
            ▼
Lấy danh mục sản phẩm
            │
            ▼
Phân tích:

- sản phẩm đã mua
- danh mục
- thương hiệu
- switch type
- mức giá

            │
            ▼
Tính Recommendation Score
            │
            ▼
Sắp xếp giảm dần
            │
            ▼
Trả về Top 5 sản phẩm
```

# 5. Workflow Prompt

## Prompt 1 – Phân tích nghiệp vụ

```text
Đóng vai Business Analyst.

Khách hàng cung cấp yêu cầu:

"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, 
dựa trên lịch sử mua hàng của họ."

Hãy phân tích nghiệp vụ.

Xác định:

- Mục tiêu
- Actor
- Input
- Output
- Business Rules
- Assumptions
- Edge Cases
```

## Prompt 2 – Sinh Use Case

```text
Dựa trên kết quả phân tích trước đó,

hãy viết đầy đủ Use Case Description gồm:

- Use Case Name
- Description
- Primary Actor
- Preconditions
- Trigger
- Main Flow
- Alternative Flow
- Post Conditions
```

## Prompt 3 – Sinh Functional Requirements

```text
Dựa trên Use Case,

hãy tạo Functional Requirements.

Đánh số:

FR-01

FR-02

...

Mỗi Requirement phải rõ ràng và có thể kiểm thử.
```

## Prompt 4 – Sinh Data Dictionary

```text
Dựa trên Functional Requirements,

hãy tạo Data Dictionary sơ bộ.

Bao gồm:

Entity

Attribute

Data Type

Description

Primary Key

Foreign Key
```

# 6. Minh chứng hội thoại với AI

## User

```text
Đóng vai Business Analyst.

Khách hàng đưa ra yêu cầu:

"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, 
dựa trên lịch sử mua hàng của họ."

Hãy phân tích nghiệp vụ.
```

## AI

```text
Mục tiêu:

Tăng tỷ lệ chuyển đổi bằng cách đề xuất sản phẩm phù hợp.

Actor:

Khách hàng

Input:

User ID

Product ID

Purchase History

Product Catalog

Output:

Top sản phẩm được gợi ý.

Business Rules:

- Chỉ gợi ý sản phẩm còn hàng.

- Không gợi ý sản phẩm đã mua nếu không cho phép mua lại.

- Ưu tiên cùng danh mục.

- Ưu tiên cùng thương hiệu.

- Ưu tiên mức giá tương đương.
```

## User

```text
Hãy tạo Use Case Description.
```

## AI

```text
Use Case Name

Recommend Related Products

Primary Actor

Customer

Description

Hệ thống tự động gợi ý sản phẩm liên quan dựa trên lịch sử mua hàng.

Precondition

Khách hàng đã đăng nhập.

Trigger

Khách hàng mở trang chi tiết sản phẩm.

Main Flow

1. Người dùng mở sản phẩm.

2. Hệ thống lấy Product ID.

3. Hệ thống lấy Purchase History.

4. Hệ thống tính Recommendation Score.

5. Hệ thống trả về Top 5 sản phẩm.

Post Condition

Danh sách gợi ý được hiển thị.
```

## User

```text
Hãy tạo Functional Requirements.
```

## AI

```text
FR-01

Hệ thống phải lấy Product ID đang xem.

FR-02

Hệ thống phải lấy Purchase History.

FR-03

Hệ thống phải tính Recommendation Score.

FR-04

Hệ thống phải sắp xếp theo Score giảm dần.

FR-05

Hệ thống chỉ hiển thị tối đa 5 sản phẩm.

FR-06

Không hiển thị sản phẩm hết hàng.
```

## User

```text
Hãy tạo Data Dictionary.
```

## AI

```text
Entity:

Recommendation

Attribute:

recommendation_id

Type:

BIGINT

Description:

Mã gợi ý.

---------------------

Entity:

Recommendation

Attribute:

user_id

Type:

BIGINT

Description:

Người dùng.

---------------------

Entity:

Recommendation

Attribute:

product_id

Type:

BIGINT

Description:

Sản phẩm được đề xuất.

---------------------

Entity:

Recommendation

Attribute:

score

Type:

DOUBLE

Description:

Điểm đánh giá.

---------------------

Entity:

Recommendation

Attribute:

created_at

Type:

DATETIME

Description:

Thời điểm sinh gợi ý.
```

# 7. Kết quả SRS

## Use Case

* Recommend Related Products

## Functional Requirements

* FR-01: Lấy Product ID hiện tại.
* FR-02: Lấy lịch sử mua hàng của người dùng.
* FR-03: Phân tích mức độ liên quan giữa sản phẩm hiện tại và lịch sử mua hàng.
* FR-04: Tính Recommendation Score.
* FR-05: Chỉ gợi ý sản phẩm còn hàng.
* FR-06: Hiển thị tối đa 5 sản phẩm theo điểm giảm dần.

## Data Dictionary

| Entity         | Attribute         | Data Type | Description         |
| -------------- | ----------------- | --------- | ------------------- |
| Recommendation | recommendation_id | BIGINT    | Khóa chính          |
| Recommendation | user_id           | BIGINT    | Người dùng          |
| Recommendation | product_id        | BIGINT    | Sản phẩm được gợi ý |
| Recommendation | score             | DOUBLE    | Điểm gợi ý          |
| Recommendation | reason            | VARCHAR   | Lý do gợi ý         |
| Recommendation | created_at        | DATETIME  | Thời điểm tạo gợi ý |
