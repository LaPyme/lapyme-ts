# CreateApiBankAccountRequest

## Example Usage

```typescript
import { CreateApiBankAccountRequest } from "lapyme/models/operations";

let value: CreateApiBankAccountRequest = {
  idempotencyKey: "<value>",
  body: {
    bankName: "<value>",
    accountName: "<value>",
  },
};
```

## Fields

| Field                                                                                 | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `idempotencyKey`                                                                      | *string*                                                                              | :heavy_check_mark:                                                                    | Clave estable para deduplicar reintentos de la misma operación.                       |
| `body`                                                                                | [models.ApiBankAccountCreateRequest](../../models/api-bank-account-create-request.md) | :heavy_check_mark:                                                                    | N/A                                                                                   |