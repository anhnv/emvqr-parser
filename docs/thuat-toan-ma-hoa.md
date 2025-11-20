# Thuật Toán Mã Hóa (Encode) EMVQR

## Tổng Quan

Thuật toán mã hóa EMVQR chuyển đổi dữ liệu có cấu trúc thành chuỗi QR code theo định dạng EMV, bao gồm 3 bước chính:

```
Input Data → Build Payload → Convert to TLV → Compute CRC → QR String
```

**File chính**: `src/qr-generator.ts`

## Luồng Xử Lý Tổng Thể

```
┌────────────────────┐
│ Input Data         │
│ QrPayloadInfo +    │
│ CustomFields       │
└─────────┬──────────┘
          │
          ▼
┌─────────────────────┐
│ Step 1:             │
│ Build Payload       │
│ Object              │
│ - Fixed fields      │
│ - Merchant info     │
│ - Transaction data  │
│ - Custom fields     │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ Step 2:             │
│ Convert to TLV Text │
│ (Recursive)         │
│ - Sort keys         │
│ - Format IDLLVV     │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ Step 3:             │
│ Add CRC Checksum    │
│ - Append "6304"     │
│ - Compute CRC16     │
│ - Append checksum   │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ Output: QR String   │
└─────────────────────┘
```

## Bước 1: Build Payload Object

### Function: `generateEmvcoQrText(info: QrPayloadInformation, customFields?: CustomFields)`

**Location**: `src/qr-generator.ts:3-24`

### Mục Đích
Xây dựng payload object từ thông tin đầu vào, tổ chức theo cấu trúc EMV.

### Input Interfaces

#### QrPayloadInformation
```typescript
interface QrPayloadInformation {
  merchantAccountInfo: MerchantAccountInfo;
  merchantCategoryCode: string;        // e.g., "5814"
  transactionCurrency: string;         // ISO 4217 numeric, e.g., "608"
  transactionAmount?: string;          // Optional, e.g., "100.00"
  countryCode: string;                 // ISO 3166-1 alpha-2, e.g., "PH"
  merchantName: string;
  merchantCity: string;
  postalCode?: string;                 // Optional
  convenienceFeeIndicator?: ConvenienceFeeIndicator;
  additionalDataField?: AdditionalDataField;
}
```

#### MerchantAccountInfo
```typescript
interface MerchantAccountInfo {
  globalIdentifier: string;            // e.g., "ph.ppmi.p2m"
  paymentNetworkInformation: QrphP2mInformation;
}

interface QrphP2mInformation {
  bankCode: string;                    // e.g., "GXCHPHM2XXX"
  bankNumber: string;                  // e.g., "217020000054698716099"
  bankBranchCode: string;              // e.g., "000"
}
```

#### ConvenienceFeeIndicator
```typescript
interface ConvenienceFeeIndicator {
  type: 'optional' | 'fixed' | 'percentage';
  value?: string;  // Required for 'fixed' and 'percentage'
}
```

#### AdditionalDataField & CustomFields
```typescript
type ValidKeys = `${0-9}${0-9}`;  // "00" to "99"

type AdditionalDataField = Partial<Record<ValidKeys, string>>;
type CustomFields = Partial<Record<ValidKeys, AdditionalDataField | string>>;
```

### Thuật Toán Build Payload

