# ListApiCashExpectedDatesResponse

## Example Usage

```typescript
import { ListApiCashExpectedDatesResponse } from "lapyme/models/operations";

let value: ListApiCashExpectedDatesResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [
      "<value 1>",
    ],
    "key2": [],
  },
  result: {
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
    url: "https://awesome-cauliflower.info/",
    hasMore: false,
    nextCursor: "<value>",
  },
};
```

## Fields

| Field                                                                                                                    | Type                                                                                                                     | Required                                                                                                                 | Description                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `headers`                                                                                                                | Record<string, *string*[]>                                                                                               | :heavy_check_mark:                                                                                                       | N/A                                                                                                                      |
| `result`                                                                                                                 | [operations.ListApiCashExpectedDatesResponseBody](../../models/operations/list-api-cash-expected-dates-response-body.md) | :heavy_check_mark:                                                                                                       | N/A                                                                                                                      |