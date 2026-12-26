# ApiInventoryListResponseItem

## Example Usage

```typescript
import { ApiInventoryListResponseItem } from "lapyme/models";

let value: ApiInventoryListResponseItem = {
  object: "inventory_item",
  productId: "5c9495fc-a6c4-413a-ad2b-cd8559394638",
  productName: "<value>",
  sku: "<value>",
  variantOptions: {},
  optionNames: [],
  category: {
    id: "2d8f757f-880c-44ea-a2a2-181f028ad2c8",
    name: "<value>",
  },
  productType: "kit",
  stock: {
    available: 6590.46,
    onHand: 1503.83,
    reserved: 7864.31,
    incoming: 3732.15,
  },
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `object`                                                                             | *"inventory_item"*                                                                   | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `productId`                                                                          | *string*                                                                             | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `productName`                                                                        | *string*                                                                             | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `sku`                                                                                | *string*                                                                             | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `variantOptions`                                                                     | Record<string, *string*>                                                             | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `optionNames`                                                                        | *string*[]                                                                           | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `category`                                                                           | [models.ApiSharedObject8aeeceaf0f](../models/api-shared-object8aeeceaf0f.md)         | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `productType`                                                                        | [models.ApiSharedEnumff49232140](../models/api-shared-enumff49232140.md)             | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `stock`                                                                              | [models.ApiSharedObject5884d24e45](../models/api-shared-object5884d24e45.md)         | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `minimumStock`                                                                       | *number*                                                                             | :heavy_minus_sign:                                                                   | Solo con below_minimum. Mínimo que usa Reponer: el fijo o, si no hay, el automático. |
| `minimumStockSource`                                                                 | [models.ApiSharedEnume6883ba068](../models/api-shared-enume6883ba068.md)             | :heavy_minus_sign:                                                                   | Solo con below_minimum. Si el mínimo es fijo o automático.                           |
| `salesPerDay`                                                                        | *number*                                                                             | :heavy_minus_sign:                                                                   | Solo con below_minimum. Unidades vendidas por día en los últimos 30 días completos.  |
| `draftQuantity`                                                                      | *number*                                                                             | :heavy_minus_sign:                                                                   | Solo con below_minimum. Unidades en órdenes de compra en borrador.                   |
| `suggestedOrderQuantity`                                                             | *number*                                                                             | :heavy_minus_sign:                                                                   | Solo con below_minimum. Unidades enteras para pedir, como en Reponer.                |