# CreateApiQuoteResponse

## Example Usage

```typescript
import { CreateApiQuoteResponse } from "lapyme/models/operations";

let value: CreateApiQuoteResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [
      "<value 1>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "quote",
      id: "e1f6792d-bdf1-436e-879a-57d2a35b6aee",
      number: 282162,
      formattedNumber: "<value>",
      customerId: "a0d2c022-bf76-43ee-a6be-ecbda2bdb3f5",
      customerLocationId: "ad58b947-89b6-4f38-b79a-7a900a2baa5d",
      currency: "ARS",
      status: "accepted",
      convertedSaleId: "05d46011-b1dc-4399-a32b-6817455bc8d1",
      reservation: {
        status: "active",
        reservedThroughDate: new Date("2027-05-26"),
      },
      subtotal: 596516,
      taxAmount: 501785,
      discountSource: "manual",
      discountId: "6fc1dea1-f39d-446f-aa3e-53bdb04913c8",
      discountName: null,
      discountAmount: 520917,
      discountPercentage: 2461.46,
      total: 647592,
      createdAt: new Date("2025-02-19T05:54:39.633Z"),
      updatedAt: new Date("2025-10-04T11:36:57.117Z"),
      salespersonId: null,
      salespersonMemberId: null,
      priceListId: "8bb39935-7968-48f4-8081-d52cf57287e1",
      pricesIncludeTax: false,
      voucherType: 90,
      pricingArsPerUsdRate: "<value>",
      expiresAt: null,
      notes: "<value>",
      items: [],
      idempotentReplay: false,
    },
    warnings: [],
  },
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `headers`                                                                | Record<string, *string*[]>                                               | :heavy_check_mark:                                                       | N/A                                                                      |
| `result`                                                                 | [models.ApiQuoteWriteResponse](../../models/api-quote-write-response.md) | :heavy_check_mark:                                                       | N/A                                                                      |