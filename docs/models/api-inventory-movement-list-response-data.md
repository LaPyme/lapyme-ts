# ApiInventoryMovementListResponseData

## Example Usage

```typescript
import { ApiInventoryMovementListResponseData } from "lapyme/models";

let value: ApiInventoryMovementListResponseData = {
  lots: [],
  object: "inventory_movement",
  id: "23540616-0d99-4f93-b0dc-c55f638ec647",
  productId: "6a6b4b8f-8249-4c86-a121-4565c509ee89",
  sku: "<value>",
  productName: "<value>",
  movementType: "<value>",
  quantity: 7100.31,
  balance: 8582.67,
  warehouseBalance: null,
  reservedBalance: null,
  incomingBalance: 1733.11,
  quantityChange: 6273.55,
  reservedQuantityChange: 9601.36,
  incomingQuantityChange: 8227.44,
  reason: "<value>",
  notes: "<value>",
  createdAt: new Date("2026-02-02T16:07:41.188Z"),
  createdBy: "8e275b3b-0a8b-495e-bb2a-576b7fc8cc0c",
  createdByName: "<value>",
  warehouseName: "<value>",
  targetWarehouseName: "<value>",
  otherWarehouseName: "<value>",
  referenceType: "transfer",
  referenceId: "<id>",
  referenceLabel: "<value>",
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `lots`                                                                                        | [models.ApiSharedObject04c94b5884](../models/api-shared-object04c94b5884.md)[]                | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `object`                                                                                      | *"inventory_movement"*                                                                        | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `productId`                                                                                   | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `sku`                                                                                         | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `productName`                                                                                 | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `movementType`                                                                                | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `quantity`                                                                                    | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `balance`                                                                                     | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `warehouseBalance`                                                                            | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `reservedBalance`                                                                             | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `incomingBalance`                                                                             | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `quantityChange`                                                                              | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `reservedQuantityChange`                                                                      | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `incomingQuantityChange`                                                                      | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `reason`                                                                                      | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `notes`                                                                                       | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `createdBy`                                                                                   | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `createdByName`                                                                               | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `warehouseName`                                                                               | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `targetWarehouseName`                                                                         | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `otherWarehouseName`                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `referenceType`                                                                               | [models.ApiSharedEnum69007bb73f](../models/api-shared-enum69007bb73f.md)                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `referenceId`                                                                                 | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `referenceLabel`                                                                              | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |