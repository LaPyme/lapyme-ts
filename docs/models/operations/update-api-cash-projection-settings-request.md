# UpdateApiCashProjectionSettingsRequest

## Example Usage

```typescript
import { UpdateApiCashProjectionSettingsRequest } from "lapyme/models/operations";

let value: UpdateApiCashProjectionSettingsRequest = {
  idempotencyKey: "<value>",
  body: {
    minimumBalance: null,
  },
};
```

## Fields

| Field                                                                                                                                | Type                                                                                                                                 | Required                                                                                                                             | Description                                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `idempotencyKey`                                                                                                                     | *string*                                                                                                                             | :heavy_check_mark:                                                                                                                   | Clave estable para deduplicar reintentos de la misma operación.                                                                      |
| `body`                                                                                                                               | [operations.UpdateApiCashProjectionSettingsRequestBody](../../models/operations/update-api-cash-projection-settings-request-body.md) | :heavy_check_mark:                                                                                                                   | N/A                                                                                                                                  |