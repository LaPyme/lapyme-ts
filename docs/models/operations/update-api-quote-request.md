# UpdateApiQuoteRequest

## Example Usage

```typescript
import { UpdateApiQuoteRequest } from "lapyme/models/operations";

let value: UpdateApiQuoteRequest = {
  quoteId: "13e7038f-2df7-4b56-a9cc-d76a6f6e5f88",
  idempotencyKey: "<value>",
  body: {
    customerId: "c2f6965a-a2dc-4655-8d4c-2554e9070562",
    items: [],
  },
};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `quoteId`                                                       | *string*                                                        | :heavy_check_mark:                                              | ID del presupuesto                                              |
| `idempotencyKey`                                                | *string*                                                        | :heavy_check_mark:                                              | Clave estable para deduplicar reintentos de la misma operación. |
| `body`                                                          | [models.ApiQuoteRequest](../../models/api-quote-request.md)     | :heavy_check_mark:                                              | N/A                                                             |