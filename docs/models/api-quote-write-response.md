# ApiQuoteWriteResponse

## Example Usage

```typescript
import { ApiQuoteWriteResponse } from "lapyme/models";

let value: ApiQuoteWriteResponse = {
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
      reservedThroughDate: new Date("2026-05-26"),
    },
    subtotal: 596516,
    taxAmount: 501785,
    discountSource: "manual",
    discountId: "6fc1dea1-f39d-446f-aa3e-53bdb04913c8",
    discountName: null,
    discountAmount: 520917,
    discountPercentage: 2461.46,
    total: 647592,
    createdAt: new Date("2024-02-19T06:59:25.367Z"),
    updatedAt: new Date("2024-10-03T17:40:32.841Z"),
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
  warnings: [
    {
      productId: "38cdcabe-c1a8-4ed9-90a8-0bb8e5c05941",
      warehouseId: "c22a63eb-ac92-4fe0-a597-2714a3444bae",
      requestedQuantity: 9975.13,
      availableQuantity: 9595.01,
    },
  ],
};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `requestId`                                                                            | *string*                                                                               | :heavy_check_mark:                                                                     | N/A                                                                                    |
| `data`                                                                                 | [models.ApiQuoteWriteResponseData](../models/api-quote-write-response-data.md)         | :heavy_check_mark:                                                                     | N/A                                                                                    |
| `warnings`                                                                             | [models.ApiQuoteWriteResponseWarning](../models/api-quote-write-response-warning.md)[] | :heavy_check_mark:                                                                     | N/A                                                                                    |