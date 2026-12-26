# DeleteApiCashPlanItemRequest

## Example Usage

```typescript
import { DeleteApiCashPlanItemRequest } from "lapyme/models/operations";

let value: DeleteApiCashPlanItemRequest = {
  idempotencyKey: "<value>",
  cashPlanItemId: "1c30d0d8-9a94-4951-add5-fa16bebea6f8",
};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `idempotencyKey`                                                | *string*                                                        | :heavy_check_mark:                                              | Clave estable para deduplicar reintentos de la misma operación. |
| `cashPlanItemId`                                                | *string*                                                        | :heavy_check_mark:                                              | N/A                                                             |