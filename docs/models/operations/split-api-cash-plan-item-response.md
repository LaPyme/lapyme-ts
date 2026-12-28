# SplitApiCashPlanItemResponse

## Example Usage

```typescript
import { SplitApiCashPlanItemResponse } from "lapyme/models/operations";

let value: SplitApiCashPlanItemResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "cash_plan_item_split",
      endedItem: {
        object: "cash_plan_item",
        id: "cb5ef201-f761-41aa-9196-2633518c6a6a",
        scenarioId: "6a7b3468-e9af-494c-9b2e-839273ffb757",
        direction: "inflow",
        description: "round nor mild converse transom alongside undergo",
        contactId: "973df3a9-4d69-4f46-96bf-78ccf43b849f",
        contactName: "<value>",
        accountId: "4af427ec-2600-4871-bd5e-34bf2c2aafce",
        accountName: "<value>",
        cashFlowBucket: "tax_withholdings",
        amountMode: "history",
        historyRule: "monthly_average_12m",
        amount: 868060,
        startDate: new Date("2025-12-14"),
        frequency: "monthly",
        interval: 686740,
        endDate: new Date("2024-07-16"),
        occurrenceCount: 390084,
        changeKind: "amount",
        changeValue: 5863.56,
        source: "suggestion",
        exceptions: [],
        createdAt: new Date("2024-08-09T23:44:07.132Z"),
        updatedAt: new Date("2024-09-11T08:06:56.652Z"),
      },
      newItem: {
        object: "cash_plan_item",
        id: "73a52f2d-a916-4a73-98fa-59f790c6a9eb",
        scenarioId: "0198cce5-d843-4ce3-b873-7593c66380a4",
        direction: "inflow",
        description: "regarding sit obscure tail possible guacamole",
        contactId: "1f9fdd8d-fbc1-481d-ac05-de7331d3df21",
        contactName: "<value>",
        accountId: "aa6b3d73-a0b9-4e84-8792-5816553ca903",
        accountName: "<value>",
        cashFlowBucket: "card_commissions",
        amountMode: "fixed",
        historyRule: "monthly_average_3m",
        amount: 559,
        startDate: new Date("2024-09-18"),
        frequency: "yearly",
        interval: 794437,
        endDate: new Date("2024-10-17"),
        occurrenceCount: 102710,
        changeKind: "none",
        changeValue: 4806.52,
        source: "suggestion",
        exceptions: [
          {
            occurrenceDate: new Date("2025-08-11"),
            kind: "amount",
            newDate: new Date("2026-02-14"),
            newAmount: 280298,
          },
        ],
        createdAt: new Date("2024-05-29T08:17:44.963Z"),
        updatedAt: new Date("2026-09-13T00:34:35.266Z"),
      },
    },
  },
};
```

## Fields

| Field                                                                                                            | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                        | Record<string, *string*[]>                                                                                       | :heavy_check_mark:                                                                                               | N/A                                                                                                              |
| `result`                                                                                                         | [operations.SplitApiCashPlanItemResponseBody](../../models/operations/split-api-cash-plan-item-response-body.md) | :heavy_check_mark:                                                                                               | N/A                                                                                                              |