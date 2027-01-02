# DeleteApiCashExpectedDateRequest

## Example Usage

```typescript
import { DeleteApiCashExpectedDateRequest } from "lapyme/models/operations";

let value: DeleteApiCashExpectedDateRequest = {
  idempotencyKey: "<value>",
  cashExpectedDateId: "eef7e03b-dc58-492e-8481-619645f9530f",
};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `idempotencyKey`                                                | *string*                                                        | :heavy_check_mark:                                              | Clave estable para deduplicar reintentos de la misma operación. |
| `cashExpectedDateId`                                            | *string*                                                        | :heavy_check_mark:                                              | N/A                                                             |