# SplitApiCashPlanItemRequest

## Example Usage

```typescript
import { SplitApiCashPlanItemRequest } from "lapyme/models/operations";

let value: SplitApiCashPlanItemRequest = {
  idempotencyKey: "<value>",
  cashPlanItemId: "4528d01d-b978-42b7-8f5c-9dd6171b2855",
  body: {
    fromDate: new Date("2025-04-16"),
  },
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `idempotencyKey`                                                                                               | *string*                                                                                                       | :heavy_check_mark:                                                                                             | Clave estable para deduplicar reintentos de la misma operación.                                                |
| `cashPlanItemId`                                                                                               | *string*                                                                                                       | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `body`                                                                                                         | [operations.SplitApiCashPlanItemRequestBody](../../models/operations/split-api-cash-plan-item-request-body.md) | :heavy_check_mark:                                                                                             | N/A                                                                                                            |