```
Algorithm generateEmvcoQrText(info, customFields):
┌────────────────────────────────────────────────┐
│ STEP 1: Build Base Payload Object             │
│   payload = {                                  │
│     "00": "01",          // Fixed: version     │
│     "01": "11",          // Fixed: static QR   │
│   }                                            │
├────────────────────────────────────────────────┤
│ STEP 2: Parse Merchant Account (ID 28)        │
│   merchantData =                               │
│     parseMerchantAccountInformation(           │
│       info.merchantAccountInfo                 │
│     )                                          │
│   Merge merchantData into payload              │
├────────────────────────────────────────────────┤
│ STEP 3: Add Required Fields                   │
│   payload["52"] = merchantCategoryCode         │
│   payload["53"] = transactionCurrency          │
│   payload["58"] = countryCode                  │
│   payload["59"] = merchantName                 │
│   payload["60"] = merchantCity                 │
├────────────────────────────────────────────────┤
│ STEP 4: Add Optional Fields (if present)      │
│   IF transactionAmount exists                  │
│     payload["54"] = transactionAmount          │
│                                                │
│   IF convenienceFeeIndicator exists            │
│     feeData = parseConvenienceFeeIndicator()   │
│     Merge feeData into payload                 │
│                                                │
│   IF postalCode exists                         │
│     payload["61"] = postalCode                 │
│                                                │
│   IF additionalDataField exists                │
│     payload["62"] = additionalDataField        │
├────────────────────────────────────────────────┤
│ STEP 5: Merge Custom Fields                   │
│   IF customFields exists                       │
│     Merge customFields into payload            │
├────────────────────────────────────────────────┤
│ STEP 6: Convert to TLV Text                   │
│   dataText = convertPayloadToValidQrText(      │
│     payload                                    │
│   ) + "6304"  // Add CRC placeholder           │
├────────────────────────────────────────────────┤
│ STEP 7: Compute and Append Checksum           │
│   checksum = computeCRC(dataText)              │
│   finalQrText = dataText + checksum            │
├────────────────────────────────────────────────┤
│ RETURN finalQrText                             │
└────────────────────────────────────────────────┘
```

### Code Implementation

```typescript
export const generateEmvcoQrText = (
  info: QrPayloadInformation,
  customFields?: CustomFields
) => {
  const payload = {
    '00': '01',
    '01': '11',
    ...parseMerchantAccountInformation(info.merchantAccountInfo),
    52: info.merchantCategoryCode,
    53: info.transactionCurrency,
    ...(info.transactionAmount ? { 54: info.transactionAmount } : {}),
    ...parseConvenienceFeeIndicator(info.convenienceFeeIndicator),
    58: info.countryCode,
    59: info.merchantName,
    60: info.merchantCity,
    ...(info.postalCode ? { 61: info.postalCode } : {}),
    ...(info.additionalDataField ? { 62: info.additionalDataField } : {}),
    ...(customFields)
  };

  const dataText = `${convertPayloadToValidQrText(payload)}6304`;
  const checksum = computeCRC(dataText);

  return `${dataText}${checksum}`;
};
```

### Ví Dụ Build Payload

```javascript
Input:
{
  merchantAccountInfo: {
    globalIdentifier: 'ph.ppmi.p2m',
    paymentNetworkInformation: {
      bankCode: 'GXCHPHM2XXX',
      bankNumber: '217020000054698716099',
      bankBranchCode: '000'
    }
  },
  merchantCategoryCode: '5814',
  transactionCurrency: '608',
  transactionAmount: '100.00',
  countryCode: 'PH',
  merchantName: 'Store ABC',
  merchantCity: 'Manila',
  postalCode: '1000'
}

Payload Object:
{
  "00": "01",
  "01": "11",
  "28": {                           // From parseMerchantAccountInformation
    "00": "ph.ppmi.p2m",
    "01": "GXCHPHM2XXX",
    "03": "217020000054698716099",
    "05": "000"
  },
  "52": "5814",
  "53": "608",
  "54": "100.00",                   // Optional, included
  "58": "PH",
  "59": "Store ABC",
  "60": "Manila",
  "61": "1000"                      // Optional, included
}
```

## Sub-Algorithms: Parse Helper Functions

### parseMerchantAccountInformation()

**Location**: `src/qr-generator.ts:45-60`

```
Algorithm parseMerchantAccountInformation(payload):
┌────────────────────────────────────────────────┐
│ INPUT: MerchantAccountInfo                     │
├────────────────────────────────────────────────┤
│ Extract:                                       │
│   globalIdentifier = payload.globalIdentifier  │
│   networkInfo = payload.paymentNetworkInfo     │
├────────────────────────────────────────────────┤
│ SWITCH globalIdentifier:                       │
│   CASE "ph.ppmi.p2m" (QR PH):                 │
│     res = {                                    │
│       "00": globalIdentifier,                  │
│       "01": networkInfo.bankCode,              │
│       "03": networkInfo.bankNumber,            │
│       "05": networkInfo.bankBranchCode         │
│     }                                          │
│     RETURN { "28": res }                       │
│                                                │
│   DEFAULT:                                     │
│     RETURN { "28": {} }                        │
└────────────────────────────────────────────────┘
```

