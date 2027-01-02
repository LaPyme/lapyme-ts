# ApplyApiCreditNoteResponseBody

Saldo restante de la nota de crédito y aplicaciones registradas

## Example Usage

```typescript
import { ApplyApiCreditNoteResponseBody } from "lapyme/models/operations";

let value: ApplyApiCreditNoteResponseBody = {
  requestId: "<id>",
  data: {
    object: "credit_note_application_result",
    creditNoteId: "0074822f-7506-4973-a927-3b8dd79ab807",
    appliedAmount: 240044,
    remainingCreditBalance: 683321,
    applications: [
      {
        saleId: "b07fd3ab-e53d-47b7-b10c-2b81fa5f7dce",
        appliedAmount: 155543,
      },
    ],
    idempotentReplay: true,
  },
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `requestId`                                                                                | *string*                                                                                   | :heavy_check_mark:                                                                         | N/A                                                                                        |
| `data`                                                                                     | [operations.ApplyApiCreditNoteData](../../models/operations/apply-api-credit-note-data.md) | :heavy_check_mark:                                                                         | N/A                                                                                        |