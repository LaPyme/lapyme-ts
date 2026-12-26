# AcceptApiCashPlanSuggestionsSuggestion

## Example Usage

```typescript
import { AcceptApiCashPlanSuggestionsSuggestion } from "lapyme/models/operations";

let value: AcceptApiCashPlanSuggestionsSuggestion = {
  accountId: "573f8543-5319-4ba5-95db-1236179df75d",
  direction: "inflow",
};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `accountId`                                                                 | *string*                                                                    | :heavy_check_mark:                                                          | Account of the suggestion.                                                  |
| `direction`                                                                 | [models.ApiSharedEnumba3dc7ee2b](../../models/api-shared-enumba3dc7ee2b.md) | :heavy_check_mark:                                                          | N/A                                                                         |
| `description`                                                               | *string*                                                                    | :heavy_minus_sign:                                                          | Name of the item. Defaults to the suggested one.                            |