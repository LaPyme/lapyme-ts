# UpdateApiCashPlanScenarioRequest

## Example Usage

```typescript
import { UpdateApiCashPlanScenarioRequest } from "lapyme/models/operations";

let value: UpdateApiCashPlanScenarioRequest = {
  idempotencyKey: "<value>",
  cashPlanScenarioId: "dce00ff9-edbd-48c7-8e5a-e98d07023f9d",
  body: {
    name: "<value>",
  },
};
```

## Fields

| Field                                                                                                                    | Type                                                                                                                     | Required                                                                                                                 | Description                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `idempotencyKey`                                                                                                         | *string*                                                                                                                 | :heavy_check_mark:                                                                                                       | Clave estable para deduplicar reintentos de la misma operación.                                                          |
| `cashPlanScenarioId`                                                                                                     | *string*                                                                                                                 | :heavy_check_mark:                                                                                                       | N/A                                                                                                                      |
| `body`                                                                                                                   | [operations.UpdateApiCashPlanScenarioRequestBody](../../models/operations/update-api-cash-plan-scenario-request-body.md) | :heavy_check_mark:                                                                                                       | N/A                                                                                                                      |