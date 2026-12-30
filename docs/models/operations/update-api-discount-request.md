# UpdateApiDiscountRequest

## Example Usage

```typescript
import { UpdateApiDiscountRequest } from "lapyme/models/operations";

let value: UpdateApiDiscountRequest = {
  idempotencyKey: "<value>",
  discountId: "b6642224-36bd-404a-a527-e7717de17d66",
  body: {},
};
```

## Fields

| Field                                                                                                  | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `idempotencyKey`                                                                                       | *string*                                                                                               | :heavy_check_mark:                                                                                     | Clave estable para deduplicar reintentos de la misma operación.                                        |
| `discountId`                                                                                           | *string*                                                                                               | :heavy_check_mark:                                                                                     | N/A                                                                                                    |
| `body`                                                                                                 | [operations.UpdateApiDiscountRequestBody](../../models/operations/update-api-discount-request-body.md) | :heavy_check_mark:                                                                                     | N/A                                                                                                    |