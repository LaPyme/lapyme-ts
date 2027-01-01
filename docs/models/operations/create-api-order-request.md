# CreateApiOrderRequest

## Example Usage

```typescript
import { CreateApiOrderRequest } from "lapyme/models/operations";

let value: CreateApiOrderRequest = {
  idempotencyKey: "<value>",
  body: {
    lines: [],
  },
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `idempotencyKey`                                                         | *string*                                                                 | :heavy_check_mark:                                                       | Clave estable para deduplicar reintentos de la misma operación.          |
| `body`                                                                   | [models.ApiOrderCreateRequest](../../models/api-order-create-request.md) | :heavy_check_mark:                                                       | N/A                                                                      |