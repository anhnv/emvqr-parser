# Thuật Toán Giải Mã (Decode) EMVQR

## Tổng Quan

Thuật toán giải mã EMVQR chuyển đổi một chuỗi QR code thành cấu trúc dữ liệu có tổ chức, bao gồm 4 bước chính:

```
QR String → Validate CRC → Parse TLV → Map Schema → Parsed Object
```

**File chính**: `src/emvqr.ts`

## Luồng Xử Lý Tổng Thể

```
┌─────────────────┐
│  Input: QR      │
│  String         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Step 1:         │
│ Validate CRC    │
│ validate()      │
└────────┬────────┘
         │ Valid
         ▼
┌─────────────────┐
│ Step 2:         │
│ Parse Root      │
│ read()          │
└────────┬────────┘
         │
         ├─→ Simple Field → Add to result
         │
         └─→ Complex Field
                │
                ▼
         ┌──────────────┐
         │ Step 3:      │
         │ Parse Nested │
         │ readSubData()│
         └──────┬───────┘
                │
                ▼
         ┌──────────────┐
         │ Step 4:      │
         │ Map Schema   │
         │ getTag()     │
         └──────┬───────┘
                │
                ▼
         ┌──────────────┐
         │ Return       │
         │ DataObject   │
         └──────────────┘
```

## Bước 1: Validate Checksum

### Function: `validate(text: string)`

**Location**: `src/emvqr.ts:4-10`

### Mục Đích
Xác minh tính toàn vẹn của QR code bằng CRC16 checksum.

### Thuật Toán

```
Algorithm validate(text):
┌────────────────────────────────────────┐
│ Input: Full QR string                  │
├────────────────────────────────────────┤
│ 1. data = text[0 : length-4]          │
│    (Lấy toàn bộ trừ 4 ký tự cuối)     │
│                                        │
│ 2. checksum = text[length-4 : length] │
│    (Lấy 4 ký tự cuối)                 │
│    Convert to uppercase                │
│                                        │
│ 3. computed = computeCRC(data)        │
│    (Tính CRC16 của data)              │
│                                        │
│ 4. Return computed == checksum        │
└────────────────────────────────────────┘
Output: boolean
```

### Code Implementation

```typescript
const validate = (text: string) => {
  const data = text.substring(0, text.length - 4);
  const checksum = text.substring(text.length - 4).toUpperCase();

  const hash = computeCRC(data);
  return hash === checksum;
};
```

### Ví Dụ

```
Input: "00020101021128...63049EE7"

Step 1: data = "00020101021128...6304"
Step 2: checksum = "9EE7"
Step 3: computed = computeCRC("00020101021128...6304")
        computed = "9EE7"
Step 4: "9EE7" == "9EE7" → return true
```

### Error Handling

Nếu validation thất bại, hàm `decodeQrData()` sẽ throw error:

```typescript
if (!validate(text)) {
  throw new Error('Checksum validation failed.');
}
```

## Bước 2: Parse Root Level Fields

### Function: `read(text: string, tagId?: string, subData=false)`

**Location**: `src/emvqr.ts:14-53`

### Mục Đích
Parse đệ quy các field ở root level theo format TLV.

### Thuật Toán Chi Tiết

