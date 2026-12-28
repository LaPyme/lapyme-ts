# DeleteApiCashPlanItemExceptionRequest

## Example Usage

```typescript
import { DeleteApiCashPlanItemExceptionRequest } from "lapyme/models/operations";

let value: DeleteApiCashPlanItemExceptionRequest = {
  idempotencyKey: "<value>",
  cashPlanItemId: "e62f724d-b962-4cb4-a0d8-3eeee868f53d",
  occurrenceDate: new Date("2025-06-11"),
};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `idempotencyKey`                                                | *string*                                                        | :heavy_check_mark:                                              | Clave estable para deduplicar reintentos de la misma operación. |
| `cashPlanItemId`                                                | *string*                                                        | :heavy_check_mark:                                              | N/A                                                             |
| `occurrenceDate`                                                | [Date](../../types/rfcdate.md)                                  | :heavy_check_mark:                                              | N/A                                                             |