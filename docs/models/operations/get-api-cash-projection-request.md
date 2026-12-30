# GetApiCashProjectionRequest

## Example Usage

```typescript
import { GetApiCashProjectionRequest } from "lapyme/models/operations";

let value: GetApiCashProjectionRequest = {};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `scenarioId`                                                                | *string*                                                                    | :heavy_minus_sign:                                                          | N/A                                                                         |
| `periodSize`                                                                | [models.ApiSharedEnum7f563a65eb](../../models/api-shared-enum7f563a65eb.md) | :heavy_minus_sign:                                                          | Six calendar months or thirteen seven-day periods from today.               |
| `overdue`                                                                   | [models.ApiSharedEnumda84b39b6b](../../models/api-shared-enumda84b39b6b.md) | :heavy_minus_sign:                                                          | Count overdue documents and checks in every balance, or leave them out.     |