# ApiOrderCreateRequestLine

## Example Usage

```typescript
import { ApiOrderCreateRequestLine } from "lapyme/models";

let value: ApiOrderCreateRequestLine = {
  orderedQuantity: 9924.47,
  unitPrice: 47372,
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `productId`                                                                                | *string*                                                                                   | :heavy_minus_sign:                                                                         | N/A                                                                                        |
| `productNameSnapshot`                                                                      | *string*                                                                                   | :heavy_minus_sign:                                                                         | Si enviás product_id, se toma del catálogo. Obligatorio cuando la línea no tiene producto. |
| `skuSnapshot`                                                                              | *string*                                                                                   | :heavy_minus_sign:                                                                         | Si enviás product_id, se toma del catálogo. Obligatorio cuando la línea no tiene producto. |
| `orderedQuantity`                                                                          | *number*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `unitPrice`                                                                                | *number*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `taxRateId`                                                                                | *number*                                                                                   | :heavy_minus_sign:                                                                         | N/A                                                                                        |
| `discountAmount`                                                                           | *number*                                                                                   | :heavy_minus_sign:                                                                         | N/A                                                                                        |
| `discountPercentage`                                                                       | *number*                                                                                   | :heavy_minus_sign:                                                                         | N/A                                                                                        |