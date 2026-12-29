# DeleteApiCashExpectedDateResponseBody

Treasury result or immutable replay

## Example Usage

```typescript
import { DeleteApiCashExpectedDateResponseBody } from "lapyme/models/operations";

let value: DeleteApiCashExpectedDateResponseBody = {
  requestId: "<id>",
  data: {
    object: "cash_expected_date",
    id: "fad0a764-7a99-4585-bbf8-33c064b00998",
    deleted: true,
  },
};
```

## Fields

| Field                                                                                                     | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `requestId`                                                                                               | *string*                                                                                                  | :heavy_check_mark:                                                                                        | N/A                                                                                                       |
| `data`                                                                                                    | [operations.DeleteApiCashExpectedDateData](../../models/operations/delete-api-cash-expected-date-data.md) | :heavy_check_mark:                                                                                        | N/A                                                                                                       |