```
Algorithm read(text, tagId, subData):
┌──────────────────────────────────────────────┐
│ INPUT                                        │
│ - text: String cần parse                    │
│ - tagId: ID của parent tag (optional)       │
│ - subData: Flag cho biết đang parse subdata│
├──────────────────────────────────────────────┤
│ STEP 1: Extract Components                  │
│   id = text[0:2]           (2 chars)        │
│   len = parseInt(text[2:4])  (2 chars)      │
│   data = text[4:4+len]     (len chars)      │
│   next = text[4+len:]      (remaining)      │
├──────────────────────────────────────────────┤
│ STEP 2: Validate Length                     │
│   IF data.length == 0 OR len != data.length │
│     RETURN {}   (empty object)              │
├──────────────────────────────────────────────┤
│ STEP 3: Get Tag Name from Schema            │
│   IF custom flag is set                     │
│     tag = getCustomTag(id)                  │
│   ELSE                                       │
│     tag = getTag(id)                        │
│                                              │
│   IF tag not found                           │
│     RETURN {}                                │
├──────────────────────────────────────────────┤
│ STEP 4: Check for Nested Data               │
│   IF isSubDataId(id) == true                │
│     subdata = readSubData(data, id)         │
│   ELSE                                       │
│     subdata = {}                             │
├──────────────────────────────────────────────┤
│ STEP 5: Build Value Object                  │
│   value = {                                  │
│     id: id,                                  │
│     name: tag.name,                          │
│     len: len,                                │
│     data: subdata OR data                   │
│   }                                          │
├──────────────────────────────────────────────┤
│ STEP 6: Recursive Parse                     │
│   IF next.length > 0                         │
│     RETURN {                                 │
│       [id]: value,                           │
│       ...read(next, tagId)  (recursive)     │
│     }                                        │
│   ELSE                                       │
│     RETURN { [id]: value }                   │
└──────────────────────────────────────────────┘
OUTPUT: ParsedQR object
```

### Code Implementation

```typescript
const read = (text: string, tagId?: string, subData=false): ParsedQR | NestedData => {
  // Step 1: Extract
  const id = text.substring(0, 2);
  const len = parseInt(text.substring(2, 4), 10);
  const data = text.substring(4, len + 4);
  const next = text.substring(len + 4);

  // Step 2: Validate
  if (!data.length || len !== data.length) {
    return {};
  }

  // Step 3: Get tag
  let tag;
  if (custom) {
    tag = getCustomTag(id);
  } else {
    tag = getTag(id);
  }

  if (!tagId && !tag) return {};

  // Step 4: Check nested
  const subdata = isSubDataId(id) ? readSubData(data, id) : {};

  // Step 5: Build value
  const value = {
    id,
    name: tag!.name,
    len,
    data: Object.keys(subdata).length ? subdata : data,
  };

  // Step 6: Recursive parse
  if (next.length) {
    return {
      [id]: value,
      ...read(next, tagId),
    };
  } else {
    return {
      [id]: value,
    };
  }
};
```

### Ví Dụ Execution Trace

```
Input: "000201010211286200..."

═══════════ Call 1: read("000201010211286200...") ═══════════

Extract:
  id = "00"
  len = 2
  data = "01"
  next = "010211286200..."

Validate:
  data.length = 2 ✓
  len = 2 ✓

Get Tag:
  tag = getTag("00") = { name: "Payload Format Indicator" }

Check Nested:
  isSubDataId("00") = false
  subdata = {}

Build Value:
  value = {
    id: "00",
    name: "Payload Format Indicator",
    len: 2,
    data: "01"
  }

Recursive:
  next.length > 0 → Continue

Return:
  {
    "00": value,
    ...read("010211286200...")  ← Next recursive call
  }

═══════════ Call 2: read("010211286200...") ═══════════

Extract:
  id = "01"
  len = 2
  data = "11"
  next = "286200..."

... (similar process)

Return:
  {
    "01": value,
    ...read("286200...")
  }

═══════════ Call 3: read("286200...") ═══════════

Extract:
  id = "28"
  len = 62
  data = "0011ph.ppmi.p2m0111GXCHPHM2XXX..."  (62 chars)
  next = "52045814..."

Check Nested:
  isSubDataId("28") = true  (28 is in range 2-51)
  subdata = readSubData(data, "28")  ← Parse nested!

Build Value:
  value = {
    id: "28",
    name: "Merchant Account Information",
    len: 62,
    data: {  ← Nested object instead of string
      "00": {...},
      "01": {...},
      "03": {...}
    }
  }

... and so on
```

## Bước 3: Parse Nested Data

### Function: `readSubData(text: string, tagId: string, custom?:boolean)`

**Location**: `src/emvqr.ts:55-109`

### Mục Đích
Parse các sub-field bên trong field có nested structure (ID 28, 62, 64, etc.).

### Thuật Toán Chi Tiết

