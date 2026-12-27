# AcceptApiCashPlanSuggestionsResponse

## Example Usage

```typescript
import { AcceptApiCashPlanSuggestionsResponse } from "lapyme/models/operations";

let value: AcceptApiCashPlanSuggestionsResponse = {
  headers: {},
  result: {
    requestId: "<id>",
    data: {
      object: "cash_plan_suggestion_acceptance",
      items: [
        {
          object: "cash_plan_item",
          id: "219443e1-e338-4554-9c6f-fe1dfb6ea4e5",
          scenarioId: "1a0e83e7-ba34-4d6e-b144-786c6ed03b3a",
          direction: "outflow",
          description:
            "drat tightly whereas well whether kosher ecliptic yahoo aside",
          contactId: "72f2dbb8-fb92-45c6-8685-5eb82dc704d8",
          contactName: "<value>",
          accountId: "b7d5bc8a-219b-453a-869d-b3f10e2022e2",
          accountName: null,
          cashFlowBucket: "tax_withholdings",
          amountMode: "fixed",
          historyRule: "monthly_average_6m",
          amount: 261164,
          startDate: new Date("2024-12-28"),
          frequency: "monthly",
          interval: 18859,
          endDate: null,
          occurrenceCount: 879293,
          changeKind: "percent",
          changeValue: 9261.7,
          source: "manual",
          exceptions: [],
          createdAt: new Date("2026-05-16T17:55:58.819Z"),
          updatedAt: new Date("2024-09-11T10:21:05.827Z"),
        },
      ],
    },
  },
};
```

## Fields

| Field                                                                                                                            | Type                                                                                                                             | Required                                                                                                                         | Description                                                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                                        | Record<string, *string*[]>                                                                                                       | :heavy_check_mark:                                                                                                               | N/A                                                                                                                              |
| `result`                                                                                                                         | [operations.AcceptApiCashPlanSuggestionsResponseBody](../../models/operations/accept-api-cash-plan-suggestions-response-body.md) | :heavy_check_mark:                                                                                                               | N/A                                                                                                                              |