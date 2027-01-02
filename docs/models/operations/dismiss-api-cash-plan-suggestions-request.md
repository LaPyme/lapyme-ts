# DismissApiCashPlanSuggestionsRequest

## Example Usage

```typescript
import { DismissApiCashPlanSuggestionsRequest } from "lapyme/models/operations";

let value: DismissApiCashPlanSuggestionsRequest = {
  idempotencyKey: "<value>",
  body: {
    suggestions: [
      {
        accountId: "3a0fae52-4b4d-404c-9add-3446d46095af",
        direction: "outflow",
      },
    ],
  },
};
```

## Fields

| Field                                                                                                                            | Type                                                                                                                             | Required                                                                                                                         | Description                                                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `idempotencyKey`                                                                                                                 | *string*                                                                                                                         | :heavy_check_mark:                                                                                                               | Clave estable para deduplicar reintentos de la misma operación.                                                                  |
| `body`                                                                                                                           | [operations.DismissApiCashPlanSuggestionsRequestBody](../../models/operations/dismiss-api-cash-plan-suggestions-request-body.md) | :heavy_check_mark:                                                                                                               | N/A                                                                                                                              |