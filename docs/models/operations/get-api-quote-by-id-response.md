# GetApiQuoteByIdResponse

## Example Usage

```typescript
import { GetApiQuoteByIdResponse } from "lapyme/models/operations";

let value: GetApiQuoteByIdResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "quote",
      id: "9cbff48f-aba4-4fbc-a9f5-78136f1f24c0",
      number: 671034,
      formattedNumber: "<value>",
      customerId: "0c5cd6ba-8817-4f1a-96d2-0d2efe05e1b6",
      customerLocationId: "add4f800-087c-4bbd-9285-3481d836ef92",
      currency: "ARS",
      status: "rejected",
      convertedSaleId: "d80fbb1a-28d0-4ca0-ad49-7bc114b66bad",
      reservation: {
        status: "active",
        reservedThroughDate: new Date("2026-05-26"),
      },
      subtotal: 196250,
      taxAmount: 119067,
      discountAmount: 60755,
      discountPercentage: 1016.27,
      total: 233860,
      createdAt: new Date("2025-07-09T06:34:48.934Z"),
      updatedAt: new Date("2024-11-30T21:23:27.495Z"),
      salespersonId: "82a6217b-8453-4655-b77b-32c7b47c8ab4",
      salespersonMemberId: "eaa1f814-22ef-4bcc-8ac0-f6d132cd5ede",
      priceListId: "39bea52e-21e4-43c5-846d-0e77f79d9c50",
      pricesIncludeTax: true,
      voucherType: 90,
      pricingArsPerUsdRate: "<value>",
      expiresAt: new Date("2024-12-05T02:53:26.815Z"),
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
    },
  },
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `headers`                                                                  | Record<string, *string*[]>                                                 | :heavy_check_mark:                                                         | N/A                                                                        |
| `result`                                                                   | [models.ApiQuoteDetailResponse](../../models/api-quote-detail-response.md) | :heavy_check_mark:                                                         | N/A                                                                        |