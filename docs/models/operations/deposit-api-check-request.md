# DepositApiCheckRequest

## Example Usage

```typescript
import { DepositApiCheckRequest } from "lapyme/models/operations";

let value: DepositApiCheckRequest = {
  checkId: "693371d7-818f-4393-9393-0c14417589fb",
  idempotencyKey: "<value>",
  body: {
    bankAccountId: "f1fa4ed1-4250-4781-bd5a-29f19a7066b1",
    depositDate: new Date("2026-07-21"),
  },
};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `checkId`                                                                 | *string*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `idempotencyKey`                                                          | *string*                                                                  | :heavy_check_mark:                                                        | Clave estable para deduplicar reintentos de la misma operación.           |
| `body`                                                                    | [models.ApidepositCheckRequest](../../models/apideposit-check-request.md) | :heavy_check_mark:                                                        | N/A                                                                       |