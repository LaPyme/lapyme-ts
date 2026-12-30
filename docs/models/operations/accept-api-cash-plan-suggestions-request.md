# AcceptApiCashPlanSuggestionsRequest

## Example Usage

```typescript
import { AcceptApiCashPlanSuggestionsRequest } from "lapyme/models/operations";

let value: AcceptApiCashPlanSuggestionsRequest = {
  idempotencyKey: "<value>",
  body: {
    suggestions: [
      {
        accountId: "a044fa0d-6b30-44ad-8312-db41ac7b44fb",
        direction: "inflow",
      },
    ],
  },
};
```

## Fields

| Field                                                                                                                          | Type                                                                                                                           | Required                                                                                                                       | Description                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `idempotencyKey`                                                                                                               | *string*                                                                                                                       | :heavy_check_mark:                                                                                                             | Clave estable para deduplicar reintentos de la misma operación.                                                                |
| `body`                                                                                                                         | [operations.AcceptApiCashPlanSuggestionsRequestBody](../../models/operations/accept-api-cash-plan-suggestions-request-body.md) | :heavy_check_mark:                                                                                                             | N/A                                                                                                                            |