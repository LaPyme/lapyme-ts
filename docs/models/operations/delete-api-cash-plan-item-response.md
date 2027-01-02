# DeleteApiCashPlanItemResponse

## Example Usage

```typescript
import { DeleteApiCashPlanItemResponse } from "lapyme/models/operations";

let value: DeleteApiCashPlanItemResponse = {
  headers: {
    "key": [],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "cash_plan_item",
      id: "f3861c08-d619-4810-ad87-9d99ec63db15",
      deleted: true,
    },
  },
};
```

## Fields

| Field                                                                                                              | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `headers`                                                                                                          | Record<string, *string*[]>                                                                                         | :heavy_check_mark:                                                                                                 | N/A                                                                                                                |
| `result`                                                                                                           | [operations.DeleteApiCashPlanItemResponseBody](../../models/operations/delete-api-cash-plan-item-response-body.md) | :heavy_check_mark:                                                                                                 | N/A                                                                                                                |