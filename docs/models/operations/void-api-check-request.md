# VoidApiCheckRequest

## Example Usage

```typescript
import { VoidApiCheckRequest } from "lapyme/models/operations";

let value: VoidApiCheckRequest = {
  checkId: "92735219-c199-4a47-81fd-81a8b6412dbd",
  idempotencyKey: "<value>",
  body: {
    voidedAt: new Date("2024-02-23"),
  },
};
```

## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `checkId`                                                           | *string*                                                            | :heavy_check_mark:                                                  | N/A                                                                 |
| `idempotencyKey`                                                    | *string*                                                            | :heavy_check_mark:                                                  | Clave estable para deduplicar reintentos de la misma operación.     |
| `body`                                                              | [models.ApivoidCheckRequest](../../models/apivoid-check-request.md) | :heavy_check_mark:                                                  | N/A                                                                 |