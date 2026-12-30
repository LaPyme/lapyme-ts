# UpdateApiCashPlanItemRequest

## Example Usage

```typescript
import { UpdateApiCashPlanItemRequest } from "lapyme/models/operations";

let value: UpdateApiCashPlanItemRequest = {
  idempotencyKey: "<value>",
  cashPlanItemId: "bc5e2b7a-c15b-424c-88d9-227ebaa5f55a",
  body: {},
};
```

## Fields

| Field                                                                                                            | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `idempotencyKey`                                                                                                 | *string*                                                                                                         | :heavy_check_mark:                                                                                               | Clave estable para deduplicar reintentos de la misma operación.                                                  |
| `cashPlanItemId`                                                                                                 | *string*                                                                                                         | :heavy_check_mark:                                                                                               | N/A                                                                                                              |
| `body`                                                                                                           | [operations.UpdateApiCashPlanItemRequestBody](../../models/operations/update-api-cash-plan-item-request-body.md) | :heavy_check_mark:                                                                                               | N/A                                                                                                              |