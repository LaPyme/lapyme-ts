# SaveApiCashPlanItemExceptionResponse

## Example Usage

```typescript
import { SaveApiCashPlanItemExceptionResponse } from "lapyme/models/operations";

let value: SaveApiCashPlanItemExceptionResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "cash_plan_item",
      id: "8f12bd73-2d79-40d0-99ed-1c70ac9ef5ef",
      scenarioId: "9b8b89da-04d0-4033-8bf3-9f8b0c7914b2",
      direction: "outflow",
      description: "jealously phew as brr shallow navigate phew scholarship",
      contactId: "193f44fb-2a5f-4b4a-b316-ee132341dfda",
      contactName: "<value>",
      accountId: "a5618b32-ecb3-4dc0-8699-b63777179799",
      accountName: "<value>",
      cashFlowBucket: "supplier_payments",
      amountMode: "history",
      historyRule: "monthly_average_3m",
      amount: 497919,
      startDate: new Date("2025-07-06"),
      frequency: "monthly",
      interval: 893365,
      endDate: new Date("2025-06-06"),
      occurrenceCount: 520604,
      changeKind: "amount",
      changeValue: 8349.9,
      source: "suggestion",
      exceptions: [],
      createdAt: new Date("2024-03-26T20:41:35.786Z"),
      updatedAt: new Date("2024-11-27T13:38:54.536Z"),
    },
  },
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `headers`                                                                       | Record<string, *string*[]>                                                      | :heavy_check_mark:                                                              | N/A                                                                             |
| `result`                                                                        | [models.ApiSharedObject618ee8a93a](../../models/api-shared-object618ee8a93a.md) | :heavy_check_mark:                                                              | N/A                                                                             |