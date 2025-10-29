## API Search Product

### คำอธิบาย

สำหรับไว้ค้นหารายการสินค้า

### URL: /api/v1/product

### METHOD: GET

### Query Params

| key    | Value   |
| ------ | ------- |
| q      | Bicycle |
| offset | 0       |
| limit  | 20      |

#### Response

##### Header

Content-Type: application/json

##### Body

```json
status code : 200
{
    "total": 2,
    "products": [
        {
            "id": 1,
            "product_name": "Balance Training Bicycle",
            "product_price": 119.95,
            "product_price_thb": 4314.6,
            "product_price_full_thb": 4314.597182,
            "product_image": "/Balance_Training_Bicycle.png"
        },
        {
            "id": 2,
            "product_name": "43 Piece dinner Set",
            "product_price": 12.95,
            "product_price_thb": 465.81,
            "product_price_full_thb": 465.811034,
            "product_image": "/43_Piece_dinner_Set.png"
        }
    ]
}
```

| **Name**               | **Type** | **Description**                     |
| ---------------------- | -------- | ----------------------------------- |
| total                  | int      | จำนวนสินค้า                         |
| id                     | int      | รหัสสินค้า                          |
| product_name           | string   | ชื่อสินค้า                          |
| product_price          | decimal  | ราคาสินค้า                          |
| product_price_thb      | decimal  | ราคาสินค้า(บาท)                     |
| product_price_full_thb | decimal  | ราคาสินค้า(บาท) จุดทศนิยม 6 ตำแหน่ง |
| product_image          | string   | รูปภาพสินค้า                        |

## API: Product Detail

### คำอธิบาย

สำหรับแสดงข้อมูลของสินค้าชิ้นนั้น

### URL: /api/v1/product/:id

> Example: /api/v1/product/1

### METHOD: GET

#### Request

##### Header

```json
{
  "Accept": "application/json"
}
```

#### Response

##### Body

```json
status code : 200
{
      "id": 1,
      "product_name": "Balance Training Bicycle",
      "product_price": 119.95,
      "product_price_thb": 4314.6,
      "product_price_full_thb": 4314.597182,
      "product_image": "/Balance_Training_Bicycle.png"
}
```

| **Name**               | **Type** | **Description**                     |
| ---------------------- | -------- | ----------------------------------- |
| id                     | int      | รหัสสินค้า                          |
| product_name           | string   | ชื่อสินค้า                          |
| product_price          | decimal  | ราคาสินค้า                          |
| product_price_thb      | decimal  | ราคาสินค้า(บาท)                     |
| product_price_full_thb | decimal  | ราคาสินค้า(บาท) จุดทศนิยม 6 ตำแหน่ง |
| product_quantity       | int      | จำนวนสินค้า                         |
| product_brand          | string   | ยี่ห้อสินค้า                        |
| product_image          | string   | รูปภาพสินค้า                        |

## API : Add to Card

### คำอธิบาย

เพิ่มสินค้าลงตระกร้า

### URL : /api/v1/addCart

### METHOD: PUT

#### Request

##### Header

| key    | Value   |
| ------ | ------- |
| Content-Type  | application/json |
| uid | 1       |

##### Body

```json
{
   "product_id": 1,
   "quantity": 1
}
```

| **Name**               | **Type** | **Description**         |
| ---------------------- | -------- | ----------------------- |
| product_id             | int      | รหัสสินค้า                 |
| quantity               | int      | จำนวนสินค้า               |

#### Response

##### Header

| key    | Value   |
| ------ | ------- |
| Content-Type  | application/json |

##### Body

```json
status code : 200
{
    "carts": [
        {
            "id": 1,
            "user_id": 1,
            "product_id": 1,
            "quantity": 1,
            "product_name": "Balance Training Bicycle",
            "product_price": 119.95,
            "product_price_thb": 4314.6,
            "product_price_full_thb": 4314.597182,
            "product_image": "/Balance_Training_Bicycle.png",
            "stock": 100,
            "product_brand": "SportsFun"
        }
    ],
    "summary": {
        "total_price": 119.95,
        "total_price_thb": 4314.6,
        "total_price_full_thb": 4314.597182,
        "receive_point": 43
    }
}
```

| **Name**               | **Type** | **Description**                     |
| ---------------------- | -------- | ----------------------------------- |
| carts                  | object   | ตะกร้าสินค้า                        |
| user_id                | int      | รหัสผู้ใช้งาน                    |
| product_id             | int      | รหัสสินค้า                        |
| quantity               | int      | จำนวนสินค้า                         |
| product_name           | string   | ชื่อสินค้า                          |
| product_price          | decimal  | ราคาสินค้า                          |
| product_price_thb      | decimal  | ราคาสินค้า(บาท)                     |
| product_price_full_thb | decimal  | ราคาสินค้า(บาท) จุดทศนิยม 6 ตำแหน่ง |
| product_image          | string   | รูปภาพสินค้า                        |
| stock                  | int      | จำนวนสินค้าในสต๊อก                  |
| product_brand          | string   | ยี่ห้อสินค้า                        |
| summary                | object   | ตะกร้าสินค้า                        |
| total_price            | decimal  | ราคาสุทธิ                           |
| total_price_thb        | decimal  | ราคาสุทธิ(บาท)                      |
| total_price_full_thb   | decimal  | ราคาสุทธิ(บาท) จุดทศนิยม 6 ตำแหน่ง  |
| receive_point          | int      | จำนวนพ้อยที่ได้รับ                  |


