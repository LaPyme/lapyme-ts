# AcceptApiCashPlanSuggestionsRequestBody

## Example Usage

```typescript
import { AcceptApiCashPlanSuggestionsRequestBody } from "lapyme/models/operations";

let value: AcceptApiCashPlanSuggestionsRequestBody = {
  suggestions: [],
};
```

## Fields

| Field                                                                                                                         | Type                                                                                                                          | Required                                                                                                                      | Description                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `scenarioId`                                                                                                                  | *string*                                                                                                                      | :heavy_minus_sign:                                                                                                            | Scenario of the plan. Defaults to the main scenario, Base.                                                                    |
| `suggestions`                                                                                                                 | [operations.AcceptApiCashPlanSuggestionsSuggestion](../../models/operations/accept-api-cash-plan-suggestions-suggestion.md)[] | :heavy_check_mark:                                                                                                            | All are accepted, or none.                                                                                                    |