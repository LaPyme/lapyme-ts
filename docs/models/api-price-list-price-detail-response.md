# ApiPriceListPriceDetailResponse

## Example Usage

```typescript
import { ApiPriceListPriceDetailResponse } from "lapyme/models";

let value: ApiPriceListPriceDetailResponse = {
  requestId: "<id>",
  data: {
    object: "price_list_price",
    priceListId: "58345061-a2a9-438d-bb08-60c05fa9d020",
    productId: "3b044fb0-4bc9-4575-91fd-b3e9afd24578",
    currency: "ARS",
    taxInclusive: true,
    taxRate: {
      id: 961021,
      value: 5831.27,
    },
    isExempt: false,
    calculation: {
      origin: "base_fallback",
      type: "base_price",
      sourcePriceListId: "51b5d6c6-9044-46a1-a495-3db07d353b46",
    },
    status: "priced",
    unitPrice: 510690,
  },
  pricingRevision: "<value>",
};
```

## Fields

| Field                                        | Type                                         | Required                                     | Description                                  |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| `requestId`                                  | *string*                                     | :heavy_check_mark:                           | N/A                                          |
| `data`                                       | *models.ApiPriceListPriceDetailResponseData* | :heavy_check_mark:                           | N/A                                          |
| `pricingRevision`                            | *string*                                     | :heavy_check_mark:                           | N/A                                          |