```
Algorithm readSubData(text, tagId, custom):
┌──────────────────────────────────────────────┐
│ INPUT                                        │
│ - text: Nested data string                  │
│ - tagId: Parent field ID (e.g., "28")      │
│ - custom: Custom payment flag (optional)    │
├──────────────────────────────────────────────┤
│ STEP 1: Check Length                        │
│   IF text.length < 3                         │
│     RETURN {}  (minimum: "001X")            │
├──────────────────────────────────────────────┤
│ STEP 2: Extract Components                  │
│   id = text[0:2]                            │
│   len = parseInt(text[2:4])                 │
│   data = text[4:4+len]                      │
│   next = text[4+len:]                       │
├──────────────────────────────────────────────┤
│ STEP 3: Validate                            │
│   IF len == 0                                │
│     RETURN {}                                │
│   IF data.length == 0 OR len != data.length │
│     RETURN {}                                │
├──────────────────────────────────────────────┤
│ STEP 4: Detect Custom Payment               │
│   IF tagId == "62" AND id == "00"           │
│     cust = true                              │
│   ELSE IF tagId != "62"                      │
│     cust = false                             │
│                                              │
│   cust = custom ?? cust  (override if set)  │
├──────────────────────────────────────────────┤
│ STEP 5: Get Sub-Tag Schema                  │
│   IF cust == true                            │
│     subtag = getCustomSubtag(tagId, id)     │
│   ELSE                                       │
│     subtag = getSubTag(tagId, id)           │
│                                              │
│   IF subtag not found                        │
│     RETURN {}                                │
├──────────────────────────────────────────────┤
│ STEP 6: Build Value                         │
│   value = {                                  │
│     id: id,                                  │
│     name: subtag.name,                       │
│     len: len,                                │
│     data: data                               │
│   }                                          │
├──────────────────────────────────────────────┤
│ STEP 7: Recursive Parse Next Sub-Field      │
│   IF next.length > 0                         │
│     RETURN {                                 │
│       [id]: value,                           │
│       ...readSubData(next, tagId, cust)     │
│     }                                        │
│   ELSE                                       │
│     RETURN { [id]: value }                   │
└──────────────────────────────────────────────┘
OUTPUT: NestedData object
```

### Custom Payment Detection Logic

```typescript
let cust;
if (tagId === '62' && id === '00') {
  cust = true;  // Custom payment detected
} else if (tagId !== '62') {
  cust = false;
}

cust = custom ?? cust;  // Override if custom param provided
```

**Logic**:
- Nếu đang parse Additional Data (tagId="62") và gặp Sub-ID "00" → Custom payment
- Nếu không phải Additional Data → Standard
- Nếu custom flag được truyền vào → Ưu tiên flag đó

### Ví Dụ Parse Nested Data

```
Input: readSubData("0011ph.ppmi.p2m0111GXCHPHM2XXX...", "28")

═══════════ Call 1 ═══════════

Extract:
  id = "00"
  len = 11
  data = "ph.ppmi.p2m"
  next = "0111GXCHPHM2XXX..."

Custom Detection:
  tagId = "28" (not "62")
  cust = false

Get Subtag:
  subtag = getSubTag("28", "00")
  subtag = { name: "Globally Unique Identifier" }

Build:
  value = {
    id: "00",
    name: "Globally Unique Identifier",
    len: 11,
    data: "ph.ppmi.p2m"
  }

Return:
  {
    "00": value,
    ...readSubData("0111GXCHPHM2XXX...", "28", false)
  }

═══════════ Call 2 ═══════════

Extract:
  id = "01"
  len = 11
  data = "GXCHPHM2XXX"
  next = "0321..."

Get Subtag:
  subtag = getSubTag("28", "01")
  subtag = { name: "Context Specific Data" }

... and so on
```

### Custom vs Standard Additional Data Example

#### Standard Additional Data (tagId="62", no Sub-ID 00)

```
Input: "0508BILL12340721TERMINAL001..."

Parse Result:
{
  "05": {
    id: "05",
    name: "Reference Label",  ← Standard schema
    len: 8,
    data: "BILL1234"
  },
  "07": {
    id: "07",
    name: "Terminal Label",   ← Standard schema
    len: 21,
    data: "TERMINAL001..."
  }
}
```

