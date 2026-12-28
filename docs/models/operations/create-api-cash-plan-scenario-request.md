# CreateApiCashPlanScenarioRequest

## Example Usage

```typescript
import { CreateApiCashPlanScenarioRequest } from "lapyme/models/operations";

let value: CreateApiCashPlanScenarioRequest = {
  idempotencyKey: "<value>",
  body: {
    name: "<value>",
  },
};
```

## Fields

| Field                                                                                                                    | Type                                                                                                                     | Required                                                                                                                 | Description                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `idempotencyKey`                                                                                                         | *string*                                                                                                                 | :heavy_check_mark:                                                                                                       | Clave estable para deduplicar reintentos de la misma operación.                                                          |
| `body`                                                                                                                   | [operations.CreateApiCashPlanScenarioRequestBody](../../models/operations/create-api-cash-plan-scenario-request-body.md) | :heavy_check_mark:                                                                                                       | N/A                                                                                                                      |