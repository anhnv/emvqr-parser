# CRC16 Checksum Algorithm

## Tổng Quan

CRC16 (Cyclic Redundancy Check 16-bit) là thuật toán kiểm tra tính toàn vẹn dữ liệu được sử dụng trong EMVQR để phát hiện lỗi truyền hoặc thay đổi trong QR code.

**File chính**: `src/crc.ts`

## Thông Số Kỹ Thuật

### CRC16-CCITT Parameters

```
Algorithm:       CRC16-CCITT
Polynomial:      0x1021 (x^16 + x^12 + x^5 + 1)
Initial Value:   0xFFFF
Final XOR:       0x0000
Output:          4-digit hexadecimal string (uppercase)
```

### Đặc Điểm

- **Độ dài**: 16-bit (2 bytes)
- **Output format**: 4 ký tự hex uppercase (e.g., "9EE7", "BF2B")
- **Position trong QR**: Field ID 63, luôn là field cuối cùng
- **Input**: Toàn bộ QR string trừ 4 ký tự cuối (checksum itself)

## Thuật Toán Chi Tiết

### Function: `computeCRC(str: string)`

**Location**: `src/crc.ts:4-22`

### Luồng Xử Lý

```
Input String → Convert to Hex → Process Bytes → XOR Final → Output Hex
```

### Thuật Toán Step-by-Step

```
Algorithm computeCRC(str):
┌────────────────────────────────────────────────┐
│ STEP 1: Convert String to Hexadecimal         │
│   hexstring = stringToHex(str)                 │
│   (UTF-8 encoding)                             │
├────────────────────────────────────────────────┤
│ STEP 2: Split into Byte Array                 │
│   bytes = hexstring.match(/../g)               │
│   (Split into pairs: ["48", "65", "6C", ...]) │
├────────────────────────────────────────────────┤
│ STEP 3: Initialize CRC                        │
│   crc = 0xFFFF                                 │
├────────────────────────────────────────────────┤
│ STEP 4: Process Each Byte                     │
│   FOR i = 0 TO bytes.length - 1:               │
│     c = parseInt(bytes[i], 16)                 │
│     j = (c XOR (crc >> 8)) AND 0xFF            │
│     crc = crcTable[j] XOR (crc << 8)           │
├────────────────────────────────────────────────┤
│ STEP 5: Final XOR                             │
│   answer = (crc XOR 0) AND 0xFFFF              │
├────────────────────────────────────────────────┤
│ STEP 6: Convert to Hex String                 │
│   hex = numToHex(answer)                       │
│   (Uppercase, 4 characters)                    │
├────────────────────────────────────────────────┤
│ RETURN hex                                     │
└────────────────────────────────────────────────┘
```

### Code Implementation

```typescript
export function computeCRC(str: string) {
  const hexstring = stringToHex(str);

  const s = hexstring.match(/../g)!;
  let crc = 0xFFFF;
  let i;
  let j;

  for (i = 0; i < s.length; i++) {
    const hexChar = `0x${s[i]}` as any;
    const c = 1 * hexChar;
    j = (c ^ (crc >> 8)) & 0xFF;
    crc = crcTable[j] ^ (crc << 8);
  }
  const answer = (crc ^ 0) & 0xFFFF;

  const hex = numToHex(answer);
  return hex;
}
```

## Helper Functions

### 1. stringToHex()

**Location**: `src/crc.ts:24-26`

```
Algorithm stringToHex(str):
┌────────────────────────────────────────────────┐
│ Convert UTF-8 string to hexadecimal            │
│   Buffer.from(str, 'utf8').toString('hex')     │
└────────────────────────────────────────────────┘
```

**Ví dụ**:
```javascript
stringToHex("Hello")
→ "48656c6c6f"

"H" → 0x48 → "48"
"e" → 0x65 → "65"
"l" → 0x6C → "6c"
"l" → 0x6C → "6c"
"o" → 0x6F → "6f"
```

**Code**:
```typescript
function stringToHex(str: string) {
  return Buffer.from(str, 'utf8').toString('hex');
}
```

### 2. numToHex()

**Location**: `src/crc.ts:28-32`

