# DeleteApiDiscountRequest

## Example Usage

```typescript
import { DeleteApiDiscountRequest } from "lapyme/models/operations";

let value: DeleteApiDiscountRequest = {
  idempotencyKey: "<value>",
  discountId: "4bb41701-1fed-4761-a77c-002b9f904700",
};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `idempotencyKey`                                                | *string*                                                        | :heavy_check_mark:                                              | Clave estable para deduplicar reintentos de la misma operación. |
| `discountId`                                                    | *string*                                                        | :heavy_check_mark:                                              | N/A                                                             |