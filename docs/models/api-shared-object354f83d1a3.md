# ApiSharedObject354f83d1a3

## Example Usage

```typescript
import { ApiSharedObject354f83d1a3 } from "lapyme/models";

let value: ApiSharedObject354f83d1a3 = {
  object: "price_list_price",
  priceListId: "cb66ffbb-23f2-4622-b769-f9cad5fb5daf",
  productId: "8b573f97-acaa-48c3-a167-936227ccd4f4",
  currency: "ARS",
  taxInclusive: true,
  taxRate: {
    id: 961021,
    value: 5831.27,
  },
  isExempt: true,
  calculation: {
    origin: "base_fallback",
    type: "base_price",
    sourcePriceListId: "51b5d6c6-9044-46a1-a495-3db07d353b46",
  },
  status: "priced",
  unitPrice: 531347,
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `object`                                                                                      | *"price_list_price"*                                                                          | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `priceListId`                                                                                 | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `productId`                                                                                   | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `sku`                                                                                         | *string*                                                                                      | :heavy_minus_sign:                                                                            | SKU de la variante. Solo aparece en los resultados del listado que se encontraron con skus[]. |
| `currency`                                                                                    | *"ARS"*                                                                                       | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `taxInclusive`                                                                                | *boolean*                                                                                     | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `taxRate`                                                                                     | [models.ApiSharedObjecta3133edce3](../models/api-shared-objecta3133edce3.md)                  | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `isExempt`                                                                                    | *boolean*                                                                                     | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `calculation`                                                                                 | [models.ApiSharedObjectf2ec33bd59](../models/api-shared-objectf2ec33bd59.md)                  | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `status`                                                                                      | *"priced"*                                                                                    | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `unitPrice`                                                                                   | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |