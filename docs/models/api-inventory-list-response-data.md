# ApiInventoryListResponseData

## Example Usage

```typescript
import { ApiInventoryListResponseData } from "lapyme/models";

let value: ApiInventoryListResponseData = {
  warehouse: {
    object: "warehouse",
    id: "63cc75df-5907-4b47-bba6-d9f1dcbe4467",
    name: "<value>",
    address: "490 Turcotte Manor",
    isDefault: true,
    isActive: false,
  },
  items: [
    {
      object: "inventory_item",
      productId: "37a30d3f-f9f8-45f5-b4b5-4a8eda05dd71",
      productName: "<value>",
      sku: "<value>",
      variantOptions: {},
      optionNames: [
        "<value 1>",
        "<value 2>",
        "<value 3>",
      ],
      category: {
        id: "2d8f757f-880c-44ea-a2a2-181f028ad2c8",
        name: "<value>",
      },
      productType: "product",
      stock: {
        available: 6590.46,
        onHand: 1503.83,
        reserved: 7864.31,
        incoming: 3732.15,
      },
    },
  ],
};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `warehouse`                                                                            | [models.ApiSharedObject743a1706af](../models/api-shared-object743a1706af.md)           | :heavy_check_mark:                                                                     | null con below_minimum, que suma todos los depósitos.                                  |
| `items`                                                                                | [models.ApiInventoryListResponseItem](../models/api-inventory-list-response-item.md)[] | :heavy_check_mark:                                                                     | N/A                                                                                    |