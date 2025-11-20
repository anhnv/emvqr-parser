# Cấu Trúc Dữ Liệu EMVQR

## Tổng Quan

EMVQR sử dụng định dạng **TLV (Tag-Length-Value)** để tổ chức dữ liệu. Mỗi field trong QR code được biểu diễn theo format cố định, cho phép parse và validate dễ dàng.

## 1. Format TLV (Tag-Length-Value)

### Cấu Trúc Cơ Bản

```
IDLLVVVV...VV
│ │ └──────── Value (Variable length)
│ └────────── Length (2 digits, decimal)
└──────────── ID/Tag (2 digits, decimal)
```

### Ví Dụ

```
000201
│ │ └─ Value: "01"
│ └─── Length: 02 (2 characters)
└───── ID: 00 (Payload Format Indicator)
```

```
52045814
│ │ └──── Value: "5814"
│ └────── Length: 04 (4 characters)
└──────── ID: 52 (Merchant Category Code)
```

### Đặc Điểm

1. **ID (Tag)**: Luôn là 2 chữ số thập phân (00-99)
2. **Length**: Luôn là 2 chữ số thập phân, biểu thị độ dài của Value
3. **Value**: Có độ dài variable, được xác định bởi trường Length
4. **Value có thể chứa nested TLV**: Một số field (như Merchant Account Info) chứa các TLV con bên trong

## 2. Cấu Trúc Phân Cấp (Hierarchical Structure)

### Level 0: Root Level

```
QR Code String
├── ID 00: Payload Format Indicator
├── ID 01: Point of Initiation Method
├── ID 02-51: Merchant Account Information (có thể chứa sub-fields)
├── ID 52-61: Transaction Information
├── ID 62: Additional Data Field Template (có thể chứa sub-fields)
├── ID 63: CRC
├── ID 64: Merchant Information - Language Template
└── ID 65-99: RFU/Unreserved Templates
```

### Level 1: Sub-Fields (Nested Data)

Một số field chứa nested data bên trong:

```
ID 28 (Merchant Account Information)
  ├── Sub-ID 00: Globally Unique Identifier
  ├── Sub-ID 01: Payment Network Specific Data (e.g., Bank Code)
  ├── Sub-ID 02: Payment Network Specific Data
  ├── ...
  └── Sub-ID 99: Payment Network Specific Data

ID 62 (Additional Data Field Template)
  ├── Sub-ID 00: Globally Unique Identifier (optional)
  ├── Sub-ID 01: Bill Number
  ├── Sub-ID 02: Mobile Number
  ├── Sub-ID 03: Store Label
  ├── ...
  └── Sub-ID 99: Payment System Specific Templates
```

### Ví Dụ Nested Structure

```
28620011ph.ppmi.p2m0111GXCHPHM2XXX032121702000054698716099
│ │ └──────────────────────────────────────────────────────── Value (nested TLV)
│ └────────────────────────────────────────────────────────── Length: 62
└──────────────────────────────────────────────────────────── ID: 28

Nested Value được parse thành:
  0011ph.ppmi.p2m          → Sub-ID: 00, Length: 11, Value: "ph.ppmi.p2m"
  0111GXCHPHM2XXX          → Sub-ID: 01, Length: 11, Value: "GXCHPHM2XXX"
  032121702000054698716099 → Sub-ID: 03, Length: 21, Value: "217020000054698716099"
```

## 3. Field ID Ranges và Ý Nghĩa

### Root Level Fields

| ID Range | Tên | Mô Tả | Nested |
|----------|-----|-------|--------|
| 00 | Payload Format Indicator | Phiên bản format (luôn là "01") | Không |
| 01 | Point of Initiation Method | Phương thức khởi tạo (11=static, 12=dynamic) | Không |
| 02-51 | Merchant Account Information | Thông tin tài khoản merchant | **Có** |
| 52 | Merchant Category Code | Mã loại hình kinh doanh (MCC) | Không |
| 53 | Transaction Currency | Mã tiền tệ (ISO 4217 numeric) | Không |
| 54 | Transaction Amount | Số tiền giao dịch (optional) | Không |
| 55 | Tip or Convenience Indicator | Chỉ thị phí tiện lợi | Không |
| 56 | Value of Convenience Fee Fixed | Phí cố định | Không |
| 57 | Value of Convenience Fee Percentage | Phí theo % | Không |
| 58 | Country Code | Mã quốc gia (ISO 3166-1 alpha-2) | Không |
| 59 | Merchant Name | Tên merchant | Không |
| 60 | Merchant City | Thành phố merchant | Không |
| 61 | Postal Code | Mã bưu chính (optional) | Không |
| 62 | Additional Data Field Template | Dữ liệu bổ sung | **Có** |
| 63 | CRC | Checksum (CRC16-CCITT) | Không |
| 64 | Merchant Information (Language) | Thông tin đa ngôn ngữ | **Có** |
| 65-79 | RFU for EMVCo | Reserved for future use | Varies |
| 80-99 | Unreserved Templates | Templates không reserve | Varies |

