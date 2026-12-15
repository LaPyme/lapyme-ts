# ApplyApiCreditNoteData

## Example Usage

```typescript
import { ApplyApiCreditNoteData } from "lapyme/models/operations";

let value: ApplyApiCreditNoteData = {
  object: "credit_note_application_result",
  creditNoteId: "b0bf5430-bb88-4531-a82e-2c648c7ceef9",
  appliedAmount: 9543,
  remainingCreditBalance: 351053,
  applications: [],
  idempotentReplay: false,
};
```

## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `object`                                                                          | *"credit_note_application_result"*                                                | :heavy_check_mark:                                                                | N/A                                                                               |
| `creditNoteId`                                                                    | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `appliedAmount`                                                                   | *number*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `remainingCreditBalance`                                                          | *number*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `applications`                                                                    | [models.ApiSharedObject140b7747d7](../../models/api-shared-object140b7747d7.md)[] | :heavy_check_mark:                                                                | N/A                                                                               |
| `idempotentReplay`                                                                | *boolean*                                                                         | :heavy_check_mark:                                                                | N/A                                                                               |