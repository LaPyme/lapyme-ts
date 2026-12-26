# ListApiCashExpectedDatesResponseBody

Treasury result or immutable replay

## Example Usage

```typescript
import { ListApiCashExpectedDatesResponseBody } from "lapyme/models/operations";

let value: ListApiCashExpectedDatesResponseBody = {
  requestId: "<id>",
  data: [
    {
      object: "cash_expected_date",
      id: "d97207f8-4bdf-4f8b-983d-f2697f2e13c4",
      sourceType: "check",
      sourceId: "425637eb-0be0-4017-bbf4-7dea04b117d8",
      installmentPosition: 530278,
      dueDate: new Date("2025-10-24"),
      originalDueDate: new Date("2025-09-12"),
      originalAmount: 758002,
      expectedDate: new Date("2025-07-16"),
      applies: false,
      note: "<value>",
      updatedAt: new Date("2024-09-23T18:46:20.723Z"),
    },
  ],
  object: "list",
  url: "https://juvenile-expense.name",
  hasMore: true,
  nextCursor: "<value>",
};
```

## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `requestId`                                                                       | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `data`                                                                            | [models.ApiSharedObject01514afe5c](../../models/api-shared-object01514afe5c.md)[] | :heavy_check_mark:                                                                | N/A                                                                               |
| `object`                                                                          | *"list"*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `url`                                                                             | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `hasMore`                                                                         | *boolean*                                                                         | :heavy_check_mark:                                                                | N/A                                                                               |
| `nextCursor`                                                                      | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |