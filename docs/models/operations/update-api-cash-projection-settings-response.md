# UpdateApiCashProjectionSettingsResponse

## Example Usage

```typescript
import { UpdateApiCashProjectionSettingsResponse } from "lapyme/models/operations";

let value: UpdateApiCashProjectionSettingsResponse = {
  headers: {
    "key": [],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "cash_projection_settings",
      minimumBalance: 321946,
    },
  },
};
```

## Fields

| Field                                                                                                                                  | Type                                                                                                                                   | Required                                                                                                                               | Description                                                                                                                            |
| -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                                              | Record<string, *string*[]>                                                                                                             | :heavy_check_mark:                                                                                                                     | N/A                                                                                                                                    |
| `result`                                                                                                                               | [operations.UpdateApiCashProjectionSettingsResponseBody](../../models/operations/update-api-cash-projection-settings-response-body.md) | :heavy_check_mark:                                                                                                                     | N/A                                                                                                                                    |