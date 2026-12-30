# CreateApiCashPlanItemRequest

## Example Usage

```typescript
import { CreateApiCashPlanItemRequest } from "lapyme/models/operations";

let value: CreateApiCashPlanItemRequest = {
  idempotencyKey: "<value>",
  body: {
    direction: "outflow",
    description: "chip how though",
    startDate: new Date("2026-08-31"),
    frequency: "once",
  },
};
```

## Fields

| Field                                                                                                            | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `idempotencyKey`                                                                                                 | *string*                                                                                                         | :heavy_check_mark:                                                                                               | Clave estable para deduplicar reintentos de la misma operación.                                                  |
| `body`                                                                                                           | [operations.CreateApiCashPlanItemRequestBody](../../models/operations/create-api-cash-plan-item-request-body.md) | :heavy_check_mark:                                                                                               | N/A                                                                                                              |