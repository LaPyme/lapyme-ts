# ApiStockMovementRequest

## Example Usage

```typescript
import { ApiStockMovementRequest } from "lapyme/models";

let value: ApiStockMovementRequest = {
  warehouseId: "cad7377e-e02b-4b42-8059-ee390e61dd37",
  mode: "replace",
  operationDate: "<value>",
  reason: "<value>",
  items: [],
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `warehouseId`                                                                        | *string*                                                                             | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `mode`                                                                               | [models.ApiStockMovementRequestMode](../models/api-stock-movement-request-mode.md)   | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `direction`                                                                          | [models.Direction](../models/direction.md)                                           | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `operationDate`                                                                      | *string*                                                                             | :heavy_check_mark:                                                                   | Fecha ISO (YYYY-MM-DD) u hora ISO 8601 completa.                                     |
| `reason`                                                                             | *string*                                                                             | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `notes`                                                                              | *string*                                                                             | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `items`                                                                              | [models.ApiStockMovementRequestItem](../models/api-stock-movement-request-item.md)[] | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `confirmNearDuplicate`                                                               | *string*                                                                             | :heavy_minus_sign:                                                                   | Only once the user confirms a near-duplicate 409: its metadata.confirmation.         |