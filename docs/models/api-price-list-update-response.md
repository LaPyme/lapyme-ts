# ApiPriceListUpdateResponse

## Example Usage

```typescript
import { ApiPriceListUpdateResponse } from "lapyme/models";

let value: ApiPriceListUpdateResponse = {
  requestId: "<id>",
  data: {
    priceList: {
      id: "2958ecfc-7b78-4e54-a06d-c7f62f8663b7",
      name: "<value>",
      isAutomatic: false,
      automaticPricingMode: "base_price_adjustment",
      adjustmentPercentage: 2396.83,
      sourcePriceListId: "70f1cf58-2d51-4353-95d7-f37148b710a2",
      taxInclusive: true,
      voucherKind: "invoice",
      createdAt: new Date("2024-02-24T00:00:53.962Z"),
      object: "price_list",
    },
    shouldSyncPrices: true,
  },
  warnings: [
    "<value 1>",
    "<value 2>",
  ],
};
```

## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `requestId`                                                                               | *string*                                                                                  | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `data`                                                                                    | [models.ApiPriceListUpdateResponseData](../models/api-price-list-update-response-data.md) | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `warnings`                                                                                | *any*[]                                                                                   | :heavy_check_mark:                                                                        | N/A                                                                                       |