**Ví dụ**:
```javascript
Input: {
  globalIdentifier: 'ph.ppmi.p2m',
  paymentNetworkInformation: {
    bankCode: 'GXCHPHM2XXX',
    bankNumber: '217020000054698716099',
    bankBranchCode: '000'
  }
}

Output: {
  "28": {
    "00": "ph.ppmi.p2m",
    "01": "GXCHPHM2XXX",
    "03": "217020000054698716099",
    "05": "000"
  }
}
```

### parseConvenienceFeeIndicator()

**Location**: `src/qr-generator.ts:70-81`

```
Algorithm parseConvenienceFeeIndicator(payload):
┌────────────────────────────────────────────────┐
│ IF payload is null/undefined                   │
│   RETURN {}                                    │
├────────────────────────────────────────────────┤
│ SWITCH payload.type:                           │
│   CASE "optional":                             │
│     RETURN { "55": "01" }                      │
│                                                │
│   CASE "fixed":                                │
│     RETURN {                                   │
│       "55": "02",                              │
│       "56": payload.value                      │
│     }                                          │
│                                                │
│   CASE "percentage":                           │
│     RETURN {                                   │
│       "55": "03",                              │
│       "57": payload.value                      │
│     }                                          │
│                                                │
│   DEFAULT:                                     │
│     RETURN {}                                  │
└────────────────────────────────────────────────┘
```

**Ví dụ**:
```javascript
// Prompt for tip
Input: { type: 'optional' }
Output: { "55": "01" }

// Fixed fee
Input: { type: 'fixed', value: '5.00' }
Output: { "55": "02", "56": "5.00" }

// Percentage fee
Input: { type: 'percentage', value: '2.5' }
Output: { "55": "03", "57": "2.5" }
```

## Bước 2: Convert to TLV Text

### Function: `convertPayloadToValidQrText(payload: any)`

**Location**: `src/qr-generator.ts:26-43`

### Mục Đích
Chuyển đổi payload object thành chuỗi TLV format (IDLLVV...).

### Thuật Toán Chi Tiết

```
Algorithm convertPayloadToValidQrText(payload):
┌────────────────────────────────────────────────┐
│ STEP 1: Sort Keys Alphabetically              │
│   sortedKeys = Object.keys(payload).sort()     │
│   (e.g., ["00", "01", "28", "52", ...])       │
├────────────────────────────────────────────────┤
│ STEP 2: Initialize Result                     │
│   text = ""                                    │
├────────────────────────────────────────────────┤
│ STEP 3: Iterate Through Sorted Keys           │
│   FOR EACH key IN sortedKeys:                  │
│     value = payload[key]                       │
│                                                │
│     IF typeof(value) == "string":              │
│       ┌──────────────────────────────────┐    │
│       │ Simple Value                     │    │
│       │                                  │    │
│       │ length = value.length            │    │
│       │ lengthStr = format 2-digit       │    │
│       │   (e.g., 5 → "05", 12 → "12")   │    │
│       │                                  │    │
│       │ text += key + lengthStr + value  │    │
│       └──────────────────────────────────┘    │
│                                                │
│     ELSE IF typeof(value) == "object":         │
│       ┌──────────────────────────────────┐    │
│       │ Nested Object (Recursive)        │    │
│       │                                  │    │
│       │ subtext =                        │    │
│       │   convertPayloadToValidQrText(   │    │
│       │     value                        │    │
│       │   )  // Recursive call           │    │
│       │                                  │    │
│       │ length = subtext.length          │    │
│       │ lengthStr = length.toString()    │    │
│       │                                  │    │
│       │ text += key + lengthStr + subtext│    │
│       └──────────────────────────────────┘    │
├────────────────────────────────────────────────┤
│ STEP 4: Return Result                         │
│   RETURN text                                  │
└────────────────────────────────────────────────┘
```

### Code Implementation