```
Algorithm numToHex(n):
┌────────────────────────────────────────────────┐
│ Convert number to 4-digit hex string           │
│   hex = n.toString(16).toUpperCase()           │
│   IF hex.length is odd                         │
│     PREPEND "0"                                │
│   RETURN hex                                   │
└────────────────────────────────────────────────┘
```

**Ví dụ**:
```javascript
numToHex(40679)  // 0x9EE7
→ "9EE7"

numToHex(255)    // 0xFF
→ "FF"  (not "0FF")

numToHex(15)     // 0xF
→ "0F"  (prepend "0" for odd length)
```

**Code**:
```typescript
function numToHex(n: number) {
  const hex = (1 * n).toString(16).toUpperCase();
  if (hex.length % 2 === 0) return hex;
  return `0${hex}`;
}
```

## CRC Table

### CRC Lookup Table

**Location**: `src/utils/constants.ts`

CRC table là một mảng 256 phần tử pre-computed để tăng tốc độ tính toán.

```typescript
export const crcTable = [
  0x0000, 0x1021, 0x2042, 0x3063, 0x4084, 0x50a5, 0x60c6, 0x70e7,
  0x8108, 0x9129, 0xa14a, 0xb16b, 0xc18c, 0xd1ad, 0xe1ce, 0xf1ef,
  // ... 256 entries total
];
```

### Cách Tính CRC Table Entry

Mỗi entry trong table được tính theo công thức:

```
FOR i = 0 TO 255:
  crc = i << 8
  FOR j = 0 TO 7:
    IF (crc & 0x8000) != 0:
      crc = (crc << 1) XOR 0x1021
    ELSE:
      crc = crc << 1
  crcTable[i] = crc & 0xFFFF
```

**Lý do sử dụng table**: Thay vì tính toán polynomial division cho mỗi byte, ta lookup pre-computed value → Tăng tốc đáng kể.

## Ví Dụ Tính Toán CRC

### Example 1: Simple String

```
Input: "000201"

════════════════════════════════════════════════

Step 1: String to Hex
stringToHex("000201")
→ "303030323031"

Breakdown:
  "0" → 0x30 → "30"
  "0" → 0x30 → "30"
  "0" → 0x30 → "30"
  "2" → 0x32 → "32"
  "0" → 0x30 → "30"
  "1" → 0x31 → "31"

Step 2: Split into Bytes
bytes = ["30", "30", "30", "32", "30", "31"]

Step 3: Initialize
crc = 0xFFFF

Step 4: Process Each Byte

─────── Byte 0: "30" (48 decimal) ───────
c = 0x30 = 48
j = (48 ^ (0xFFFF >> 8)) & 0xFF
j = (48 ^ 0xFF) & 0xFF = 207
crc = crcTable[207] ^ (0xFFFF << 8)
crc = 0x3EF0 ^ 0xFF00 = 0xC1F0

─────── Byte 1: "30" (48 decimal) ───────
c = 0x30 = 48
j = (48 ^ (0xC1F0 >> 8)) & 0xFF
j = (48 ^ 0xC1) & 0xFF = 177
crc = crcTable[177] ^ (0xC1F0 << 8)
crc = 0xE1F0 ^ 0xF000 = 0x11F0

─────── (Continue for remaining bytes) ───────
...

Step 5: Final XOR
answer = (crc ^ 0) & 0xFFFF
answer = crc & 0xFFFF

Step 6: Convert to Hex
hex = numToHex(answer)
→ "XXXX" (4-digit hex)

════════════════════════════════════════════════

Output: "XXXX" (example)
```

### Example 2: Full QR String (from tests)

```
Input: "00020101021128620011ph.ppmi.p2m...6304"

Steps:
1. stringToHex(input)
   → Very long hex string

2. Split into bytes
   → Array of ~200+ byte pairs

3. Initialize crc = 0xFFFF

4. Process each byte through:
   j = (byte ^ (crc >> 8)) & 0xFF
   crc = crcTable[j] ^ (crc << 8)

5. Final: (crc ^ 0) & 0xFFFF

6. Convert to hex: "9EE7"

Output: "9EE7"
```

