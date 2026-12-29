# ApiSharedObjectcb3626cd37

## Example Usage

```typescript
import { ApiSharedObjectcb3626cd37 } from "lapyme/models";

let value: ApiSharedObjectcb3626cd37 = {
  object: "price_list_price",
  priceListId: "b4fb7b2c-2e7c-4c51-8a7e-391df81eeece",
  productId: "c49ca3b3-d8e2-4928-b442-d18926ab3292",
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
  status: "unavailable",
  unitPrice: "<value>",
  unavailableReason: "pricing_input_unavailable",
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
| `status`                                                                                      | *"unavailable"*                                                                               | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `unitPrice`                                                                                   | *any*                                                                                         | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `unavailableReason`                                                                           | *"pricing_input_unavailable"*                                                                 | :heavy_check_mark:                                                                            | N/A                                                                                           |