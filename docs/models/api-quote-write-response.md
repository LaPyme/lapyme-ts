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
    discountAmount: 710695,
    discountPercentage: 2599.13,
    total: 429403,
    createdAt: new Date("2026-11-06T04:06:40.152Z"),
    updatedAt: new Date("2026-05-02T22:30:00.781Z"),
    salespersonId: "dea1f39d-46fa-43e5-83bd-b04913c8a088",
    salespersonMemberId: "0400c8bb-3993-4579-8688-f4081d52cf57",
    priceListId: "7e104a81-35c7-49c5-9cac-1fafbb37ab9b",
    pricesIncludeTax: false,
    voucherType: 90,
    pricingArsPerUsdRate: "<value>",
    expiresAt: new Date("2025-03-01T13:11:42.505Z"),
    notes: "<value>",
    items: [
      {
        object: "quote_line",
        id: "d25ddc21-75d8-4c18-9919-0ad3eba3edfc",
        productId: "b014fe3e-b9db-49c3-8eff-54cb9d8d29ca",
        warehouseId: "24a49275-6d0a-4dfe-b14f-19606e7cafff",
        quantity: 4722.67,
        unitPrice: 382934,
        discount: null,
      },
    ],
    idempotentReplay: true,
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