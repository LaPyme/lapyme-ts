# ArchiveApiCashPlanScenarioRequest

## Example Usage

```typescript
import { ArchiveApiCashPlanScenarioRequest } from "lapyme/models/operations";

let value: ArchiveApiCashPlanScenarioRequest = {
  idempotencyKey: "<value>",
  cashPlanScenarioId: "932dbee0-9dc7-43b5-8cbe-88b69315ad96",
};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `idempotencyKey`                                                | *string*                                                        | :heavy_check_mark:                                              | Clave estable para deduplicar reintentos de la misma operación. |
| `cashPlanScenarioId`                                            | *string*                                                        | :heavy_check_mark:                                              | N/A                                                             |