**Verification** (từ test):
```typescript
const data = QRPH.substring(0, QRPH.length - 4);
const checksum = QRPH.substring(QRPH.length - 4).toUpperCase();

expect(computeCRC(data)).toEqual(checksum);
// computeCRC("...6304") === "9EE7" ✓
```

## Bit Operations Chi Tiết

### 1. Right Shift (>>)

```
crc >> 8
```

Dịch bit sang phải 8 vị trí, lấy high byte.

```
crc = 0xC1F0
crc >> 8 = 0x00C1

Binary:
1100 0001 1111 0000 >> 8
→ 0000 0000 1100 0001
```

### 2. XOR (^)

```
a ^ b
```

Bitwise exclusive OR.

```
0xC1 ^ 0x30 = 0xF1

Binary:
1100 0001  (0xC1)
0011 0000  (0x30)
---------
1111 0001  (0xF1)
```

### 3. AND (&)

```
a & 0xFF
```

Mask để giữ lại chỉ 8 bit thấp nhất.

```
0x12F1 & 0xFF = 0xF1

Binary:
0001 0010 1111 0001  (0x12F1)
0000 0000 1111 1111  (0xFF)
-------------------
0000 0000 1111 0001  (0xF1)
```

### 4. Left Shift (<<)

```
crc << 8
```

Dịch bit sang trái 8 vị trí, dịch chuyển sang high byte.

```
crc = 0x00F1
crc << 8 = 0xF100

Binary:
0000 0000 1111 0001 << 8
→ 1111 0001 0000 0000
```

## Tại Sao Sử Dụng CRC16?

### Ưu Điểm

1. **Phát hiện lỗi tốt**:
   - Phát hiện 100% single-bit errors
   - Phát hiện 99.998% multi-bit errors
   - Phát hiện burst errors lên đến 16 bits

2. **Hiệu suất cao**:
   - Sử dụng lookup table → O(n) với n = số bytes
   - Không cần phép chia phức tạp

3. **Compact**:
   - Chỉ 4 ký tự trong QR code
   - Đủ mạnh cho dữ liệu QR (~500 chars)

4. **Tiêu chuẩn**:
   - CRC16-CCITT là tiêu chuẩn quốc tế
   - Được sử dụng rộng rãi trong telecom, embedded systems

### So Sánh với Các Phương Pháp Khác

| Method | Size | Error Detection | Performance |
|--------|------|-----------------|-------------|
| Simple Checksum | 2-4 chars | Poor | Very Fast |
| CRC16 | 4 chars | Good | Fast |
| CRC32 | 8 chars | Excellent | Fast |
| MD5 | 32 chars | Excellent | Medium |
| SHA256 | 64 chars | Excellent | Slower |

**EMV chọn CRC16**: Cân bằng tốt giữa kích thước, độ tin cậy và performance.

## Edge Cases và Error Handling

### 1. Empty String

```typescript
computeCRC("")
→ "FFFF"  (Initial value XOR 0)
```

### 2. Non-ASCII Characters

```typescript
computeCRC("Tiếng Việt")
→ Correct hex output

// UTF-8 encoding handles multi-byte characters
// "ế" → 0xE1 0xBA 0xBF (3 bytes)
```

### 3. Very Long Input

```typescript
computeCRC("A".repeat(10000))
→ Valid CRC output

// Time: O(n) where n = input length
// No special handling needed
```

### 4. Checksum Collision

```typescript
// Theoretical: Different inputs can produce same CRC
// Probability: 1 / 65536 (2^16)
// Acceptable for EMVQR use case
```

## Testing và Validation

### Test Cases (từ `src/test/emvqr.spec.ts`)

```typescript
// Test 1: Valid checksum
const data = QRPH.substring(0, QRPH.length - 4);
const checksum = QRPH.substring(QRPH.length - 4);

expect(computeCRC(data)).toEqual(checksum.toUpperCase());
// ✓ Pass

// Test 2: Modified data
const modifiedData = MODIFIED_QRPH.substring(0, MODIFIED_QRPH.length - 4);
const oldChecksum = MODIFIED_QRPH.substring(MODIFIED_QRPH.length - 4);

expect(computeCRC(modifiedData)).not.toEqual(oldChecksum);
// ✓ Detects change

// Test 3: Round-trip
const generated = generateEmvcoQrText(payloadInfo);
const decoded = decodeQrData(generated);
// ✓ Should not throw error
```