```typescript
const convertPayloadToValidQrText = (payload: any): string => {
  const sortedKeys = Object.keys(payload).sort((a, b) => a.localeCompare(b));

  let text = '';

  for (const key of sortedKeys) {
    const value = payload[key];
    if (typeof value === 'string') {
      const length = value.length < 10
        ? `0${value.length.toString()}`
        : value.length.toString();
      text += key + length + value;
    } else {
      const subtext = convertPayloadToValidQrText(value);
      text += key + subtext.length.toString() + subtext;
    }
  }

  return text;
};
```

### Ví Dụ Step-by-Step

```javascript
Input Payload:
{
  "00": "01",
  "01": "11",
  "28": {
    "00": "ph.ppmi.p2m",
    "01": "GXCHPHM2XXX",
    "05": "000"
  },
  "52": "5814",
  "59": "Store ABC"
}

═══════════════════════════════════════════════

Sorted Keys: ["00", "01", "28", "52", "59"]

═══════════ Process Key "00" ═══════════
  value = "01"
  type = string
  length = 2 → "02"
  output = "00" + "02" + "01" = "000201"
  text = "000201"

═══════════ Process Key "01" ═══════════
  value = "11"
  type = string
  length = 2 → "02"
  output = "01" + "02" + "11" = "010211"
  text = "000201010211"

═══════════ Process Key "28" ═══════════
  value = {object}
  type = object

  → Recursive Call: convertPayloadToValidQrText({
      "00": "ph.ppmi.p2m",
      "01": "GXCHPHM2XXX",
      "05": "000"
    })

    Sorted Keys: ["00", "01", "05"]

    Process "00":
      "00" + "11" + "ph.ppmi.p2m" = "0011ph.ppmi.p2m"

    Process "01":
      "01" + "11" + "GXCHPHM2XXX" = "0111GXCHPHM2XXX"

    Process "05":
      "05" + "03" + "000" = "0503000"

    subtext = "0011ph.ppmi.p2m0111GXCHPHM2XXX0503000"

  length = 39 → "39"
  output = "28" + "39" + subtext
  output = "28390011ph.ppmi.p2m0111GXCHPHM2XXX0503000"
  text = "00020101021128390011ph.ppmi.p2m0111GXCHPHM2XXX0503000"

═══════════ Process Key "52" ═══════════
  value = "5814"
  length = 4 → "04"
  output = "52" + "04" + "5814" = "52045814"
  text = "00020101021128390011...050300052045814"

═══════════ Process Key "59" ═══════════
  value = "Store ABC"
  length = 9 → "09"
  output = "59" + "09" + "Store ABC" = "5909Store ABC"
  text = "00020101021128390011...52045814Store ABC"

═══════════════════════════════════════════════

Final Output:
"00020101021128390011ph.ppmi.p2m0111GXCHPHM2XXX05030005204581459095909Store ABC"
```

### Length Formatting Logic

```typescript
// For lengths < 10: Add leading zero
value.length = 5  → "05"
value.length = 9  → "09"

// For lengths >= 10: No leading zero needed
value.length = 12 → "12"
value.length = 65 → "65"
```

**Note**: Nested object length không cần leading zero vì có thể > 99 chars.

```typescript
// String value
const length = value.length < 10
  ? `0${value.length.toString()}`
  : value.length.toString();

// Nested object
const length = subtext.length.toString();  // No padding
```

## Bước 3: Compute and Append CRC

### Thuật Toán

```
Algorithm addCrcChecksum(text):
┌────────────────────────────────────────────────┐
│ STEP 1: Add CRC Placeholder                   │
│   dataText = text + "6304"                     │
│   (ID=63, Length=04, Value placeholder)        │
├────────────────────────────────────────────────┤
│ STEP 2: Compute CRC16                         │
│   checksum = computeCRC(dataText)              │
│   (Returns 4-char hex string, uppercase)       │
├────────────────────────────────────────────────┤
│ STEP 3: Append Checksum                       │
│   finalText = dataText + checksum              │
├────────────────────────────────────────────────┤
│ RETURN finalText                               │
└────────────────────────────────────────────────┘
```

### Code Flow

```typescript
// Step 1
const dataText = `${convertPayloadToValidQrText(payload)}6304`;

// Step 2
const checksum = computeCRC(dataText);

// Step 3
return `${dataText}${checksum}`;
```

