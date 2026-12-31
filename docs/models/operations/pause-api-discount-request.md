# PauseApiDiscountRequest

## Example Usage

```typescript
import { PauseApiDiscountRequest } from "lapyme/models/operations";

let value: PauseApiDiscountRequest = {
  idempotencyKey: "<value>",
  discountId: "f16e1780-3b7f-40d8-894e-d797bc65efae",
};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `idempotencyKey`                                                | *string*                                                        | :heavy_check_mark:                                              | Clave estable para deduplicar reintentos de la misma operación. |
| `discountId`                                                    | *string*                                                        | :heavy_check_mark:                                              | N/A                                                             |