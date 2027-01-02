# CashApiCheckRequest

## Example Usage

```typescript
import { CashApiCheckRequest } from "lapyme/models/operations";

let value: CashApiCheckRequest = {
  checkId: "8a48e63c-43c7-454a-b916-d974c171d494",
  idempotencyKey: "<value>",
  body: {
    registerId: "de7565e9-a1a8-49cc-916a-cf43f3874fdd",
    clearedAt: new Date("2026-10-08"),
  },
};
```

## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `checkId`                                                           | *string*                                                            | :heavy_check_mark:                                                  | N/A                                                                 |
| `idempotencyKey`                                                    | *string*                                                            | :heavy_check_mark:                                                  | Clave estable para deduplicar reintentos de la misma operación.     |
| `body`                                                              | [models.ApicashCheckRequest](../../models/apicash-check-request.md) | :heavy_check_mark:                                                  | N/A                                                                 |