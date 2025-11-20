# Ví Dụ và Use Cases

## Tổng Quan

Tài liệu này cung cấp các ví dụ thực tế và use cases phổ biến khi sử dụng EMVQR Parser.

## Mục Lục

1. [Decode QR Code Cơ Bản](#1-decode-qr-code-cơ-bản)
2. [Encode/Generate QR Code](#2-encodegenerate-qr-code)
3. [QR Code có Số Tiền](#3-qr-code-có-số-tiền)
4. [QR Code với Additional Data](#4-qr-code-với-additional-data)
5. [Custom Payment System](#5-custom-payment-system)
6. [Error Handling](#6-error-handling)
7. [Validation và Security](#7-validation-và-security)
8. [Integration Patterns](#8-integration-patterns)

---

## 1. Decode QR Code Cơ Bản

### Use Case: Parse QR từ Scanner

Bạn có một QR code từ máy quét và muốn trích xuất thông tin merchant.

```typescript
import { decodeQrData } from 'emvqr-parser';

// QR string từ scanner
const qrString = '00020101021128620011ph.ppmi.p2m0111GXCHPHM2XXX032121702000005469871609905030005204581453036085802PH5917S and R MBTC 91826006Taguig6104163062650012ph.ppmi.qrph0308SRSU002005212170500000669901340940708GEN0035163049EE7';

try {
  const parsed = decodeQrData(qrString);

  // Trích xuất thông tin merchant
  const merchantName = parsed['59'].data;
  const merchantCity = parsed['60'].data;
  const countryCode = parsed['58'].data;

  console.log('Merchant:', merchantName);      // "S and R MBTC 9182"
  console.log('City:', merchantCity);          // "Taguig"
  console.log('Country:', countryCode);        // "PH"

  // Trích xuất thông tin giao dịch
  const currency = parsed['53'].data;          // "608" (Philippine Peso)
  const categoryCode = parsed['52'].data;      // "5814"

  console.log('Currency:', currency);
  console.log('Category:', categoryCode);

} catch (error) {
  console.error('QR không hợp lệ:', error.message);
}
```

### Output

```javascript
{
  '00': { id: '00', name: 'Payload Format Indicator', len: 2, data: '01' },
  '01': { id: '01', name: 'Point of Initiation Method', len: 2, data: '11' },
  '28': {
    id: '28',
    name: 'Merchant Account Information',
    len: 62,
    data: {
      '00': { id: '00', name: 'Globally Unique Identifier', len: 11, data: 'ph.ppmi.p2m' },
      '01': { id: '01', name: 'Context Specific Data', len: 11, data: 'GXCHPHM2XXX' },
      '03': { id: '03', name: 'Context Specific Data', len: 21, data: '217020000054698716099' },
      '05': { id: '05', name: 'Context Specific Data', len: 3, data: '000' }
    }
  },
  '52': { id: '52', name: 'Merchant Category Code', len: 4, data: '5814' },
  '53': { id: '53', name: 'Transaction Currency', len: 3, data: '608' },
  '58': { id: '58', name: 'Country Code', len: 2, data: 'PH' },
  '59': { id: '59', name: 'Merchant Name', len: 17, data: 'S and R MBTC 9182' },
  '60': { id: '60', name: 'Merchant City', len: 6, data: 'Taguig' },
  '61': { id: '61', name: 'Postal Code', len: 4, data: '1630' },
  '62': {
    id: '62',
    name: 'Additional Data Field Template',
    len: 65,
    data: {
      '00': { id: '00', name: 'Globally Unique Identifier', len: 12, data: 'ph.ppmi.qrph' },
      '03': { id: '03', name: 'Additional Data Field', len: 8, data: 'SRSU0020' },
      '05': { id: '05', name: 'Additional Data Field', len: 21, data: '217050000066990134094' },
      '07': { id: '07', name: 'Additional Data Field', len: 8, data: 'GEN00351' }
    }
  },
  '63': { id: '63', name: 'CRC', len: 4, data: '9EE7' }
}
```

---

## 2. Encode/Generate QR Code

### Use Case: Tạo QR Code Static cho Merchant

Merchant muốn tạo QR code tĩnh để khách hàng quét và nhập số tiền.

```typescript
import { generateEmvcoQrText } from 'emvqr-parser';

// Thông tin merchant
const payloadInfo = {
  merchantAccountInfo: {
    globalIdentifier: 'ph.ppmi.p2m',
    paymentNetworkInformation: {
      bankCode: 'GXCHPHM2XXX',
      bankNumber: '217020000054698716099',
      bankBranchCode: '000'
    }
  },
  merchantCategoryCode: '5814',      // Fast food restaurant
  transactionCurrency: '608',         // PHP
  countryCode: 'PH',
  merchantName: 'Coffee Shop ABC',
  merchantCity: 'Manila',
  postalCode: '1000'
};

// Generate QR string
const qrString = generateEmvcoQrText(payloadInfo);

console.log('QR Code:', qrString);

// Có thể dùng thư viện QR code để tạo hình ảnh
// import QRCode from 'qrcode';
// QRCode.toDataURL(qrString).then(url => {
//   console.log('QR Image:', url);
// });
```

### Output

```
00020101021128620011ph.ppmi.p2m0111GXCHPHM2XXX032121702000005469871609905030005204581453036085802PH5916Coffee Shop ABC6006Manila61041000630412AB
```

---

## 3. QR Code có Số Tiền

### Use Case: QR Code Dynamic với Số Tiền Cố Định

Restaurant muốn tạo QR code cho bill cụ thể với số tiền đã định.

```typescript
import { generateEmvcoQrText } from 'emvqr-parser';

const payloadInfo = {
  merchantAccountInfo: {
    globalIdentifier: 'ph.ppmi.p2m',
    paymentNetworkInformation: {
      bankCode: 'GXCHPHM2XXX',
      bankNumber: '217020000054698716099',
      bankBranchCode: '000'
    }
  },
  merchantCategoryCode: '5812',      // Restaurant
  transactionCurrency: '608',         // PHP
  transactionAmount: '1234.50',      // ← Số tiền cố định
  countryCode: 'PH',
  merchantName: 'Restaurant XYZ',
  merchantCity: 'Quezon City'
};

const qrString = generateEmvcoQrText(payloadInfo);

// Decode để verify
const parsed = decodeQrData(qrString);
console.log('Amount:', parsed['54'].data);  // "1234.50"
```

### Use Case: Với Tip/Convenience Fee

```typescript
// Option 1: Prompt user to enter tip
const withTip = {
  ...payloadInfo,
  convenienceFeeIndicator: {
    type: 'optional' as const
  }
};

// Option 2: Fixed fee (e.g., service charge)
const withFixedFee = {
  ...payloadInfo,
  convenienceFeeIndicator: {
    type: 'fixed' as const,
    value: '50.00'  // 50 PHP service charge
  }
};

// Option 3: Percentage fee
const withPercentageFee = {
  ...payloadInfo,
  convenienceFeeIndicator: {
    type: 'percentage' as const,
    value: '5'  // 5% service charge
  }
};

const qr1 = generateEmvcoQrText(withTip);
const qr2 = generateEmvcoQrText(withFixedFee);
const qr3 = generateEmvcoQrText(withPercentageFee);
```

---

## 4. QR Code với Additional Data

### Use Case: Tracking với Reference Numbers

Merchant muốn track giao dịch với bill number và terminal ID.

```typescript
import { generateEmvcoQrText } from 'emvqr-parser';

const payloadInfo = {
  merchantAccountInfo: {
    globalIdentifier: 'ph.ppmi.p2m',
    paymentNetworkInformation: {
      bankCode: 'GXCHPHM2XXX',
      bankNumber: '217020000054698716099',
      bankBranchCode: '000'
    }
  },
  merchantCategoryCode: '5411',      // Grocery store
  transactionCurrency: '608',
  transactionAmount: '567.89',
  countryCode: 'PH',
  merchantName: 'SuperMart Store 5',
  merchantCity: 'Makati',

  // Additional data cho tracking
  additionalDataField: {
    '01': 'BILL-2024-001234',        // Bill Number
    '05': 'REF-ABC-XYZ-123',         // Reference Label
    '07': 'TERMINAL-005',            // Terminal Label
    '08': 'Purchase of groceries'   // Purpose
  }
};

const qrString = generateEmvcoQrText(payloadInfo);

// Decode để verify
const parsed = decodeQrData(qrString);
const additionalData = parsed['62'].data as NestedData;

console.log('Bill:', additionalData['01'].data);        // "BILL-2024-001234"
console.log('Reference:', additionalData['05'].data);   // "REF-ABC-XYZ-123"
console.log('Terminal:', additionalData['07'].data);    // "TERMINAL-005"
console.log('Purpose:', additionalData['08'].data);     // "Purchase of groceries"
```

---

## 5. Custom Payment System

### Use Case: Custom QR PH System

Sử dụng QR PH (Philippines) với custom additional data.

```typescript
import { generateEmvcoQrText } from 'emvqr-parser';

const payloadInfo = {
  merchantAccountInfo: {
    globalIdentifier: 'ph.ppmi.p2m',  // QR PH identifier
    paymentNetworkInformation: {
      bankCode: 'GXCHPHM2XXX',
      bankNumber: '217020000054698716099',
      bankBranchCode: '000'
    }
  },
  merchantCategoryCode: '5814',
  transactionCurrency: '608',
  countryCode: 'PH',
  merchantName: 'Store QRPH',
  merchantCity: 'Manila',

  // Custom additional data for QR PH
  additionalDataField: {
    '00': 'ph.ppmi.qrph',           // Global identifier cho QR PH
    '03': 'QRPH-DATA-001',          // Custom field
    '05': '217050000066990134094',  // Custom field
    '07': 'CUSTOM-INFO'             // Custom field
  }
};

const qrString = generateEmvcoQrText(payloadInfo);

// Khi decode, system sẽ nhận biết custom payment
const parsed = decodeQrData(qrString);
const additionalData = parsed['62'].data as NestedData;

// Custom fields được label là "Additional Data Field"
console.log(additionalData['03'].name);  // "Additional Data Field"
console.log(additionalData['03'].data);  // "QRPH-DATA-001"
```

---

## 6. Error Handling

### Use Case: Xử Lý QR Code Lỗi

```typescript
import { decodeQrData } from 'emvqr-parser';

function processQrCode(qrString: string) {
  try {
    const parsed = decodeQrData(qrString);

    // Validate required fields
    if (!parsed['59'] || !parsed['60']) {
      throw new Error('Missing required merchant information');
    }

    // Check for amount
    const hasAmount = parsed['54'] !== undefined;

    if (hasAmount) {
      const amount = parseFloat(parsed['54'].data as string);
      console.log(`Amount: ${amount} ${getCurrencyCode(parsed['53'].data)}`);
    } else {
      console.log('Static QR - Customer enters amount');
    }

    return {
      success: true,
      data: parsed
    };

  } catch (error) {
    if (error.message === 'Checksum validation failed.') {
      return {
        success: false,
        error: 'QR code bị hỏng hoặc đã bị sửa đổi'
      };
    }

    return {
      success: false,
      error: `Lỗi xử lý QR: ${error.message}`
    };
  }
}

function getCurrencyCode(isoCode: string): string {
  const currencies: Record<string, string> = {
    '608': 'PHP',
    '840': 'USD',
    '702': 'SGD'
  };
  return currencies[isoCode] || isoCode;
}

// Test với QR hợp lệ
const result1 = processQrCode(validQrString);
console.log(result1);  // { success: true, data: {...} }

// Test với QR lỗi
const result2 = processQrCode('invalid-qr-string');
console.log(result2);  // { success: false, error: '...' }
```

### Use Case: Validate Before Generation

```typescript
import { generateEmvcoQrText } from 'emvqr-parser';

interface ValidationResult {
  valid: boolean;
  errors: string[];
}

function validatePayloadInfo(info: any): ValidationResult {
  const errors: string[] = [];

  // Check required fields
  if (!info.merchantAccountInfo) {
    errors.push('merchantAccountInfo is required');
  }

  if (!info.merchantCategoryCode) {
    errors.push('merchantCategoryCode is required');
  } else if (!/^\d{4}$/.test(info.merchantCategoryCode)) {
    errors.push('merchantCategoryCode must be 4 digits');
  }

  if (!info.transactionCurrency) {
    errors.push('transactionCurrency is required');
  } else if (!/^\d{3}$/.test(info.transactionCurrency)) {
    errors.push('transactionCurrency must be 3 digits (ISO 4217)');
  }

  if (!info.countryCode) {
    errors.push('countryCode is required');
  } else if (!/^[A-Z]{2}$/.test(info.countryCode)) {
    errors.push('countryCode must be 2 uppercase letters (ISO 3166-1)');
  }

  if (!info.merchantName) {
    errors.push('merchantName is required');
  } else if (info.merchantName.length > 25) {
    errors.push('merchantName must be <= 25 characters');
  }

  if (!info.merchantCity) {
    errors.push('merchantCity is required');
  } else if (info.merchantCity.length > 15) {
    errors.push('merchantCity must be <= 15 characters');
  }

  // Validate amount format
  if (info.transactionAmount) {
    const amount = parseFloat(info.transactionAmount);
    if (isNaN(amount) || amount <= 0) {
      errors.push('transactionAmount must be a positive number');
    }
  }

  return {
    valid: errors.length === 0,
    errors
  };
}

function safeGenerateQr(info: any): string | null {
  const validation = validatePayloadInfo(info);

  if (!validation.valid) {
    console.error('Validation errors:');
    validation.errors.forEach(err => console.error(`- ${err}`));
    return null;
  }

  try {
    return generateEmvcoQrText(info);
  } catch (error) {
    console.error('Generation error:', error.message);
    return null;
  }
}

// Usage
const qrString = safeGenerateQr(payloadInfo);
if (qrString) {
  console.log('QR generated successfully');
} else {
  console.log('Failed to generate QR');
}
```

---

## 7. Validation và Security

### Use Case: Verify QR Integrity

```typescript
import { decodeQrData, computeCRC } from 'emvqr-parser';

function verifyQrIntegrity(qrString: string): boolean {
  try {
    // Method 1: Decode (internally validates)
    decodeQrData(qrString);
    return true;
  } catch (error) {
    return false;
  }
}

function manualCrcCheck(qrString: string): boolean {
  if (qrString.length < 4) return false;

  const data = qrString.substring(0, qrString.length - 4);
  const checksum = qrString.substring(qrString.length - 4).toUpperCase();

  const computed = computeCRC(data);

  return computed === checksum;
}

// Usage
const qr = '00020101021128...63049EE7';

console.log('Verify method 1:', verifyQrIntegrity(qr));
console.log('Verify method 2:', manualCrcCheck(qr));

// Test tampering detection
const tamperedQr = qr.substring(0, 50) + 'X' + qr.substring(51);
console.log('Tampered QR valid?', verifyQrIntegrity(tamperedQr));  // false
```

### Use Case: Sanitize Merchant Data

```typescript
function sanitizeMerchantName(name: string): string {
  // Remove special characters, keep alphanumeric and spaces
  return name
    .replace(/[^a-zA-Z0-9\s\-]/g, '')
    .substring(0, 25)  // Max length
    .trim();
}

function sanitizeMerchantCity(city: string): string {
  return city
    .replace(/[^a-zA-Z\s]/g, '')
    .substring(0, 15)  // Max length
    .trim();
}

// Usage
const payloadInfo = {
  merchantAccountInfo: {...},
  merchantCategoryCode: '5814',
  transactionCurrency: '608',
  countryCode: 'PH',
  merchantName: sanitizeMerchantName('Cà Phê Sài Gòn #1 ☕'),
  merchantCity: sanitizeMerchantCity('Hồ Chí Minh'),
  // ...
};
```

---

## 8. Integration Patterns

### Pattern 1: POS System Integration

```typescript
// pos-integration.ts
import { generateEmvcoQrText, decodeQrData } from 'emvqr-parser';

class POSQrManager {
  private merchantConfig: any;

  constructor(merchantConfig: any) {
    this.merchantConfig = merchantConfig;
  }

  // Generate QR for bill
  generateBillQr(billData: {
    billNumber: string;
    amount: number;
    terminal: string;
  }): string {
    const payloadInfo = {
      merchantAccountInfo: this.merchantConfig.accountInfo,
      merchantCategoryCode: this.merchantConfig.categoryCode,
      transactionCurrency: this.merchantConfig.currency,
      transactionAmount: billData.amount.toFixed(2),
      countryCode: this.merchantConfig.countryCode,
      merchantName: this.merchantConfig.name,
      merchantCity: this.merchantConfig.city,
      additionalDataField: {
        '01': billData.billNumber,
        '07': billData.terminal,
        '08': 'Bill payment'
      }
    };

    return generateEmvcoQrText(payloadInfo);
  }

  // Verify received QR from customer
  verifyCustomerQr(qrString: string): {
    valid: boolean;
    merchantName?: string;
    amount?: number;
  } {
    try {
      const parsed = decodeQrData(qrString);

      return {
        valid: true,
        merchantName: parsed['59'].data as string,
        amount: parsed['54'] ? parseFloat(parsed['54'].data as string) : undefined
      };
    } catch (error) {
      return { valid: false };
    }
  }
}

// Usage
const posManager = new POSQrManager({
  accountInfo: {
    globalIdentifier: 'ph.ppmi.p2m',
    paymentNetworkInformation: {
      bankCode: 'GXCHPHM2XXX',
      bankNumber: '217020000054698716099',
      bankBranchCode: '000'
    }
  },
  categoryCode: '5812',
  currency: '608',
  countryCode: 'PH',
  name: 'Restaurant ABC',
  city: 'Manila'
});

const qr = posManager.generateBillQr({
  billNumber: 'BILL-001',
  amount: 1234.56,
  terminal: 'POS-01'
});

console.log('QR for customer:', qr);
```

### Pattern 2: E-commerce Integration

```typescript
// ecommerce-integration.ts
import { generateEmvcoQrText } from 'emvqr-parser';

class EcommerceQrService {
  async generateOrderQr(order: {
    orderId: string;
    amount: number;
    customerEmail: string;
  }): Promise<string> {
    const payloadInfo = {
      merchantAccountInfo: {
        globalIdentifier: 'ph.ppmi.p2m',
        paymentNetworkInformation: {
          bankCode: 'GXCHPHM2XXX',
          bankNumber: '217020000054698716099',
          bankBranchCode: '000'
        }
      },
      merchantCategoryCode: '5999',  // Miscellaneous retail
      transactionCurrency: '608',
      transactionAmount: order.amount.toFixed(2),
      countryCode: 'PH',
      merchantName: 'Online Store XYZ',
      merchantCity: 'Manila',
      additionalDataField: {
        '05': order.orderId,           // Reference
        '06': order.customerEmail.substring(0, 20)  // Customer label
      }
    };

    const qrString = generateEmvcoQrText(payloadInfo);

    // Store QR in database for tracking
    await this.saveQrToDatabase(order.orderId, qrString);

    return qrString;
  }

  async saveQrToDatabase(orderId: string, qrString: string): Promise<void> {
    // Database logic
    console.log(`Saved QR for order ${orderId}`);
  }
}

// Usage
const ecomService = new EcommerceQrService();

const qr = await ecomService.generateOrderQr({
  orderId: 'ORD-2024-001234',
  amount: 2599.00,
  customerEmail: '[email protected]'
});

console.log('Order QR:', qr);
```

### Pattern 3: Mobile App Integration

```typescript
// mobile-app-integration.ts
import { generateEmvcoQrText, decodeQrData } from 'emvqr-parser';

class MobileQrService {
  // For merchants: Generate QR to display
  async generateMerchantQr(merchantId: string, amount?: number): Promise<{
    qrString: string;
    qrImageUrl: string;
  }> {
    const merchant = await this.fetchMerchantInfo(merchantId);

    const payloadInfo = {
      merchantAccountInfo: merchant.accountInfo,
      merchantCategoryCode: merchant.categoryCode,
      transactionCurrency: '608',
      ...(amount ? { transactionAmount: amount.toFixed(2) } : {}),
      countryCode: 'PH',
      merchantName: merchant.name,
      merchantCity: merchant.city
    };

    const qrString = generateEmvcoQrText(payloadInfo);

    // Generate QR image
    const qrImageUrl = await this.generateQrImage(qrString);

    return { qrString, qrImageUrl };
  }

  // For customers: Scan and decode QR
  async scanAndDecodeQr(qrString: string): Promise<{
    success: boolean;
    merchantInfo?: any;
    amount?: number;
    error?: string;
  }> {
    try {
      const parsed = decodeQrData(qrString);

      const merchantInfo = {
        name: parsed['59'].data,
        city: parsed['60'].data,
        country: parsed['58'].data,
        category: parsed['52'].data
      };

      const amount = parsed['54']
        ? parseFloat(parsed['54'].data as string)
        : undefined;

      return {
        success: true,
        merchantInfo,
        amount
      };
    } catch (error) {
      return {
        success: false,
        error: error.message
      };
    }
  }

  private async fetchMerchantInfo(merchantId: string): Promise<any> {
    // Fetch from API
    return {
      accountInfo: { /* ... */ },
      categoryCode: '5814',
      name: 'Coffee Shop',
      city: 'Manila'
    };
  }

  private async generateQrImage(qrString: string): Promise<string> {
    // Use QR code library
    // import QRCode from 'qrcode';
    // return await QRCode.toDataURL(qrString);
    return 'data:image/png;base64,...';
  }
}
```

### Pattern 4: Webhook/Callback Integration

```typescript
// webhook-integration.ts
import { decodeQrData } from 'emvqr-parser';

interface PaymentNotification {
  qrString: string;
  timestamp: string;
  status: 'success' | 'failed';
  transactionId: string;
}

class PaymentWebhookHandler {
  async handlePaymentNotification(notification: PaymentNotification): Promise<void> {
    try {
      // Decode QR to extract order info
      const parsed = decodeQrData(notification.qrString);

      const additionalData = parsed['62']?.data as any;
      const orderId = additionalData?.['05']?.data;  // Reference label
      const amount = parsed['54']?.data;

      if (notification.status === 'success') {
        await this.markOrderAsPaid(orderId, {
          amount: parseFloat(amount as string),
          transactionId: notification.transactionId,
          timestamp: notification.timestamp
        });

        console.log(`Order ${orderId} paid successfully`);
      } else {
        await this.handlePaymentFailure(orderId, notification);
      }

    } catch (error) {
      console.error('Error processing webhook:', error);
      throw error;
    }
  }

  private async markOrderAsPaid(orderId: string, paymentInfo: any): Promise<void> {
    // Update database
    console.log(`Marking order ${orderId} as paid`);
  }

  private async handlePaymentFailure(orderId: string, notification: any): Promise<void> {
    // Handle failure
    console.log(`Payment failed for order ${orderId}`);
  }
}
```

---

## 9. Testing Examples

### Unit Test Examples

```typescript
// qr.test.ts
import { generateEmvcoQrText, decodeQrData } from 'emvqr-parser';

describe('EMVQR Integration Tests', () => {
  const merchantInfo = {
    merchantAccountInfo: {
      globalIdentifier: 'ph.ppmi.p2m',
      paymentNetworkInformation: {
        bankCode: 'TESTBANK',
        bankNumber: '12345678901234567890',
        bankBranchCode: '001'
      }
    },
    merchantCategoryCode: '5999',
    transactionCurrency: '608',
    countryCode: 'PH',
    merchantName: 'Test Merchant',
    merchantCity: 'Test City'
  };

  test('should generate and decode QR successfully', () => {
    const qrString = generateEmvcoQrText(merchantInfo);

    expect(qrString).toBeTruthy();
    expect(typeof qrString).toBe('string');

    const decoded = decodeQrData(qrString);

    expect(decoded['59'].data).toBe('Test Merchant');
    expect(decoded['60'].data).toBe('Test City');
    expect(decoded['58'].data).toBe('PH');
  });

  test('should include amount when provided', () => {
    const withAmount = {
      ...merchantInfo,
      transactionAmount: '100.50'
    };

    const qrString = generateEmvcoQrText(withAmount);
    const decoded = decodeQrData(qrString);

    expect(decoded['54']).toBeTruthy();
    expect(decoded['54'].data).toBe('100.50');
  });

  test('should handle additional data fields', () => {
    const withAdditionalData = {
      ...merchantInfo,
      additionalDataField: {
        '05': 'REF123',
        '07': 'TERM001'
      }
    };

    const qrString = generateEmvcoQrText(withAdditionalData);
    const decoded = decodeQrData(qrString);

    const additionalData = decoded['62'].data as any;
    expect(additionalData['05'].data).toBe('REF123');
    expect(additionalData['07'].data).toBe('TERM001');
  });

  test('should reject invalid checksum', () => {
    const qrString = generateEmvcoQrText(merchantInfo);
    const tamperedQr = qrString.substring(0, qrString.length - 1) + 'X';

    expect(() => decodeQrData(tamperedQr)).toThrow('Checksum validation failed');
  });
});
```

---

## 10. Common Pitfalls và Solutions

### Pitfall 1: Merchant Name Too Long

```typescript
// ❌ Bad: Name will be truncated or cause error
const merchantName = 'This is a very long merchant name that exceeds the limit';

// ✅ Good: Truncate to 25 characters
const merchantName = 'This is a very long me'.substring(0, 25);
```

### Pitfall 2: Incorrect Currency Code

```typescript
// ❌ Bad: Using currency symbol
transactionCurrency: 'PHP'

// ✅ Good: Using ISO 4217 numeric code
transactionCurrency: '608'
```

### Pitfall 3: Amount Format

```typescript
// ❌ Bad: Integer without decimals
transactionAmount: '100'

// ✅ Good: With decimal places
transactionAmount: '100.00'
```

### Pitfall 4: Not Handling Nested Data

```typescript
// ❌ Bad: Assuming data is always string
const merchantAccount = parsed['28'].data;
console.log(merchantAccount);  // May be object!

// ✅ Good: Check type first
const merchantAccount = parsed['28'].data;
if (typeof merchantAccount === 'object') {
  const globalId = (merchantAccount as NestedData)['00'].data;
  console.log(globalId);
}
```

---

## Tham Khảo

- [Tài Liệu Chính](./README.md)
- [Cấu Trúc Dữ Liệu](./cau-truc-du-lieu.md)
- [Thuật Toán Giải Mã](./thuat-toan-giai-ma.md)
- [Thuật Toán Mã Hóa](./thuat-toan-ma-hoa.md)
- [CRC16 Checksum](./crc16-checksum.md)
