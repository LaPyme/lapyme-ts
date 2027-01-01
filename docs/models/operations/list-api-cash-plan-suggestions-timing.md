# ListApiCashPlanSuggestionsTiming

on_date when one day had at least 80% of the cash of the month in 4 or more of the last 6 full months. Otherwise spread over the month. An accepted item keeps it.

## Example Usage

```typescript
import { ListApiCashPlanSuggestionsTiming } from "lapyme/models/operations";

let value: ListApiCashPlanSuggestionsTiming = "spread";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"on_date" | "spread" | Unrecognized<string>
```