### Ví Dụ

```
Converted Text:
"00020101021128390011ph.ppmi.p2m...5909Store ABC"

Step 1: Add placeholder
"00020101021128390011ph.ppmi.p2m...5909Store ABC6304"

Step 2: Compute CRC
computeCRC("00020101021128390011ph.ppmi.p2m...5909Store ABC6304")
→ "A1B2"  (example)

Step 3: Append
"00020101021128390011ph.ppmi.p2m...5909Store ABC6304A1B2"
```

**Chi tiết thuật toán CRC16**: Xem [CRC16 Checksum](./crc16-checksum.md)

## Đặc Điểm Kỹ Thuật

### 1. Key Sorting
Keys được sắp xếp alphabetically để đảm bảo thứ tự đúng:

```javascript
Object.keys(payload).sort((a, b) => a.localeCompare(b))

// Result: ["00", "01", "28", "52", "53", ..., "63"]
```

**Lý do**: EMV spec yêu cầu fields theo thứ tự tăng dần.

### 2. Recursive Handling
Nested objects được xử lý đệ quy:

```
Level 0: Root fields
  │
  ├─→ ID "28" contains nested object
  │     │
  │     └─→ Level 1: Recursively convert nested object
  │           └─→ Return as string to parent
  │
  └─→ Continue with next root field
```

### 3. Length Calculation

```
Simple field: length = value.length
Nested field: length = converted_subtext.length
```

**Important**: Nested field length là độ dài của TLV string đã converted, không phải số lượng sub-fields.

## Error Handling và Validation

### Input Validation

```typescript
// Required fields check
if (!info.merchantAccountInfo) {
  throw new Error("merchantAccountInfo is required");
}

if (!info.merchantCategoryCode || !info.transactionCurrency) {
  throw new Error("merchantCategoryCode and transactionCurrency are required");
}

// Format validation
if (!/^\d{4}$/.test(info.merchantCategoryCode)) {
  throw new Error("merchantCategoryCode must be 4 digits");
}

if (!/^\d{3}$/.test(info.transactionCurrency)) {
  throw new Error("transactionCurrency must be 3 digits (ISO 4217)");
}

if (!/^[A-Z]{2}$/.test(info.countryCode)) {
  throw new Error("countryCode must be 2 uppercase letters (ISO 3166-1)");
}
```

### Length Constraints

```typescript
// Max length for each field
const MAX_FIELD_LENGTH = 99;

if (value.length > MAX_FIELD_LENGTH) {
  throw new Error(`Field ${key} exceeds maximum length of 99`);
}
```

## Độ Phức Tạp Thuật Toán

### Time Complexity
```
O(n log n + m)
```

- `n log n`: Sorting keys
- `m`: Length of all values combined (iteration)

### Space Complexity
```
O(m)
```

- `m`: Total length of generated QR string

### Recursion Depth
```
Maximum: 2 levels
- Level 1: Root fields
- Level 2: Nested fields (e.g., ID 28, 62)
```

## Complete Example: End-to-End

```javascript
Input Data:
{
  merchantAccountInfo: {
    globalIdentifier: 'ph.ppmi.p2m',
    paymentNetworkInformation: {
      bankCode: 'GXCHPHM2XXX',
      bankNumber: '217020000054698716099',
      bankBranchCode: '000'
    }
  },
  merchantCategoryCode: '5814',
  transactionCurrency: '608',
  countryCode: 'PH',
  merchantName: 'S-and-R-MBTC-9182',
  merchantCity: 'Taguig',
  postalCode: '1630',
  additionalDataField: {
    '05': '217050000066990134094',
    '07': 'GEN00351'
  }
}

════════════════════════════════════════════════

Step 1: Build Payload
{
  "00": "01",
  "01": "11",
  "28": {
    "00": "ph.ppmi.p2m",
    "01": "GXCHPHM2XXX",
    "03": "217020000054698716099",
    "05": "000"
  },
  "52": "5814",
  "53": "608",
  "58": "PH",
  "59": "S-and-R-MBTC-9182",
  "60": "Taguig",
  "61": "1630",
  "62": {
    "05": "217050000066990134094",
    "07": "GEN00351"
  }
}

Step 2: Convert to TLV Text
"000201" +
"010211" +
"28620011ph.ppmi.p2m0111GXCHPHM2XXX032121702000005469871609905030000" +
"52045814" +
"5303608" +
"5802PH" +
"5917S-and-R-MBTC-9182" +
"6006Taguig" +
"61041630" +
"62370521217050000066990134094070008GEN00351"

Step 3: Add CRC Placeholder
"000201010211...62370521217050000066990134094070008GEN003516304"

Step 4: Compute CRC
computeCRC("000201010211...6304") = "BF2B"

Step 5: Final QR String
"000201010211...6304BF2B"

════════════════════════════════════════════════

Output:
"00020101021128620011ph.ppmi.p2m0111GXCHPHM2XXX032121702000005469871609905030005204581453036085802PH5917S-and-R-MBTC-91826006Taguig6104163062370521217050000066990134094070008GEN003516304BF2B"
```

