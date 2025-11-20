# Tài Liệu Kỹ Thuật EMVQR Parser

## Tổng Quan

EMVQR Parser là một thư viện JavaScript/TypeScript để parse và tạo mã QR thanh toán theo tiêu chuẩn EMV QR Code Specification for Payment Systems - Merchant-Presented Mode.

## Mục Lục Tài Liệu

### 1. [Cấu Trúc Dữ Liệu](./cau-truc-du-lieu.md)
Mô tả chi tiết cấu trúc dữ liệu của EMVQR code, bao gồm:
- Format TLV (Tag-Length-Value)
- Các loại field và ID ranges
- Schema mapping
- Cấu trúc phân cấp (Hierarchical structure)

### 2. [Thuật Toán Giải Mã (Decode)](./thuat-toan-giai-ma.md)
Chi tiết thuật toán đọc và parse QR code EMVQR, bao gồm:
- Quy trình validate checksum
- Thuật toán parse đệ quy
- Xử lý nested data
- Custom vs Standard payment

### 3. [Thuật Toán Mã Hóa (Encode)](./thuat-toan-ma-hoa.md)
Chi tiết thuật toán tạo QR code EMVQR từ dữ liệu, bao gồm:
- Build payload object
- Convert sang QR text format
- Tính toán và thêm checksum

### 4. [CRC16 Checksum](./crc16-checksum.md)
Giải thích chi tiết về thuật toán CRC16 để verify tính toàn vẹn dữ liệu

### 5. [Ví Dụ và Use Cases](./vi-du.md)
Các ví dụ thực tế và use cases phổ biến

## Kiến Trúc Tổng Thể

```
┌─────────────────────────────────────────────────────┐
│                   EMVQR Parser                      │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌──────────────┐              ┌──────────────┐    │
│  │   DECODE     │              │   ENCODE     │    │
│  │  (Parse QR)  │              │ (Generate QR)│    │
│  └──────┬───────┘              └──────┬───────┘    │
│         │                             │            │
│         ▼                             ▼            │
│  ┌──────────────┐              ┌──────────────┐    │
│  │   Validate   │              │Build Payload │    │
│  │   Checksum   │              │    Object    │    │
│  └──────┬───────┘              └──────┬───────┘    │
│         │                             │            │
│         ▼                             ▼            │
│  ┌──────────────┐              ┌──────────────┐    │
│  │Parse TLV     │              │Convert to    │    │
│  │Format        │              │TLV Format    │    │
│  └──────┬───────┘              └──────┬───────┘    │
│         │                             │            │
│         ▼                             ▼            │
│  ┌──────────────┐              ┌──────────────┐    │
│  │  Map Schema  │              │   Compute    │    │
│  │   & Build    │              │   CRC16      │    │
│  │   Object     │              │  Checksum    │    │
│  └──────────────┘              └──────────────┘    │
│                                                     │
├─────────────────────────────────────────────────────┤
│              Shared Components                      │
│  ┌──────────────┐  ┌──────────────┐               │
│  │   Schema     │  │  CRC Module  │               │
│  │   Mapping    │  │              │               │
│  └──────────────┘  └──────────────┘               │
└─────────────────────────────────────────────────────┘
```

## Các Thành Phần Chính

### 1. Core Module (`src/core.ts`)
Định nghĩa các interface và type cơ bản:
- `ParsedQR`: Kết quả parse QR code
- `NestedData`: Dữ liệu lồng nhau
- `Schema`: Cấu trúc schema
- `DataObject`: Object đại diện cho một field

### 2. EMVQR Module (`src/emvqr.ts`)
Module chính xử lý decode:
- `decodeQrData()`: Function chính để decode QR string
- `validate()`: Kiểm tra checksum
- `read()`: Parse đệ quy các field
- `readSubData()`: Parse nested fields
- `isSubDataId()`: Kiểm tra field có chứa sub-data

### 3. QR Generator Module (`src/qr-generator.ts`)
Module xử lý encode:
- `generateEmvcoQrText()`: Function chính để generate QR string
- `convertPayloadToValidQrText()`: Convert object sang TLV format
- `parseMerchantAccountInformation()`: Parse merchant info
- `parseConvenienceFeeIndicator()`: Parse convenience fee

### 4. CRC Module (`src/crc.ts`)
Tính toán checksum:
- `computeCRC()`: Tính CRC16 checksum

### 5. Schema Module (`src/schema.ts`)
Quản lý mapping giữa ID và tên field:
- `getTag()`: Lấy thông tin tag từ ID
- `getSubTag()`: Lấy thông tin sub-tag
- `getCustomTag()`: Lấy tag cho custom payment
- `getCustomSubtag()`: Lấy sub-tag cho custom payment

## Đặc Điểm Kỹ Thuật

### Format Dữ Liệu: TLV (Tag-Length-Value)
```
IDLLVVVV...
│ │ └─ Value (Variable length)
│ └─── Length (2 digits)
└───── ID/Tag (2 digits)
```

### Field ID Ranges
- **00-01**: Metadata (version, point of initiation)
- **02-51**: Merchant Account Information
- **52-61**: Transaction information
- **62**: Additional Data Field Template
- **63**: CRC
- **64**: Merchant Information (Language Template)
- **65-79**: RFU (Reserved for EMVCo)
- **80-99**: Unreserved Templates

### Checksum
- Sử dụng thuật toán CRC16-CCITT
- Polynomial: 0x1021
- Initial value: 0xFFFF
- Độ dài: 4 ký tự hex

## Quy Trình Xử Lý

### Decode (Parse)
```
QR String → Validate CRC → Parse TLV → Map Schema → Parsed Object
```

### Encode (Generate)
```
Input Data → Build Payload → Sort & Format → Compute CRC → QR String
```

## Tham Khảo

- [EMVCo QR Code Specification](https://www.emvco.com/specifications/)
- [Cấu Trúc Dữ Liệu Chi Tiết](./cau-truc-du-lieu.md)
- [Thuật Toán Giải Mã](./thuat-toan-giai-ma.md)
- [Thuật Toán Mã Hóa](./thuat-toan-ma-hoa.md)

## Phiên Bản

Tài liệu này được viết cho EMVQR Parser v1.x

## Đóng Góp

Để đóng góp vào tài liệu, vui lòng tạo pull request hoặc issue trên GitHub repository.
