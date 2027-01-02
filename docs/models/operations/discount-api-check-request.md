# DiscountApiCheckRequest

## Example Usage

```typescript
import { DiscountApiCheckRequest } from "lapyme/models/operations";

let value: DiscountApiCheckRequest = {
  checkId: "446fd38c-4898-4b3c-9bec-1b1a9c1a36c4",
  idempotencyKey: "<value>",
  body: {
    discountDate: new Date("2026-07-24"),
    feeAmount: 914657,
  },
};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `checkId`                                                                   | *string*                                                                    | :heavy_check_mark:                                                          | N/A                                                                         |
| `idempotencyKey`                                                            | *string*                                                                    | :heavy_check_mark:                                                          | Clave estable para deduplicar reintentos de la misma operación.             |
| `body`                                                                      | [models.ApidiscountCheckRequest](../../models/apidiscount-check-request.md) | :heavy_check_mark:                                                          | N/A                                                                         |