## Best Practices

### 1. Always Provide Required Fields
```typescript
// Good
const qrText = generateEmvcoQrText({
  merchantAccountInfo: {...},
  merchantCategoryCode: '5814',
  transactionCurrency: '608',
  countryCode: 'PH',
  merchantName: 'Store',
  merchantCity: 'City'
});

// Bad: Missing required fields
const qrText = generateEmvcoQrText({
  merchantAccountInfo: {...}
  // Missing other required fields!
});
```

### 2. Validate Input Data
```typescript
// Good
if (!/^\d{4}$/.test(merchantCategoryCode)) {
  throw new Error("Invalid MCC");
}

const qrText = generateEmvcoQrText({...});
```

### 3. Use Proper Formats
```typescript
// Good
merchantCategoryCode: '5814'      // 4 digits
transactionCurrency: '608'        // ISO 4217 numeric
countryCode: 'PH'                 // ISO 3166-1 alpha-2
transactionAmount: '100.00'       // Decimal with 2 places

// Bad
merchantCategoryCode: 5814        // Number, not string
transactionCurrency: 'PHP'        // Should be '608'
countryCode: 'ph'                 // Should be uppercase
transactionAmount: '100'          // Should be '100.00'
```

### 4. Test Generated QR
```typescript
const qrText = generateEmvcoQrText({...});

// Verify by decoding
const decoded = decodeQrData(qrText);
console.log(decoded);

// Should not throw error
```

## Flowchart Chi Tiết

```
┌──────────────────────┐
│ generateEmvcoQrText()│
└──────────┬───────────┘
           │
           ├─→ Build fixed fields (00, 01)
           │
           ├─→ parseMerchantAccountInformation()
           │     └─→ Return { "28": {...} }
           │
           ├─→ Add required fields (52, 53, 58, 59, 60)
           │
           ├─→ Add optional fields (54, 61, 62, etc.)
           │
           ├─→ parseConvenienceFeeIndicator()
           │     └─→ Return { "55": "...", "56/57": "..." }
           │
           ├─→ Merge custom fields
           │
           ▼
┌──────────────────────────┐
│ convertPayloadToValidQrText()│
└──────────┬───────────────┘
           │
           ├─→ Sort keys alphabetically
           │
           ├─→ FOR each key:
           │     │
           │     ├─→ IF string:
           │     │     └─→ Format: ID + LL + VV
           │     │
           │     └─→ IF object:
           │           └─→ Recursive convert
           │               └─→ Format: ID + LL + (nested TLV)
           │
           └─→ Return concatenated text
           │
           ▼
┌──────────────────────────┐
│ Add CRC                  │
├──────────────────────────┤
│ - Append "6304"          │
│ - computeCRC()           │
│ - Append checksum        │
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────────┐
│ Final QR String          │
└──────────────────────────┘
```

## Tham Khảo

- [Cấu Trúc Dữ Liệu](./cau-truc-du-lieu.md)
- [Thuật Toán Giải Mã](./thuat-toan-giai-ma.md)
- [CRC16 Checksum](./crc16-checksum.md)
- [Ví Dụ](./vi-du.md)
