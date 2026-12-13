# GetApiPriceListByIdResponse

## Example Usage

```typescript
import { GetApiPriceListByIdResponse } from "lapyme/models/operations";

let value: GetApiPriceListByIdResponse = {
  headers: {},
  result: {
    requestId: "<id>",
    data: {
      id: "4b2d5e0f-5679-499f-b5f1-268756621269",
      name: "<value>",
      isAutomatic: true,
      automaticPricingMode: "base_price_adjustment",
      adjustmentPercentage: 777.56,
      sourcePriceListId: "c6ce5028-6ee0-4bd9-af26-d417c9f40547",
      taxInclusive: true,
      voucherKind: "invoice",
      createdAt: new Date("2026-10-13T01:07:25.558Z"),
      object: "price_list",
    },
  },
};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `headers`                                                                           | Record<string, *string*[]>                                                          | :heavy_check_mark:                                                                  | N/A                                                                                 |
| `result`                                                                            | [models.ApiPriceListDetailResponse](../../models/api-price-list-detail-response.md) | :heavy_check_mark:                                                                  | N/A                                                                                 |