#### Custom Additional Data (tagId="62", with Sub-ID 00)

```
Input: "0012ph.ppmi.qrph0308SRSU0020..."

Parse Result:
{
  "00": {
    id: "00",
    name: "Globally Unique Identifier",
    len: 12,
    data: "ph.ppmi.qrph"
  },
  "03": {
    id: "03",
    name: "Additional Data Field",  ← Custom schema (generic name)
    len: 8,
    data: "SRSU0020"
  }
}
```

## Bước 4: Schema Mapping

### Function: `getTag(tagId: string)` và `getSubTag(tagId: string, subTagid: string)`

**Location**: `src/schema.ts`

### Mục Đích
Map giữa field ID và tên field từ EMV schema.

### Thuật Toán getTag

```
Algorithm getTag(tagId):
┌──────────────────────────────────────────────┐
│ 1. Direct Lookup                             │
│    tag = schema[tagId]                       │
│    IF tag exists                              │
│      RETURN tag                               │
├──────────────────────────────────────────────┤
│ 2. Range Lookup                              │
│    id = parseInt(tagId)                      │
│                                              │
│    IF id in [2, 51]                          │
│      RETURN schema["02-51"]                  │
│    ELSE IF id in [52, 64]                    │
│      RETURN schema["52-64"]                  │
│    ELSE IF id in [65, 79]                    │
│      RETURN schema["65-79"]                  │
│    ELSE IF id in [80, 99]                    │
│      RETURN schema["80-99"]                  │
│    ELSE                                       │
│      RETURN undefined                         │
└──────────────────────────────────────────────┘
```

### Thuật Toán getSubTag

```
Algorithm getSubTag(tagId, subTagId):
┌──────────────────────────────────────────────┐
│ 1. Get Parent Tag                            │
│    tag = getTag(tagId)                       │
│    IF !tag OR !tag.schema                    │
│      RETURN undefined                         │
├──────────────────────────────────────────────┤
│ 2. Direct Lookup in Nested Schema            │
│    subTag = tag.schema[subTagId]             │
│    IF subTag exists                           │
│      RETURN subTag                            │
├──────────────────────────────────────────────┤
│ 3. Range Lookup for Additional Data (62)     │
│    id = parseInt(subTagId)                   │
│                                              │
│    IF tagId == "62" AND id in [10, 49]       │
│      RETURN tag.schema["10-49"]              │
│    ELSE IF tagId == "62" AND id in [50, 99]  │
│      RETURN tag.schema["50-99"]              │
├──────────────────────────────────────────────┤
│ 4. Range Lookup for Other Fields             │
│    IF id in [1, 63]                          │
│      RETURN tag.schema["01-63"]              │
│    ELSE IF id in [2, 51]                     │
│      RETURN tag.schema["02-51"]              │
│    ... (other ranges)                        │
└──────────────────────────────────────────────┘
```

### Ví Dụ Schema Lookup

```javascript
// Direct lookup
getTag("00")
→ { name: "Payload Format Indicator" }

// Range lookup
getTag("28")  // In range [2-51]
→ { name: "Merchant Account Information", schema: {...} }

// Sub-tag lookup
getSubTag("28", "00")
→ { name: "Globally Unique Identifier" }

// Custom sub-tag
getCustomSubtag("62", "03")  // When tagId=62 has Sub-ID 00
→ { name: "Additional Data Field" }
```

## Bước 5: Entry Point - decodeQrData

### Function: `decodeQrData(text: string)`

**Location**: `src/emvqr.ts:116-122`

### Mục Đích
Entry point chính để decode QR code, kết hợp validate và parse.

```typescript
export const decodeQrData = (text: string): ParsedQR => {
  if (!validate(text)) {
    throw new Error('Checksum validation failed.');
  }

  return read(text) as ParsedQR;
};
```

### Usage

```typescript
import { decodeQrData } from 'emvqr-parser';

const qrString = "00020101021128...63049EE7";
const parsed = decodeQrData(qrString);

console.log(parsed["00"].data);  // "01"
console.log(parsed["59"].data);  // "Merchant Name"
```

