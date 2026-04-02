เอกสารอ้างอิงสำหรับการเชื่อมต่อ API

## Global Standards

### URL Prefix
Base URL สำหรับ API ทั้งหมดคือ `/api/v1`

---

## Table of Contents
- [Authentication](#authentication)
  - [Login](#api-login)
  - [Refresh Token](#api-refresh-token)
- [Protected Routes Overview](#protected-routes-overview)
  - [Search Product](#api-search-product)
  - [Product Detail](#api-product-detail)
  - [Cart Detail](#api-cart-detail)
  - [Add to Cart](#api-add-to-cart)
  - [Update Cart](#api-update-cart)
  - [Submit Order](#api-submit-order)
  - [Confirm Payment](#api-confirm-payment)
  - [Order Summary Detail](#api-order-summary-detail)

---

## Authentication
### API: Login
#### คำอธิบาย
สำหรับเข้าสู่ระบบ เพื่อรับ Access Token และตั้งค่า Refresh Token ลงใน Cookie (HttpOnly)

#### **Endpoint:** `/login`

#### **Method:** `POST`

#### Request

##### **Header**
| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |

##### **Body**

```json
{
   "username": "user_70",
   "password": "P@ssw0rd"
}
```

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |
| Set-Cookie  | refreshToken=`<refreshToken>` | เฉพาะในกรณีที่ Login สำเร็จ, HttpOnly  |

##### **Body**

```json
status code : 200 (ระบบจะทำการ Set-Cookie refreshToken (HttpOnly))
{
   "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWUsImlhdCI6MTUxNjIzOTAyMn0.wvoE0WbVm60w-MnAwbUC4NruJLDb3tJ8irc61DQCgnQ",
   "message": "Logged in successfully."
}
```

```json
status code : 400
{
   "error": "invalid_request",
   "message": "Both username and password are required."
}
```

```json
status code : 401
{
   "error": "invalid_credentials",
   "message": "Invalid email or password."
}
```

### API: Refresh Token
#### คำอธิบาย
สำหรับขอ Access Token ใหม่เมื่อ Token เดิมหมดอายุ โดยใช้ Refresh Token ที่ฝังอยู่ใน Cookie

#### **Endpoint:** `/refreshToken`

#### **Method:** `GET`

#### Request

##### **Header**
| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |
| Cookie  | refreshToken=`<refreshToken>` |  HttpOnly  |

##### **Body**

ไม่มี Body

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |
| Set-Cookie  | refreshToken=`<new_refreshToken>` | เฉพาะในกรณีที่ Refresh Token สำเร็จ, HttpOnly  |

##### **Body**

```json
status code : 200
{
   "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWUsImlhdCI6MTUxNjIzOTAyMn0.wvoE0WbVm60w-MnAwbUC4NruJLDb3tJ8irc61DQCgnQ",
   "message": "Access token refreshed successfully."
}
```

```json
status code : 401 (No Token)
{
   "error": "no_token",
   "message": "No refresh token found. Please log in again."
}
```

```json
status code : 401 (Invalid Token และระบบจะลบ Cookie refreshToken ออก)
{
   "error": "invalid_refresh_token",
   "message": "Refresh token is expired or invalid. Please log in again."
}
```

```json
status code : 500 (Generate Token Failed)
{
   "message": "Failed to generate token"
}
```

---

## Protected Routes Overview
Endpoints ในส่วนนี้จำเป็นต้องแนบ _**Header Authorization ทุกครั้ง**_

### Header Requirement:
```json
{
  "Authorization": "Bearer <access_token>"
}
```

---

### API: Search Product
#### คำอธิบาย
สำหรับค้นหารายการสินค้า

#### **Endpoint:** `/product`

#### **Method:** `GET`

#### Request

##### **Header**
| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |
| Authorization  | Bearer `<access_token>` | **_Required_** |
| Cookie  | refreshToken=`<refreshToken>` |  Optional, HttpOnly  |

**Query Params**

| Key    | Value   |
| ------ | ------- |
| q      | Bicycle |
| offset | 0       |
| limit  | 20      |

##### **Body**

ไม่มี Body

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |
| Cookie  | refreshToken=`<refreshToken>` | HttpOnly  |

##### **Body**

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


### API: Product Detail
#### คำอธิบาย
สำหรับแสดงข้อมูลของสินค้าชิ้นนั้น

#### **Endpoint:** `/product/:id`

> Example: /api/v1/product/1

#### **Method:** `GET`

#### Request

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |
| Authorization  | Bearer `<access_token>` | **_Required_** |
| Cookie  | refreshToken=`<refreshToken>` |  Optional, HttpOnly  |

##### **Body**

ไม่มี Body

#### Response

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |
| Cookie  | refreshToken=`<refreshToken>` | HttpOnly  |

##### **Body**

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


### API: Cart Detail
#### คำอธิบาย
สำหรับแสดงข้อมูลของตะกร้าสินค้า

#### URL: `/cart`

#### METHOD: `GET`

#### Request

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |
| Authorization  | Bearer `<access_token>` | **_Required_** |
| Cookie  | refreshToken=`<refreshToken>` |  Optional, HttpOnly  |

##### **Body**

ไม่มี Body

#### Response

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |
| Cookie  | refreshToken=`<refreshToken>` | HttpOnly  |

##### **Body**

```json
status code : 200 (กรณีทีไม่มีสินค้าในตะกร้า)
{
    "carts": [],
    "summary": {
        "total_price": 0,
        "total_price_thb": 0,
        "total_price_full_thb": 0,
        "receive_point": 0
    }
}
```

```json
status code : 200 (กรณีที่มีสินค้าในตะกร้า)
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

### API: Add to Cart
#### คำอธิบาย
สำหรับเพิ่มสินค้าลงตระกร้า

#### **Endpoint:** `/addCart`

#### **Method:** `PUT`

#### Request

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |
| Authorization  | Bearer `<access_token>` | **_Required_** |
| Cookie  | refreshToken=`<refreshToken>` |  Optional, HttpOnly  |

##### **Body**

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

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json | -    |
| Cookie  | refreshToken=`<refreshToken>` |  Optional, HttpOnly  |

##### **Body**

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


### API: Update Cart
#### คำอธิบาย
สำหรับอัปเดตข้อมูลสินค้าในตระกร้า

#### **Endpoint:** `/updateCart`

#### **Method:** `PUT`

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |
| Authorization  | Bearer `<access_token>` | **_Required_** |
| Cookie  | refreshToken=`<refreshToken>` |  Optional, HttpOnly  |

##### **Body**

```json
{
   "product_id": 1,
   "quantity": 2
}
```

| **Name**               | **Type** | **Description**         |
| ---------------------- | -------- | ----------------------- |
| product_id             | int      | รหัสสินค้า                 |
| quantity               | int      | จำนวนสินค้า               |

#### Response

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json | -    |
| Cookie  | refreshToken=`<refreshToken>` |  Optional, HttpOnly  |

##### **Body**

```json
status code : 200
{
    "carts": [
        {
            "id": 1,
            "user_id": 1,
            "product_id": 1,
            "quantity": 2,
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
        "total_price": 239.9,
        "total_price_thb": 8,629.19,
        "total_price_full_thb": 8,629.1943636,
        "receive_point": 86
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


### API: Submit Order
#### คำอธิบาย
สำหรับยืนยันการสั่งซื้อสินค้า โดยจะส่งข้อมูลสินค้าและที่อยู่ในการจัดส่ง

#### **Endpoint:** `/order`

#### **Method:** `POST`

#### Request

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |
| Authorization  | Bearer `<access_token>` | **_Required_** |
| Cookie  | refreshToken=`<refreshToken>` |  Optional, HttpOnly  |

##### **Body**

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

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json | -    |
| Cookie  | refreshToken=`<refreshToken>` |  Optional, HttpOnly  |

##### **Body**

```json
status code : 200
{
    "order_number": 2604029522070001,
}
```

| **Name** | **Type** | **Description** |
| -------- | -------- | --------------- |
| order_number | number      | รหัสคำสั่งซื้อ  |


### API: Confirm Payment
#### คำอธิบาย
สำหรับยืนยันการชำระเงิน โดยจะส่งข้อมูลหมายเลขของออเดอร์, OTP, และรหัสยืนยัน OTP เพื่อนำไปตัดเงินที่ธนาคารและส่งข้อมูลที่อยู่ในการจัดส่งให้กับทางขนส่งสินค้า

#### **Endpoint:** `/confirmPayment`

#### **Method:** `POST`

#### Request

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |
| Authorization  | Bearer `<access_token>` | **_Required_** |
| Cookie  | refreshToken=`<refreshToken>` |  Optional, HttpOnly  |

##### **Body**

```json
{
  "order_number": "2604029522070001",
  "otp": 124532,
  "ref_otp": "AXYZ"
}
```

| **Name** | **Type** | **Description**   |
| -------- | -------- | ----------------- |
| order_number | string   | รหัสคำสั่งซื้อ     |
| otp          | int      | One Time Password |
| ref_otp      | string   | รหัสยืนยัน OTP    |

#### Response

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |
| Cookie  | refreshToken=`<refreshToken>` |  Optional, HttpOnly  |

##### **Body**

```json
status code : 200
{
  "order_number": "2604029522070001",
  "payment_date": "2026-04-02T12:24:49.129923684+07:00",
  "shipping_method_id": 1,
  "tracking_number": "KR-385525357"
}
```

```json
status code : 404 (ในกรณีที่หา Order Number ไม่เจอ)
{
  "order_number": "Order not found",
}
```

| **Name**           | **Type** | **Description**            |
| ------------------ | -------- | -------------------------- |
| order_number       | string      | รหัสคำสั่งซื้อ         |
| payment_date       | int      | วันเวลาการชำระเงิน         |
| shipping_method_id | int      | หมายเลขช่องทางการส่งสินค้า |
| tracking_number    | string   | หมายเลขติดตามการส่งสินค้า  |


### API: Order Summary Detail
#### คำอธิบาย
สำหรับเรียกดูข้อมูลสรุปคำสั่งซื้อ โดยสามารถเลือกรูปแบบผลลัพธ์ (Response) ได้ 2 แบบคือ **JSON Data** หรือ **ไฟล์ PDF** ผ่านการระบุ Header `Accept`

#### **Endpoint:** `/order/:id/summary`

> Example: /api/v1/order/2604029522070001/summary

#### **Method:** `POST`


#### Request

##### URL Parameters

| **Name** | **Description** |
| :--- | :--- |
| id | _**Required**_ เลขที่คำสั่งซื้อ (Order Number) |

##### **Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  -  |
| Authorization  | Bearer `<access_token>` | **_Required_** |
| Cookie  | refreshToken=`<refreshToken>` |  Optional, HttpOnly  |
| Accept | `application/pdf`, `*/*` | หากต้องการผลลัพธ์เป็นไฟล์ **PDF** (Default) |
| Accept | `application/json` | หากต้องการผลลัพธ์เป็น **JSON** |

##### **Body**

ไม่มี Body

#### Response
API นี้มีการตอบกลับ 2 รูปแบบ ขึ้นอยู่กับ Header `Accept` ที่ส่งมา

##### 1. Case: Request JSON
**Condition:** ส่ง Header `Accept: application/json`

**Header**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/json |  ผลลัพธ์เป็น **JSON**  |
| Cookie  | refreshToken=`<refreshToken>` |  Optional, HttpOnly  |
| Accept | application/json | ผลลัพธ์เป็น **JSON** |

**Body**

```json
status code : 200
{
  "order_number": "2601079522001",
  "first_name": "John",
  "last_name": "Doe",
  "tracking_no": "KR-385525357",
  "shipping_method": "Kerry",
  "payment_method": "Credit Card / Debit Card",
  "products": [
    {
      "product_brand": "SportsFun",
      "product_name": "Balance Training Bicycle",
      "quantity": 2,
      "price_thb": 4314.6,
      "total_price_thb": 8629.2
    }
  ],
  "subtotal_price": 8629.2,
  "discount_price": 0,
  "total_price": 8679.2,
  "shipping_fee": 50,
  "burn_point": 0,
  "receiving_point": 0,
  "issued_date": "07-01-2026 12:24:49",
}
```

| **Name**           | **Type** | **Description**            |
| ------------------ | -------- | -------------------------- |
| order_number       | string   | รหัสคำสั่งซื้อ                  |
| first_name         | string   | ชื่อ                         |
| last_name          | string   | นามสกุล                     |
| tracking_no        | string   | หมายเลขติดตามการส่งสินค้า      |
| shipping_method    | string   | วิธีการส่งสินค้า                |
| payment_method     | string   | วิธีการส่งชำระเงิน             |
| products           | array    | รายการสินค้าที่สั่งซื้อ            |
| product_brand      | string   | ยี่ห้อสินค้า                    |
| product_name       | string   | ชื่อสินค้า                     |
| quantity           | int      | จำนวนสินค้า                  |
| price_thb          | decimal  | ราคาต่อสินค้า 1 ชิ้น(บาท)       |
| total_price_thb    | decimal  | ราคารวมของสินค้ารายการนั้น(บาท)|
| sub_total_price    | decimal  | ราคาของรายการสินค้าก่อนลด(บาท)|
| discount_price     | decimal  | ส่วนลด                      |
| total_price        | decimal  | ราคาสุทธิ                    |
| receiving_point    | int      | จำนวนพ้อยที่ได้รับ              |
| issued_date        | string   | วันเวลาที่ทำการสั่งซื้อ           |

##### 2. Case: Request PDF
**Condition:** ส่ง Header `Accept: application/pdf`, `*/*`, หรือไม่ส่ง (Empty)

**Header (Success: 200 OK)**

| Key    | Value   | Remark  |
| ------ | ------- | ------- |
| Content-Type  | application/pdf |  -  |
| Cookie  | refreshToken=`<refreshToken>` |  Optional, HttpOnly  |
| Content-Disposition | attachment; filename="Order_Summary_`<order_number>`.pdf" | ชื่อไฟล์ PDF |
| Accept | `application/pdf` | ผลลัพธ์เป็น **Binary Data ของไฟล์ PDF** |

**Body**

```
status code : 200
Binary Data ของไฟล์ PDF
```

```json
status code : Not Acceptable 406 (ในกรณีที่ส่ง Header Accept ที่ระบบไม่รองรับ (เช่น text/html))
(Empty)
```

```json
status code : 404 (ในกรณีที่ไม่พบเลขที่คำสั่งซื้อในระบบ)
{
  "error": "Order not found"
}
```
