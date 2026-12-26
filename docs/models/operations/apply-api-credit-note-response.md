# ApplyApiCreditNoteResponse

## Example Usage

```typescript
import { ApplyApiCreditNoteResponse } from "lapyme/models/operations";

let value: ApplyApiCreditNoteResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
  },
  result: {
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
  },
};
```

## Fields

| Field                                                                                                       | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                   | Record<string, *string*[]>                                                                                  | :heavy_check_mark:                                                                                          | N/A                                                                                                         |
| `result`                                                                                                    | [operations.ApplyApiCreditNoteResponseBody](../../models/operations/apply-api-credit-note-response-body.md) | :heavy_check_mark:                                                                                          | N/A                                                                                                         |