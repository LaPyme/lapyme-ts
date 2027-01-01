# ApiInventoryLotListResponse

## Example Usage

```typescript
import { ApiInventoryLotListResponse } from "lapyme/models";

let value: ApiInventoryLotListResponse = {
  requestId: "<id>",
  object: "list",
  url: "https://gullible-scorpion.info",
  data: [
    {
      object: "inventory_lot",
      id: "c0e88689-4a3e-40c7-875a-4105c8fd023a",
      productId: "b01d30f7-34ef-4a96-b6c4-1b8c8171b1f9",
      kind: "serial",
      code: "<value>",
      expirationDate: new Date("2026-12-17"),
      customsDate: new Date("2027-11-03"),
      createdAt: new Date("2025-03-27T19:07:22.531Z"),
      updatedAt: new Date("2025-01-03T02:21:58.987Z"),
      productName: "<value>",
      variantName: "<value>",
      inStock: true,
    },
  ],
  hasMore: true,
  nextCursor: "<value>",
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `requestId`                                                                                   | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `object`                                                                                      | *"list"*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `url`                                                                                         | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `data`                                                                                        | [models.ApiInventoryLotListResponseData](../models/api-inventory-lot-list-response-data.md)[] | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `hasMore`                                                                                     | *boolean*                                                                                     | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `nextCursor`                                                                                  | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |