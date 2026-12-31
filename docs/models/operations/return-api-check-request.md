# ReturnApiCheckRequest

## Example Usage

```typescript
import { ReturnApiCheckRequest } from "lapyme/models/operations";

let value: ReturnApiCheckRequest = {
  checkId: "01b620a0-749e-49f0-8683-775413572a93",
  idempotencyKey: "<value>",
  body: {
    returnedAt: new Date("2024-08-18"),
    reason: "<value>",
  },
};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `checkId`                                                               | *string*                                                                | :heavy_check_mark:                                                      | N/A                                                                     |
| `idempotencyKey`                                                        | *string*                                                                | :heavy_check_mark:                                                      | Clave estable para deduplicar reintentos de la misma operación.         |
| `body`                                                                  | [models.ApireturnCheckRequest](../../models/apireturn-check-request.md) | :heavy_check_mark:                                                      | N/A                                                                     |