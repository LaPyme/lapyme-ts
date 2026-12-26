# SaveApiCashExpectedDateRequestBody

## Example Usage

```typescript
import { SaveApiCashExpectedDateRequestBody } from "lapyme/models/operations";

let value: SaveApiCashExpectedDateRequestBody = {
  sourceType: "sale",
  sourceId: "6e31ead7-e68e-4712-9e16-8e8ac5caff55",
  expectedDate: new Date("2026-10-03"),
};
```

## Fields

| Field                                                                                                                                | Type                                                                                                                                 | Required                                                                                                                             | Description                                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `sourceType`                                                                                                                         | [models.ApiSharedEnum41a6a4769f](../../models/api-shared-enum41a6a4769f.md)                                                          | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |
| `sourceId`                                                                                                                           | *string*                                                                                                                             | :heavy_check_mark:                                                                                                                   | ID of the sale, the purchase or the check.                                                                                           |
| `installmentPosition`                                                                                                                | *number*                                                                                                                             | :heavy_minus_sign:                                                                                                                   | Position of the installment. Defaults to 1, which is also the position of a document without installments. Leave it out for a check. |
| `expectedDate`                                                                                                                       | [Date](../../types/rfcdate.md)                                                                                                       | :heavy_check_mark:                                                                                                                   | Day on which the money is expected to move.                                                                                          |
| `note`                                                                                                                               | *string*                                                                                                                             | :heavy_minus_sign:                                                                                                                   | Replaces the note. Omit it to leave the date without a note.                                                                         |