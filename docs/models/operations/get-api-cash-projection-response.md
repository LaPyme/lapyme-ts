# GetApiCashProjectionResponse

## Example Usage

```typescript
import { GetApiCashProjectionResponse } from "lapyme/models/operations";

let value: GetApiCashProjectionResponse = {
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
      object: "cash_projection",
      referenceDate: new Date("2024-02-16"),
      periodSize: "week",
      overdue: "include",
      scenarioId: "4a99ad39-be50-46dc-8c84-038059447716",
      functionalCurrency: "ARS",
      openingBalance: {
        amount: 312451,
        sources: [
          {
            id: "772f3cdc-ca6a-44af-b844-32caf47bab7f",
            type: "register",
            name: "<value>",
            amount: 649296,
            exact: false,
          },
        ],
      },
      periods: [],
      days: [],
      overdueTotals: {
        inflows: 541298,
        outflows: 566264,
      },
      rows: [
        {
          key: "<key>",
          direction: "outflow",
          kind: "plan_item",
          label: "<value>",
          amounts: {
            "key": 644050,
            "key1": 474184,
            "key2": 258434,
          },
        },
      ],
      lowestBalance: {
        amount: 112215,
        periodKey: "<value>",
      },
      lowestDay: {
        date: new Date("2024-05-25"),
        balance: 825662,
      },
      minimumBalance: 46812,
      suggestedMinimumBalance: 98610,
      firstPeriodBelowMinimum: "<value>",
      firstDayBelowMinimum: {
        date: new Date("2024-06-14"),
        balance: 802723,
      },
      outsideBalance: {
        undated: {
          count: 774007,
          amount: 832831,
        },
        afterPeriod: {
          count: 950085,
          amount: 738143,
        },
        creditsAndAdvances: {
          count: 852774,
          amount: 649417,
        },
        cardSettlements: {
          amount: 23376,
        },
      },
      unvaluedCheckCount: 460426,
    },
    effectiveScope: "all",
  },
};
```

## Fields

| Field                                                                                                           | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                       | Record<string, *string*[]>                                                                                      | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `result`                                                                                                        | [operations.GetApiCashProjectionResponseBody](../../models/operations/get-api-cash-projection-response-body.md) | :heavy_check_mark:                                                                                              | N/A                                                                                                             |