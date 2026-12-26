# SaveApiCashPlanItemExceptionRequest

## Example Usage

```typescript
import { SaveApiCashPlanItemExceptionRequest } from "lapyme/models/operations";

let value: SaveApiCashPlanItemExceptionRequest = {
  idempotencyKey: "<value>",
  cashPlanItemId: "823e2deb-b1dd-4bdf-ae43-291995532d9c",
  occurrenceDate: new Date("2026-04-15"),
  body: {
    kind: "move",
  },
};
```

## Fields

| Field                                                                                                                           | Type                                                                                                                            | Required                                                                                                                        | Description                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `idempotencyKey`                                                                                                                | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | Clave estable para deduplicar reintentos de la misma operación.                                                                 |
| `cashPlanItemId`                                                                                                                | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |
| `occurrenceDate`                                                                                                                | [Date](../../types/rfcdate.md)                                                                                                  | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |
| `body`                                                                                                                          | [operations.SaveApiCashPlanItemExceptionRequestBody](../../models/operations/save-api-cash-plan-item-exception-request-body.md) | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |