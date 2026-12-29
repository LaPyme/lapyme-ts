# DismissApiCashPlanSuggestionsResponse

## Example Usage

```typescript
import { DismissApiCashPlanSuggestionsResponse } from "lapyme/models/operations";

let value: DismissApiCashPlanSuggestionsResponse = {
  headers: {
    "key": [],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "cash_plan_suggestion_dismissal",
      suggestions: [
        {
          accountId: "e5f70343-d920-4137-908c-b94ba39af7fe",
          direction: "outflow",
        },
      ],
    },
  },
};
```

## Fields

| Field                                                                                                                              | Type                                                                                                                               | Required                                                                                                                           | Description                                                                                                                        |
| ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                                          | Record<string, *string*[]>                                                                                                         | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |
| `result`                                                                                                                           | [operations.DismissApiCashPlanSuggestionsResponseBody](../../models/operations/dismiss-api-cash-plan-suggestions-response-body.md) | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |