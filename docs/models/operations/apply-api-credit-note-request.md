# ApplyApiCreditNoteRequest

## Example Usage

```typescript
import { ApplyApiCreditNoteRequest } from "lapyme/models/operations";

let value: ApplyApiCreditNoteRequest = {
  creditNoteId: "b4a75636-3d4b-459a-b9b8-9061046f1499",
  idempotencyKey: "<value>",
  body: {
    applications: [],
  },
};
```

## Fields

| Field                                                                                                     | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `creditNoteId`                                                                                            | *string*                                                                                                  | :heavy_check_mark:                                                                                        | ID de la nota de crédito emitida                                                                          |
| `idempotencyKey`                                                                                          | *string*                                                                                                  | :heavy_check_mark:                                                                                        | Clave estable para deduplicar reintentos de la misma operación.                                           |
| `body`                                                                                                    | [operations.ApplyApiCreditNoteRequestBody](../../models/operations/apply-api-credit-note-request-body.md) | :heavy_check_mark:                                                                                        | N/A                                                                                                       |