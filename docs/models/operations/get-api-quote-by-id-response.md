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
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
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
      discountSource: null,
      discountId: "1384682a-6217-4b84-b536-5577b32c7b47",
      discountName: "<value>",
      discountAmount: 653201,
      discountPercentage: 2715.42,
      total: 939818,
      createdAt: new Date("2026-07-21T16:22:21.673Z"),
      updatedAt: new Date("2026-09-15T02:58:59.346Z"),
      salespersonId: "a1f81422-efbc-4cac-80f6-d132cd5ede2d",
      salespersonMemberId: "bea52e21-e43c-4546-8d0e-77f79d9c5008",
      priceListId: "e44d8be2-d99b-4a39-ad1f-890ef11b1ab0",
      pricesIncludeTax: true,
      voucherType: 90,
      pricingArsPerUsdRate: "<value>",
      expiresAt: new Date("2026-04-26T05:15:36.201Z"),
      notes: "<value>",
      items: [],
    },
  },
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `headers`                                                                  | Record<string, *string*[]>                                                 | :heavy_check_mark:                                                         | N/A                                                                        |
| `result`                                                                   | [models.ApiQuoteDetailResponse](../../models/api-quote-detail-response.md) | :heavy_check_mark:                                                         | N/A                                                                        |