# Order Number

## 1. Introduction
เอกสารฉบับนี้อธิบายข้อกำหนดและตรรกะทางธุรกิจ (Business Logic) สำหรับการสร้าง **"Order Number"** อัตโนมัติเมื่อมีการยืนยันคำสั่งซื้อ โดยระบบจะต้องสร้างรหัสที่มีความยาวคงที่และสื่อความหมายได้ตามโครงสร้างที่กำหนด

## 2. Data Structure Definition
Order Number จะต้องเป็น **String** (ตัวเลขล้วน) ความยาวรวม **13 ตัวอักษร**

**Format:** `YYMMDDPPSMSEQ`

| Position | Field Name | Description | Length | Example |
| :--- | :--- | :--- | :---: | :--- |
| 1-2 | **YY** | ปี ค.ศ. (2 หลักท้าย) | 2 | `26` (2026) |
| 3-4 | **MM** | เดือน (01-12) | 2 | `01` (January) |
| 5-6 | **DD** | วันที่ (01-31) | 2 | `06` |
| 7-8 | **PP** | รหัสวิธีการชำระเงิน (Payment Method) | 2 | `95` |
| 9-10 | **SM** | รหัสวิธีการจัดส่ง (Shipping Method) | 2 | `22` |
| 11-13 | **SEQ** | ลำดับคำสั่งซื้อ (Running Number) | 3 | `001` |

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

### 3.4 Sequence Logic (SEQ)
* **Range:** `001` - `999`
* **Formatting:** Left padding with zero (e.g., `001`, `015`)
* **Reset Condition:**
    * รีเซ็ตเป็น `001` เมื่อ **ขึ้นปีใหม่** (Year Change)
    * *Note:* ลำดับรันต่อเนื่องทั้งปี ไม่รีเซ็ตรายเดือนหรือรายวัน

---

## 4. Exception Handling

### 4.1 Invalid Input
* หาก PP หรือ SM ไม่ตรงกับ Mapping table:
    * **Action:** Return Error และห้ามสร้าง Order Number
    * **Error Code:** `ERR-ORD-GEN-01`

### 4.2 Sequence Overflow (Critical Risk)
* **Condition:** หากลำดับถึง `999` ในปีนั้นๆ แล้วมีคำสั่งซื้อถัดไปเข้ามา
* **Action:** ระงับการสร้าง Order และแจ้งเตือน Admin (Prevent duplicate/overflow)
* **Error Code:** `ERR-ORD-OVERFLOW`

---

## 5. Examples

| Scenario | Details | Result Order No. |
| :--- | :--- | :--- |
| **Case 1** | Date: 2026-01-06, Pay: Credit(95), Ship: Kerry(22), Seq: 5 | `2601069522005` |
| **Case 2** | Date: 2026-02-14, Pay: Linepay(98), Ship: Lineman(44), Seq: 120 | `2602149844120` |

---

## 6. BA Notes / Open Issues
> **Critical Concern:**
> เงื่อนไข **SEQ 3 หลัก (001-999)** และ **Reset รายปี** จะรองรับได้เพียง 999 ออเดอร์ต่อปี
> **Recommendation:**
> * หากธุรกิจมียอดขายมากกว่า 3 ออเดอร์/วัน ควรเปลี่ยนเงื่อนไขเป็น **Reset รายวัน**
> * หรือขยาย SEQ เป็น 6 หลัก หากต้องการ Reset รายปี