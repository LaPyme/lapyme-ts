# ListApiCashPlanItemsResponse

## Example Usage

```typescript
import { ListApiCashPlanItemsResponse } from "lapyme/models/operations";

let value: ListApiCashPlanItemsResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    requestId: "<id>",
    data: [
      {
        object: "cash_plan_item",
        id: "1487208c-4347-4559-9cd2-866e762d65a3",
        scenarioId: "b5338eeb-e204-47e5-95da-4cf52debfebb",
        direction: "inflow",
        description:
          "creative intend meanwhile embody mortally now heartfelt after",
        contactId: "f6f481a4-6eee-43ce-b459-6bb8e727ec2e",
        contactName: null,
        accountId: null,
        accountName: "<value>",
        cashFlowBucket: "tax_perceptions",
        amountMode: "history",
        historyRule: "monthly_average_12m",
        amount: 841095,
        startDate: new Date("2026-07-03"),
        frequency: "once",
        interval: 875179,
        endDate: new Date("2027-05-10"),
        occurrenceCount: 680013,
        changeKind: "none",
        changeValue: 7769.59,
        source: "manual",
        exceptions: [
          {
            occurrenceDate: new Date("2026-08-11"),
            kind: "amount",
            newDate: new Date("2027-02-15"),
            newAmount: 280298,
          },
        ],
        createdAt: new Date("2027-01-24T05:10:30.073Z"),
        updatedAt: new Date("2026-10-28T12:24:18.544Z"),
      },
    ],
    object: "list",
    url: "https://motionless-march.net",
    hasMore: false,
    nextCursor: "<value>",
  },
};
```

## Fields

| Field                                                                                                            | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                        | Record<string, *string*[]>                                                                                       | :heavy_check_mark:                                                                                               | N/A                                                                                                              |
| `result`                                                                                                         | [operations.ListApiCashPlanItemsResponseBody](../../models/operations/list-api-cash-plan-items-response-body.md) | :heavy_check_mark:                                                                                               | N/A                                                                                                              |