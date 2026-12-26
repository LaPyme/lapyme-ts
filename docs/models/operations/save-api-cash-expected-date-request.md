# SaveApiCashExpectedDateRequest

## Example Usage

```typescript
import { SaveApiCashExpectedDateRequest } from "lapyme/models/operations";

let value: SaveApiCashExpectedDateRequest = {
  idempotencyKey: "<value>",
  body: {
    sourceType: "sale",
    sourceId: "f6f22bcd-8940-4e1c-9319-29e345482c0e",
    expectedDate: new Date("2025-12-16"),
  },
};
```

## Fields

| Field                                                                                                                | Type                                                                                                                 | Required                                                                                                             | Description                                                                                                          |
| -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `idempotencyKey`                                                                                                     | *string*                                                                                                             | :heavy_check_mark:                                                                                                   | Clave estable para deduplicar reintentos de la misma operación.                                                      |
| `body`                                                                                                               | [operations.SaveApiCashExpectedDateRequestBody](../../models/operations/save-api-cash-expected-date-request-body.md) | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |