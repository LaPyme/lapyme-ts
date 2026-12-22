# UpdateApiBankAccountRequest

## Example Usage

```typescript
import { UpdateApiBankAccountRequest } from "lapyme/models/operations";

let value: UpdateApiBankAccountRequest = {
  bankAccountId: "1c51346e-e3b7-4fdb-af39-e2ab2895c71e",
  idempotencyKey: "<value>",
  body: {},
};
```

## Fields

| Field                                                                                 | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `bankAccountId`                                                                       | *string*                                                                              | :heavy_check_mark:                                                                    | N/A                                                                                   |
| `idempotencyKey`                                                                      | *string*                                                                              | :heavy_check_mark:                                                                    | Clave estable para deduplicar reintentos de la misma operación.                       |
| `body`                                                                                | [models.ApiBankAccountUpdateRequest](../../models/api-bank-account-update-request.md) | :heavy_check_mark:                                                                    | N/A                                                                                   |