## Xử Lý Edge Cases

### 1. Invalid Length

```
Input: "00050123"  ← Length=05 but only 4 chars after
                      ("0123")

Validate:
  len = 5
  data.length = 4
  5 != 4 → Return {}  (empty object)
```

### 2. Invalid Checksum

```
Input: "00020101...6304XXXX"  ← Wrong checksum

validate():
  computed = "9EE7"
  checksum = "XXXX"
  "9EE7" != "XXXX" → return false

decodeQrData():
  throw Error("Checksum validation failed.")
```

### 3. Unknown Tag ID

```
Input: "99021234..."  ← ID "99" not in schema

getTag("99"):
  Direct lookup: schema["99"] = undefined
  Range check: 99 in [80-99] → schema["80-99"]
  → Return { name: "Unreserved Template" }
```

### 4. Empty or Short Input

```
Input: "00"  ← Too short

read("00"):
  id = "00"
  len = ? → substring out of range or NaN
  data = "" → empty
  data.length = 0 → Return {}
```

## Độ Phức Tạp Thuật Toán

### Time Complexity
```
O(n) where n = length of QR string
```

**Lý do**: Mỗi ký tự trong QR string được xử lý đúng một lần qua các lần gọi đệ quy.

### Space Complexity
```
O(n) for parsed object + O(d) for recursion stack
```

- `n`: Tỷ lệ với độ dài QR string
- `d`: Độ sâu đệ quy (max ~2-3 levels: root → nested → sub-nested)

### Recursion Depth
```
Maximum: 2 levels
- Level 1: read() for root fields
- Level 2: readSubData() for nested fields
```

## Flowchart Chi Tiết

```
┌─────────────────┐
│ decodeQrData()  │
└────────┬────────┘
         │
         ▼
    ┌─────────┐
    │validate?│
    └────┬────┘
         │No
         ├──→ Throw Error
         │
         │Yes
         ▼
    ┌─────────┐
    │ read()  │
    └────┬────┘
         │
         ├→ Extract ID, Length, Data, Next
         │
         ├→ Validate Length
         │   │
         │   └→ Invalid → Return {}
         │
         ├→ Get Tag from Schema
         │   │
         │   └→ Not found → Return {}
         │
         ├→ Check if Sub-Data ID?
         │   │
         │   ├→ Yes → readSubData()
         │   │          │
         │   │          ├→ Extract components
         │   │          ├→ Detect custom payment
         │   │          ├→ Get subtag
         │   │          ├→ Recursive parse
         │   │          └→ Return nested object
         │   │
         │   └→ No → Use data as-is
         │
         ├→ Build DataObject
         │
         ├→ Has next?
         │   │
         │   ├→ Yes → Recursive read(next)
         │   │
         │   └→ No → Return current object
         │
         ▼
    ┌─────────┐
    │ParsedQR │
    └─────────┘
```

## Best Practices khi Decode

### 1. Always Validate First
```typescript
// Good
const parsed = decodeQrData(qrString);  // Throws if invalid

// Bad
const data = read(qrString);  // No validation!
```

### 2. Handle Errors
```typescript
try {
  const parsed = decodeQrData(qrString);
  // Process parsed data
} catch (error) {
  console.error("Invalid QR code:", error.message);
}
```

### 3. Check for Required Fields
```typescript
const parsed = decodeQrData(qrString);

if (!parsed["59"] || !parsed["60"]) {
  throw new Error("Missing required merchant information");
}
```

### 4. Type-Safe Access
```typescript
const merchantName = parsed["59"]?.data;
const merchantCity = parsed["60"]?.data;

// For nested data
const merchantAccount = parsed["28"]?.data as NestedData;
const globalId = merchantAccount?.["00"]?.data;
```

## Tham Khảo

- [Cấu Trúc Dữ Liệu](./cau-truc-du-lieu.md)
- [Thuật Toán Mã Hóa](./thuat-toan-ma-hoa.md)
- [CRC16 Checksum](./crc16-checksum.md)
- [Ví Dụ](./vi-du.md)
