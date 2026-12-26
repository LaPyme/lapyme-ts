# ListApiCashProjectionItemsRequest

## Example Usage

```typescript
import { ListApiCashProjectionItemsRequest } from "lapyme/models/operations";

let value: ListApiCashProjectionItemsRequest = {
  row: "receivables",
  period: "overdue",
};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `scenarioId`                                                                | *string*                                                                    | :heavy_minus_sign:                                                          | N/A                                                                         |
| `periodSize`                                                                | [models.ApiSharedEnum7f563a65eb](../../models/api-shared-enum7f563a65eb.md) | :heavy_minus_sign:                                                          | Six calendar months or thirteen seven-day periods from today.               |
| `overdue`                                                                   | [models.ApiSharedEnumda84b39b6b](../../models/api-shared-enumda84b39b6b.md) | :heavy_minus_sign:                                                          | Count overdue documents and checks in every balance, or leave them out.     |
| `row`                                                                       | *operations.ListApiCashProjectionItemsRow*                                  | :heavy_check_mark:                                                          | Row key: a document group, or the ID of a cash plan item.                   |
| `period`                                                                    | *"overdue"*                                                                 | :heavy_check_mark:                                                          | Start date of a period, or overdue.                                         |
| `limit`                                                                     | *number*                                                                    | :heavy_minus_sign:                                                          | N/A                                                                         |
| `cursor`                                                                    | *string*                                                                    | :heavy_minus_sign:                                                          | N/A                                                                         |