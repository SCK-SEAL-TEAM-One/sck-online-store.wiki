# Order Number

## 1. Introduction
เอกสารฉบับนี้อธิบายข้อกำหนดและตรรกะทางธุรกิจ (Business Logic) สำหรับการสร้าง **"Order Number"** อัตโนมัติเมื่อมีการยืนยันคำสั่งซื้อ โดยระบบจะต้องสร้างรหัสที่มีความยาวคงที่และสื่อความหมายได้ตามโครงสร้างที่กำหนด

## 2. Data Structure Definition
Order Number จะต้องเป็น **BIGINT** (ตัวเลขล้วน) ความยาวรวม **16 หลัก**

**Format:** `YYMMDDPPSMUUUSEQ`

| Position | Field Name | Description | Length | Example |
| :--- | :--- | :--- | :---: | :--- |
| 1-2 | **YY** | ปี ค.ศ. (2 หลักท้าย) | 2 | `26` (2026) |
| 3-4 | **MM** | เดือน (01-12) | 2 | `01` (January) |
| 5-6 | **DD** | วันที่ (01-31) | 2 | `06` |
| 7-8 | **PP** | รหัสวิธีการชำระเงิน (Payment Method) | 2 | `95` |
| 9-10 | **SM** | รหัสวิธีการจัดส่ง (Shipping Method) | 2 | `22` |
| 11-13 | **UUU** | รหัสผู้ใช้ (User ID, zero-padded) | 3 | `005` |
| 14-16 | **SEQ** | ลำดับคำสั่งซื้อต่อผู้ใช้ต่อวัน (Running Number per User per Day) | 3 | `001` |

> **Migration Note (2026-03-17):** เปลี่ยนจาก 13 หลัก (String) เป็น 16 หลัก (BIGINT) เพื่อฝัง User ID และแก้ปัญหา Race Condition เมื่อ deploy หลาย pod
> - เพิ่ม **UUU** (User ID) 3 หลัก ทำให้ผู้ใช้คนละคนไม่มีทาง collision
> - เปลี่ยน SEQ เป็น **per-user per-day** พร้อมใช้ atomic sequence table (`order_sequences`) ทำให้ผู้ใช้คนเดียวกันก็ไม่ collision
> - Liquibase migration: `db/changelogs/004-fix-order-number-concurrency.yaml`

---

## 3. Functional Requirements

### 3.1 Date Generation (YYMMDD)
* **Source:** เวลาปัจจุบันของ Server (Server Time) ณ ขณะบันทึก Order
* **Timezone:** GMT+7 (Bangkok Time)
* **Format:**
    * `YY`: 2 หลักท้ายของปี ค.ศ.
    * `MM`: เลขเดือน 2 หลัก (Padding with '0')
    * `DD`: เลขวันที่ 2 หลัก (Padding with '0')

### 3.2 Payment Method Mapping (PP)
| Payment Type Selected | Code (PP) |
| :--- | :---: |
| Credit Card / Debit Card | **95** |
| Linepay | **98** |

### 3.3 Shipping Method Mapping (SM)
| Shipping Provider Selected | Code (SM) |
| :--- | :---: |
| Kerry Express | **22** |
| Thai Post (EMS) | **33** |
| Lineman | **44** |

### 3.4 User ID (UUU)
* **Range:** `001` - `999`
* **Formatting:** Left padding with zero (e.g., `001`, `015`, `100`)
* **Source:** `user_id` จากตาราง `users` (Primary Key)
* **Purpose:** ป้องกันการชนกันของ Order Number ระหว่างผู้ใช้คนละคน (different users can never collide)

### 3.5 Sequence Logic (SEQ)
* **Range:** `001` - `999`
* **Scope:** **Per User Per Day** — ผู้ใช้แต่ละคนมี sequence ของตัวเอง แยกกันตามวัน
* **Formatting:** Left padding with zero (e.g., `001`, `015`)
* **Reset Condition:**
    * รีเซ็ตเป็น `001` เมื่อ **ขึ้นวันใหม่** (Day Change)
    * *Note:* ลำดับรีเซ็ตทุกวัน สอดคล้องกับ YYMMDD ที่ขึ้นต้น Order Number