## API : Submit Order

### คำอธิบาย

ยืนยันการสั่งซื้อสินค้า โดยจะส่งข้อมูลสินค้าและที่อยู่ในการจัดส่ง

### URL : /api/v1/order

### METHOD: POST

#### Request

##### Header

| key    | Value   |
| ------ | ------- |
| Content-Type  | application/json |
| uid | 1       |

##### Body

```json
{
  "cart": [
    {
      "product_id": 1,
      "quantity": 1
    }
  ],
  "burn_point": 0,
  "sub_total_price": 4314.6,
  "discount_price": 0,
  "total_price": 4364.6,
  "shipping_method_id": 1,
  "shipping_address": "189/413 หมู่ 2",
  "shipping_sub_district": "แพรกษาใหม่",
  "shipping_district": "เมืองสมุทรปราการ",
  "shipping_province": "สมุทรปราการ",
  "shipping_zip_code": "10280",
  "recipient_first_name": "พงศกร",
  "recipient_last_name": "รุ่งเรืองทรัพย์",
  "recipient_phone_number": "090912799",
  "payment_method_id": 1,
  "payment_information": {
    "card_name": "พงศกร รุ่งเรืองทรัพย์",
    "card_number": "4719 7005 9159 0995",
    "expire_date": "02/26",
    "cvv": "75"
  }
}
```

| **Name**               | **Type** | **Description**         |
| ---------------------- | -------- | ----------------------- |
| cart                   | object   | ตะกร้าสินค้า            |
| product_id             | int      | รหัสสินค้า       |
| quantity               | int      | จำนวนสินค้า             |
| burn_point             | int      | จำนวนพ้อยที่ใช้         |
| sub_total_price        | decimal  | ราคาก่อนลด              |
| discount_price         | decimal  | ส่วนลด                  |
| total_price            | decimal  | ราคาสุทธิ               |
| shipping_method        | string   | วิธีการจัดส่ง           |
| shipping_address       | string   | ที่อยู่                 |
| shipping_sub_district  | string   | ตำบล                    |
| shipping_district      | string   | อำเภอ                   |
| shipping_province      | string   | จังหวัด                 |
| shipping_zip_code      | string   | รหัสไปรษณีย์            |
| recipient_first_name   | string   | ชื่อผู้รับ              |
| recipient_last_name    | string   | นามสกุลผู้รับ           |
| recipient_phone_number | string   | เบอร์โทรศัพท์           |
| payment_method_id      | int      | ประเภทการจ่ายเงิน       |
| payment_information    | object   | รายละเอียดการชำระเงิน   |
| card_name              | string   | ชื่อผู้ถือบัตร          |
| card_number            | string   | หมายเลขบัตร             |
| expire_date            | string   | วันหมดอายุของบัตร       |
| cvv                    | string   | Card Verification Value |

#### Response

##### Header

| key    | Value   |
| ------ | ------- |
| Content-Type  | application/json |

##### Body

```json
status code : 200
{
    "order_id": 1,
}
```

| **Name** | **Type** | **Description** |
| -------- | -------- | --------------- |
| order_id | int      | รหัสคำสั่งซื้อ  |

## API : Confirm Payment

### คำอธิบาย

ยืนยันการชำระเงิน โดยจะส่งข้อมูลหมายเลขของออเดอร์, OTP, และรหัสยืนยัน OTP เพื่อนำไปตัดเงินที่ธนาคารและส่งข้อมูลที่อยู่ในการจัดส่งให้กับทางขนส่งสินค้า

### URL : /api/v1/confirmPayment

### METHOD: POST

#### Request

##### Header

| key    | Value   |
| ------ | ------- |
| Content-Type  | application/json |
| uid | 1       |

##### Body

```json
{
  "order_id": 1,
  "otp": 124532,
  "ref_otp": "AXYZ"
}
```

| **Name** | **Type** | **Description**   |
| -------- | -------- | ----------------- |
| order_id | int      | รหัสคำสั่งซื้อ|
| otp      | int      | One Time Password |
| ref_otp  | string   | รหัสยืนยัน OTP    |

#### Response

##### Header

| key    | Value   |
| ------ | ------- |
| Content-Type  | application/json |

##### Body

```json
// Success (status code: 200)
{
  "order_id": 1,
  "payment_date": "2024-04-03T12:24:49.129923684+07:00",
  "shipping_method_id": 1,
  "tracking_number": "KR-385525357"
}
```

| **Name**           | **Type** | **Description**            |
| ------------------ | -------- | -------------------------- |
| order_id           | int      | รหัสคำสั่งซื้อ         |
| payment_date       | int      | วันเวลาการชำระเงิน         |
| shipping_method_id | int      | หมายเลขช่องทางการส่งสินค้า |
| tracking_number    | string   | หมายเลขติดตามการส่งสินค้า  |
