# ApiSharedObject90b9b4acbc

## Example Usage

```typescript
import { ApiSharedObject90b9b4acbc } from "lapyme/models";

let value: ApiSharedObject90b9b4acbc = {
  buyQuantity: 543933,
  discountedQuantity: 267207,
  percentage: 9785.86,
  target: "same",
};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `buyQuantity`                                                                               | *number*                                                                                    | :heavy_check_mark:                                                                          | Units that the customer takes. 3 in a 3x2.                                                  |
| `discountedQuantity`                                                                        | *number*                                                                                    | :heavy_check_mark:                                                                          | How many units have the discount. 1 in a 3x2.                                               |
| `percentage`                                                                                | *number*                                                                                    | :heavy_check_mark:                                                                          | Discount of those units. 100 gives them for free.                                           |
| `target`                                                                                    | [models.ApiSharedEnumea75a9cf26](../models/api-shared-enumea75a9cf26.md)                    | :heavy_check_mark:                                                                          | same discounts units of the same products. other discounts the products of bundle_products. |