* **Concurrency Safety:**
    * ใช้ตาราง `order_sequences` (PK: `date_prefix`, `user_id`) กับคำสั่ง `INSERT ... ON DUPLICATE KEY UPDATE` เพื่อทำ atomic increment
    * ไม่ต้องใช้ retry loop — guaranteed unique ทุกครั้ง

---

## 4. Exception Handling

### 4.1 Invalid Input
* หาก PP หรือ SM ไม่ตรงกับ Mapping table:
    * **Action:** Return Error และห้ามสร้าง Order Number
    * **Error Code:** `ERR-ORD-GEN-01`

### 4.2 Invalid User ID
* หาก User ID < 1 หรือ > 999:
    * **Action:** Return Error และห้ามสร้าง Order Number
    * **Error Code:** `ERR-ORD-GEN-01`

### 4.3 Sequence Overflow (Critical Risk)
* **Condition:** หากลำดับถึง `999` สำหรับผู้ใช้คนนั้นในวันนั้นๆ แล้วมีคำสั่งซื้อถัดไปเข้ามา
* **Action:** ระงับการสร้าง Order และแจ้งเตือน Admin (Prevent duplicate/overflow)
* **Error Code:** `ERR-ORD-OVERFLOW`
* **Note:** เนื่องจาก SEQ เป็น per-user per-day ระบบรองรับได้ 999 ออเดอร์ต่อผู้ใช้ต่อวัน (เหลือเฟือสำหรับการใช้งานจริง)

---

## 5. Examples

| Scenario | Details | Result Order No. |
| :--- | :--- | :--- |
| **Case 1** | Date: 2026-01-06, Pay: Credit(95), Ship: Kerry(22), User: 5, Seq: 1 | `2601069522005001` |
| **Case 2** | Date: 2026-02-14, Pay: Linepay(98), Ship: Lineman(44), User: 12, Seq: 120 | `2602149844012120` |
| **Case 3** | Date: 2026-03-17, Pay: Credit(95), Ship: Thai Post(33), User: 1, Seq: 53 | `2603179533001053` |

---

## 6. Technical Implementation

### 6.1 Sequence Table
```sql
CREATE TABLE order_sequences (
  date_prefix CHAR(6) NOT NULL,
  user_id     INT     NOT NULL,
  current_seq INT     NOT NULL DEFAULT 0,
  PRIMARY KEY (date_prefix, user_id)
);
```

### 6.2 Atomic Increment
```sql
INSERT INTO order_sequences (year_prefix, user_id, current_seq)
VALUES (?, ?, LAST_INSERT_ID(1))
ON DUPLICATE KEY UPDATE current_seq = LAST_INSERT_ID(current_seq + 1);
-- result.LastInsertId() returns the new seq
```

### 6.3 Order Number Generation (Pure Arithmetic)
```
order_number = YYMMDD × 10^10 + PP × 10^8 + SM × 10^6 + UUU × 10^3 + SEQ
```

---

## 7. BA Notes / Open Issues
> **Resolved (2026-03-17):**
> ปัญหา Race Condition ที่เกิดจากการ deploy หลาย pod ได้รับการแก้ไขแล้วโดยการเปลี่ยนจาก:
> - ❌ `SELECT MAX(order_number)` → `INCREMENT` → `INSERT` (ชนกันได้เมื่อ 2 pods อ่านพร้อมกัน)
> - ✅ Atomic `INSERT ... ON DUPLICATE KEY UPDATE` บนตาราง `order_sequences` (guaranteed unique)
>
> **Capacity:**
> - รองรับ **999 ออเดอร์ต่อผู้ใช้ต่อวัน** (เหลือเฟือสำหรับการใช้งานจริง)
> - รองรับ **999 ผู้ใช้** (User ID 001-999)