### Sub-Field IDs cho Merchant Account (ID 02-51)

| Sub-ID | Tên | Mô Tả |
|--------|-----|-------|
| 00 | Globally Unique Identifier | Định danh global (e.g., "ph.ppmi.p2m") |
| 01-99 | Payment Network Specific | Dữ liệu cụ thể của mạng thanh toán |

**Ví dụ cho Philippines QR PH (ph.ppmi.p2m):**
- Sub-ID 01: Bank Code (e.g., "GXCHPHM2XXX")
- Sub-ID 03: Bank Account Number
- Sub-ID 05: Bank Branch Code

### Sub-Field IDs cho Additional Data (ID 62)

#### Standard (Non-Custom) Additional Data

| Sub-ID | Tên | Mô Tả |
|--------|-----|-------|
| 01 | Bill Number | Số hóa đơn |
| 02 | Mobile Number | Số điện thoại |
| 03 | Store Label | Mã cửa hàng |
| 04 | Loyalty Number | Số thẻ thành viên |
| 05 | Reference Label | Mã tham chiếu |
| 06 | Customer Label | Mã khách hàng |
| 07 | Terminal Label | Mã terminal |
| 08 | Purpose of Transaction | Mục đích giao dịch |
| 09 | Additional Consumer Data Request | Yêu cầu dữ liệu khách hàng |
| 10-49 | RFU for EMVCo | Reserved |
| 50-99 | Payment System Specific | Cụ thể theo hệ thống |

#### Custom Additional Data

Nếu Sub-ID 00 tồn tại (Globally Unique Identifier), các sub-field khác sẽ theo schema của hệ thống đó.

```
Ví dụ: ID 62 với Sub-ID 00 = "ph.ppmi.qrph"
  → Các Sub-ID 01-99 theo schema của QR PH
  → Sub-ID 03, 05, 07 là "Additional Data Field" (custom)
```

## 4. Data Types và Interfaces

### ParsedQR Interface

```typescript
interface ParsedQR {
  [key: string]: DataObject;
}
```

Đại diện cho toàn bộ QR code đã được parse, với key là ID (string) và value là DataObject.

**Ví dụ:**
```typescript
{
  "00": { id: "00", name: "Payload Format Indicator", len: 2, data: "01" },
  "01": { id: "01", name: "Point of Initiation Method", len: 2, data: "11" },
  "28": {
    id: "28",
    name: "Merchant Account Information",
    len: 62,
    data: {
      "00": { id: "00", name: "Globally Unique Identifier", len: 11, data: "ph.ppmi.p2m" },
      "01": { id: "01", name: "Context Specific Data", len: 11, data: "GXCHPHM2XXX" }
    }
  },
  "63": { id: "63", name: "CRC", len: 4, data: "9EE7" }
}
```

### DataObject Interface

```typescript
interface DataObject {
  id: string;           // Field ID (2 digits)
  name: string;         // Tên field từ schema
  len: number;          // Độ dài value
  data: string | NestedData;  // Value hoặc nested object
}
```

### NestedData Interface

```typescript
interface NestedData {
  [key: string]: DataObject;
}
```

Tương tự ParsedQR nhưng dùng cho sub-fields.

### Schema Interface

```typescript
interface Schema {
  [key: string]: {
    name: string;
    schema?: Schema;  // Optional nested schema
  };
}
```

## 5. Quy Tắc Xác Định Nested Data

Theo code trong `src/emvqr.ts:111-114`, một field được coi là có nested data nếu:

```typescript
const isSubDataId = (id: string) => {
  const intId = parseInt(id, 10);
  return (intId >= 2 && intId <= 51) ||  // Merchant Account Info
         intId === 62 ||                   // Additional Data
         intId === 64 ||                   // Language Template
         (intId >= 65 && intId <= 99);    // RFU/Unreserved
};
```

