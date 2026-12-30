# SaveApiCashPlanItemExceptionRequestBody

## Example Usage

```typescript
import { SaveApiCashPlanItemExceptionRequestBody } from "lapyme/models/operations";

let value: SaveApiCashPlanItemExceptionRequestBody = {
  kind: "move",
};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `kind`                                                                      | [models.ApiSharedEnum1a3963dfd7](../../models/api-shared-enum1a3963dfd7.md) | :heavy_check_mark:                                                          | N/A                                                                         |
| `newDate`                                                                   | [Date](../../types/rfcdate.md)                                              | :heavy_minus_sign:                                                          | Required for move only.                                                     |
| `newAmount`                                                                 | *number*                                                                    | :heavy_minus_sign:                                                          | Positive cents. Required for amount only.                                   |