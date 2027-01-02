# UpdateApiCashProjectionSettingsResponseBody

Treasury result or immutable replay

## Example Usage

```typescript
import { UpdateApiCashProjectionSettingsResponseBody } from "lapyme/models/operations";

let value: UpdateApiCashProjectionSettingsResponseBody = {
  requestId: "<id>",
  data: {
    object: "cash_projection_settings",
    minimumBalance: 321946,
  },
};
```

## Fields

| Field                                                                                                                 | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `requestId`                                                                                                           | *string*                                                                                                              | :heavy_check_mark:                                                                                                    | N/A                                                                                                                   |
| `data`                                                                                                                | [operations.UpdateApiCashProjectionSettingsData](../../models/operations/update-api-cash-projection-settings-data.md) | :heavy_check_mark:                                                                                                    | N/A                                                                                                                   |