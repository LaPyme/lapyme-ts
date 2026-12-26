# DataCashProjectionItem

## Example Usage

```typescript
import { DataCashProjectionItem } from "lapyme/models/operations";

let value: DataCashProjectionItem = {
  object: "cash_projection_item",
  sourceType: "<value>",
  sourceId: null,
  journalLineId: "13271434-cfb4-4bae-818b-99193bf9321c",
  installmentPosition: 236013,
  contactId: "88548265-ee40-445e-9d4d-9a198c2ef7d7",
  contactName: "<value>",
  reference: "<value>",
  dueDate: new Date("2026-01-19"),
  functionalAmount: null,
  nativeAmount: 563364,
  nativeCurrency: "<value>",
  href: "<value>",
  expectedDate: new Date("2024-10-19"),
  expectedDateNote: "<value>",
  cashExpectedDateId: "f9a62679-b740-430f-ade3-2f883a8e0c0f",
  expectedDateOutdated: true,
};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `object`                                                                  | *"cash_projection_item"*                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `sourceType`                                                              | *string*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `sourceId`                                                                | *string*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `journalLineId`                                                           | *string*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `installmentPosition`                                                     | *number*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `contactId`                                                               | *string*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `contactName`                                                             | *string*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `reference`                                                               | *string*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `dueDate`                                                                 | [Date](../../types/rfcdate.md)                                            | :heavy_check_mark:                                                        | N/A                                                                       |
| `functionalAmount`                                                        | *number*                                                                  | :heavy_check_mark:                                                        | Signed. Null for a check in another currency without a rate.              |
| `nativeAmount`                                                            | *number*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `nativeCurrency`                                                          | *string*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `href`                                                                    | *string*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `expectedDate`                                                            | [Date](../../types/rfcdate.md)                                            | :heavy_check_mark:                                                        | Day on which the money is expected to move. Null when due_date counts.    |
| `expectedDateNote`                                                        | *string*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `cashExpectedDateId`                                                      | *string*                                                                  | :heavy_check_mark:                                                        | N/A                                                                       |
| `expectedDateOutdated`                                                    | *boolean*                                                                 | :heavy_check_mark:                                                        | The schedule changed after the expected date was set, so due_date counts. |