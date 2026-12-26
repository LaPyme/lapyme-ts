# DismissApiCashPlanSuggestionsResponseBody

Treasury result or immutable replay

## Example Usage

```typescript
import { DismissApiCashPlanSuggestionsResponseBody } from "lapyme/models/operations";

let value: DismissApiCashPlanSuggestionsResponseBody = {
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
};
```

## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `requestId`                                                                                                       | *string*                                                                                                          | :heavy_check_mark:                                                                                                | N/A                                                                                                               |
| `data`                                                                                                            | [operations.DismissApiCashPlanSuggestionsData](../../models/operations/dismiss-api-cash-plan-suggestions-data.md) | :heavy_check_mark:                                                                                                | N/A                                                                                                               |