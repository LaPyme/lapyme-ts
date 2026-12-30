# SaveApiCashExpectedDateResponse

## Example Usage

```typescript
import { SaveApiCashExpectedDateResponse } from "lapyme/models/operations";

let value: SaveApiCashExpectedDateResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "cash_expected_date",
      id: "853bf84f-a94c-4baf-a77c-34e92dcdf262",
      sourceType: "purchase",
      sourceId: "93b16a2e-ef79-407f-851f-be58df0a6fca",
      installmentPosition: 580574,
      dueDate: new Date("2024-04-24"),
      originalDueDate: new Date("2024-12-23"),
      originalAmount: 257067,
      expectedDate: new Date("2024-04-09"),
      applies: true,
      note: "<value>",
      updatedAt: new Date("2024-10-09T15:26:51.579Z"),
    },
  },
};
```

## Fields

| Field                                                                                                                  | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                              | Record<string, *string*[]>                                                                                             | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `result`                                                                                                               | [operations.SaveApiCashExpectedDateResponseBody](../../models/operations/save-api-cash-expected-date-response-body.md) | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |