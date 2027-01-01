# ListApiInventoryResponse

## Example Usage

```typescript
import { ListApiInventoryResponse } from "lapyme/models/operations";

let value: ListApiInventoryResponse = {
  headers: {
    "key": [],
  },
  result: {
    requestId: "<id>",
    data: {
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
    },
    hasMore: false,
    nextCursor: null,
    object: "list",
    url: "https://posh-hovel.info",
  },
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `headers`                                                                      | Record<string, *string*[]>                                                     | :heavy_check_mark:                                                             | N/A                                                                            |
| `result`                                                                       | [models.ApiInventoryListResponse](../../models/api-inventory-list-response.md) | :heavy_check_mark:                                                             | N/A                                                                            |