# ListApiInventoryMovementsResponse

## Example Usage

```typescript
import { ListApiInventoryMovementsResponse } from "lapyme/models/operations";

let value: ListApiInventoryMovementsResponse = {
  headers: {
    "key": [],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    requestId: "<id>",
    data: [
      {
        lots: [],
        object: "inventory_movement",
        id: "714d6b2e-108e-4af8-a398-4aa8ea660ba7",
        productId: "af09020f-da71-4bff-8c1c-11693f8ee4c2",
        sku: "<value>",
        productName: "<value>",
        movementType: "<value>",
        quantity: 3897.15,
        balance: 3740.94,
        warehouseBalance: 8241.49,
        reservedBalance: 9166.97,
        incomingBalance: 4866.35,
        quantityChange: 7918.49,
        reservedQuantityChange: 1914.08,
        incomingQuantityChange: 110.01,
        reason: "<value>",
        notes: "<value>",
        createdAt: new Date("2025-10-07T07:20:59.682Z"),
        createdBy: "37eacf2d-6fac-4e25-bc3c-5a1144404a1c",
        createdByName: null,
        warehouseName: "<value>",
        targetWarehouseName: "<value>",
        otherWarehouseName: "<value>",
        referenceType: "stock_operation",
        referenceId: null,
        referenceLabel: "<value>",
      },
    ],
    hasMore: true,
    nextCursor: "<value>",
    object: "list",
    url: "https://posh-extension.info",
  },
};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `headers`                                                                                       | Record<string, *string*[]>                                                                      | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `result`                                                                                        | [models.ApiInventoryMovementListResponse](../../models/api-inventory-movement-list-response.md) | :heavy_check_mark:                                                                              | N/A                                                                                             |