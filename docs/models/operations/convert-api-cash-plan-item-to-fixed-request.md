# ConvertApiCashPlanItemToFixedRequest

## Example Usage

```typescript
import { ConvertApiCashPlanItemToFixedRequest } from "lapyme/models/operations";

let value: ConvertApiCashPlanItemToFixedRequest = {
  idempotencyKey: "<value>",
  cashPlanItemId: "42970a31-69c2-4aed-84f2-784b916fa30f",
};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `idempotencyKey`                                                | *string*                                                        | :heavy_check_mark:                                              | Clave estable para deduplicar reintentos de la misma operación. |
| `cashPlanItemId`                                                | *string*                                                        | :heavy_check_mark:                                              | N/A                                                             |