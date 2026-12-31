# ApiInventoryListResponse

## Example Usage

```typescript
import { ApiInventoryListResponse } from "lapyme/models";

let value: ApiInventoryListResponse = {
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
  url: "https://well-documented-airbus.biz/",
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `requestId`                                                                          | *string*                                                                             | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `data`                                                                               | [models.ApiInventoryListResponseData](../models/api-inventory-list-response-data.md) | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `hasMore`                                                                            | *boolean*                                                                            | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `nextCursor`                                                                         | *string*                                                                             | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `object`                                                                             | [models.ApiSharedEnum8d46e1ec20](../models/api-shared-enum8d46e1ec20.md)             | :heavy_check_mark:                                                                   | List-envelope discriminator.                                                         |
| `url`                                                                                | *string*                                                                             | :heavy_check_mark:                                                                   | Requested list path.                                                                 |