### Manual Verification

```javascript
// Generate QR
const qr = generateEmvcoQrText({...});

// Extract checksum
const data = qr.substring(0, qr.length - 4);
const checksum = qr.substring(qr.length - 4);

// Verify
const computed = computeCRC(data);
console.log(computed === checksum);  // Should be true
```

## Performance Considerations

### Time Complexity

```
O(n) where n = input string length
```

**Breakdown**:
- String to hex: O(n)
- Split bytes: O(n)
- Process loop: O(n) iterations, each O(1) lookup
- Hex conversion: O(1)

**Total**: O(n)

### Space Complexity

```
O(n) for hex string + O(1) for table
```

**Table size**: 256 entries × 2 bytes = 512 bytes (pre-allocated)

### Optimization

```typescript
// Pre-computed table (constant time lookup)
const crcTable = [...];  // 256 entries

// Fast bitwise operations (CPU native)
j = (c ^ (crc >> 8)) & 0xFF;
crc = crcTable[j] ^ (crc << 8);
```

**Faster than**: Polynomial division in real-time (~10-100x faster)

## Integration trong EMVQR

### Trong Decode Process

```typescript
// src/emvqr.ts:4-10
const validate = (text: string) => {
  const data = text.substring(0, text.length - 4);
  const checksum = text.substring(text.length - 4).toUpperCase();

  const hash = computeCRC(data);
  return hash === checksum;
};
```

### Trong Encode Process

```typescript
// src/qr-generator.ts:20-22
const dataText = `${convertPayloadToValidQrText(payload)}6304`;
const checksum = computeCRC(dataText);

return `${dataText}${checksum}`;
```

## Debugging Tips

### 1. Verify Intermediate Steps

```typescript
const str = "000201";

// Step by step
const hex = stringToHex(str);
console.log("Hex:", hex);  // "303030323031"

const bytes = hex.match(/../g);
console.log("Bytes:", bytes);  // ["30", "30", "30", "32", "30", "31"]

// Process first byte
let crc = 0xFFFF;
const c = parseInt(bytes[0], 16);
const j = (c ^ (crc >> 8)) & 0xFF;
console.log("j:", j);
console.log("crcTable[j]:", crcTable[j].toString(16));
```

### 2. Compare with Known Good Values

```typescript
// From tests
const KNOWN_GOOD = {
  data: "00020101021128...6304",
  checksum: "9EE7"
};

const computed = computeCRC(KNOWN_GOOD.data);
console.log(computed === KNOWN_GOOD.checksum);  // Should be true
```

### 3. Hexdump Utility

```typescript
function hexdump(str: string) {
  const hex = stringToHex(str);
  console.log(hex.match(/../g).join(' '));
}

hexdump("000201");
// Output: "30 30 30 32 30 31"
```

## Tham Khảo

- [Cấu Trúc Dữ Liệu](./cau-truc-du-lieu.md)
- [Thuật Toán Giải Mã](./thuat-toan-giai-ma.md)
- [Thuật Toán Mã Hóa](./thuat-toan-ma-hoa.md)
- [CRC16-CCITT Wikipedia](https://en.wikipedia.org/wiki/Cyclic_redundancy_check)
- [EMVCo Specification](https://www.emvco.com/specifications/)

## Công Thức Toán Học

### CRC Polynomial

```
P(x) = x^16 + x^12 + x^5 + 1

Binary: 1 0001 0000 0010 0001
Hex:    0x1021
```

### Computational Formula

```
CRC(data) = R(data * x^16 mod P(x))

Where:
  R = Remainder
  P(x) = Polynomial
  mod = Modulo division in GF(2)
```

### Table Generation

```
T[i] = R(i * x^8 mod P(x)) for i = 0 to 255
```

Trong thực tế, ta sử dụng table lookup thay vì tính polynomial division trực tiếp.
