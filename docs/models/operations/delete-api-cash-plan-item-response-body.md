# DeleteApiCashPlanItemResponseBody

Treasury result or immutable replay

## Example Usage

```typescript
import { DeleteApiCashPlanItemResponseBody } from "lapyme/models/operations";

let value: DeleteApiCashPlanItemResponseBody = {
  requestId: "<id>",
  data: {
    object: "cash_plan_item",
    id: "f3861c08-d619-4810-ad87-9d99ec63db15",
    deleted: true,
  },
};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `requestId`                                                                                       | *string*                                                                                          | :heavy_check_mark:                                                                                | N/A                                                                                               |
| `data`                                                                                            | [operations.DeleteApiCashPlanItemData](../../models/operations/delete-api-cash-plan-item-data.md) | :heavy_check_mark:                                                                                | N/A                                                                                               |