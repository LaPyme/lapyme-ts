# ResumeApiDiscountRequest

## Example Usage

```typescript
import { ResumeApiDiscountRequest } from "lapyme/models/operations";

let value: ResumeApiDiscountRequest = {
  idempotencyKey: "<value>",
  discountId: "17903f9f-c11f-48de-947f-dc1efb4600c5",
};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `idempotencyKey`                                                | *string*                                                        | :heavy_check_mark:                                              | Clave estable para deduplicar reintentos de la misma operación. |
| `discountId`                                                    | *string*                                                        | :heavy_check_mark:                                              | N/A                                                             |