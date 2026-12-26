# DismissApiCashPlanSuggestionsRequestBody

## Example Usage

```typescript
import { DismissApiCashPlanSuggestionsRequestBody } from "lapyme/models/operations";

let value: DismissApiCashPlanSuggestionsRequestBody = {
  suggestions: [],
};
```

## Fields

| Field                                                                                                                                          | Type                                                                                                                                           | Required                                                                                                                                       | Description                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `suggestions`                                                                                                                                  | [operations.DismissApiCashPlanSuggestionsSuggestionRequest](../../models/operations/dismiss-api-cash-plan-suggestions-suggestion-request.md)[] | :heavy_check_mark:                                                                                                                             | A dismissed suggestion does not come back in any scenario.                                                                                     |