## 6. Custom vs Standard Payment

### Standard Payment
Không có Globally Unique Identifier trong Additional Data (ID 62).

```
ID 62 (Additional Data)
  ├── Sub-ID 05: Reference Label
  ├── Sub-ID 07: Terminal Label
  └── Sub-ID 08: Purpose of Transaction
```

### Custom Payment
Có Globally Unique Identifier (Sub-ID 00) trong Additional Data.

```
ID 62 (Additional Data)
  ├── Sub-ID 00: Globally Unique Identifier = "ph.ppmi.qrph"
  ├── Sub-ID 03: Additional Data Field (custom meaning)
  ├── Sub-ID 05: Additional Data Field (custom meaning)
  └── Sub-ID 07: Additional Data Field (custom meaning)
```

**Logic phát hiện** (từ `src/emvqr.ts:74-81`):
```typescript
if (tagId === '62' && id === '00') {
  custom = true;  // Có Sub-ID 00 trong ID 62 → Custom payment
}
```

## 7. Ví Dụ Cấu Trúc Đầy Đủ

### QR String
```
00020101021128620011ph.ppmi.p2m0111GXCHPHM2XXX032121702000005469871609905030005204581453036085802PH5917S and R MBTC 91826006Taguig6104163062650012ph.ppmi.qrph0308SRSU002005212170500000669901340940708GEN0035163049EE7
```

### Phân Tích TLV

```
000201                   → ID:00, Len:02, Value:"01"
010211                   → ID:01, Len:02, Value:"11"
28620011ph.ppmi.p2m...   → ID:28, Len:62, Value:(nested)
52045814                 → ID:52, Len:04, Value:"5814"
5303608                  → ID:53, Len:03, Value:"608"
5802PH                   → ID:58, Len:02, Value:"PH"
5917S and R MBTC 9182    → ID:59, Len:17, Value:"S and R MBTC 9182"
6006Taguig               → ID:60, Len:06, Value:"Taguig"
61041630                 → ID:61, Len:04, Value:"1630"
62650012ph.ppmi.qrph...  → ID:62, Len:65, Value:(nested)
63049EE7                 → ID:63, Len:04, Value:"9EE7"
```

### Parsed Object Structure

```
ParsedQR {
  "00": DataObject { Simple field },
  "01": DataObject { Simple field },
  "28": DataObject {
    data: NestedData {
      "00": DataObject,
      "01": DataObject,
      "03": DataObject,
      "05": DataObject
    }
  },
  "52": DataObject { Simple field },
  "53": DataObject { Simple field },
  "58": DataObject { Simple field },
  "59": DataObject { Simple field },
  "60": DataObject { Simple field },
  "61": DataObject { Simple field },
  "62": DataObject {
    data: NestedData {
      "00": DataObject,
      "03": DataObject,
      "05": DataObject,
      "07": DataObject
    }
  },
  "63": DataObject { Simple field }
}
```

## 8. Độ Dài Tối Đa

| Thành Phần | Độ Dài Tối Đa |
|------------|---------------|
| Field ID | 2 characters (fixed) |
| Length | 2 characters (fixed) → max value 99 |
| Value | 99 characters |
| Total QR | Không giới hạn chính thức, thực tế ~512-1024 chars |

## 9. Validation Rules

### 1. Length Consistency
```
Extracted Length MUST equal actual data length
```

### 2. Required Fields
```
- ID 00: Payload Format Indicator
- ID 01: Point of Initiation Method
- ID 52: Merchant Category Code
- ID 53: Transaction Currency
- ID 58: Country Code
- ID 59: Merchant Name
- ID 60: Merchant City
- ID 63: CRC
```

### 3. Field Order
```
Fields SHOULD be ordered by ID (00, 01, ..., 63)
ID 63 (CRC) MUST be the last field
```

### 4. CRC Validation
```
Computed CRC of (entire string - last 4 chars)
MUST equal last 4 characters
```

## Tham Khảo

- [Tài Liệu Chính](./README.md)
- [Thuật Toán Giải Mã](./thuat-toan-giai-ma.md)
- [Thuật Toán Mã Hóa](./thuat-toan-ma-hoa.md)
- [EMVCo Official Specification](https://www.emvco.com/specifications/)
