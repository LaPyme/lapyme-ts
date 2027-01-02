# ApiclearCheckRequest

## Example Usage

```typescript
import { ApiclearCheckRequest } from "lapyme/models";

let value: ApiclearCheckRequest = {
  clearedAt: new Date("2027-03-31"),
};
```

## Fields

| Field                                                                                                         | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `clearedAt`                                                                                                   | [Date](../types/rfcdate.md)                                                                                   | :heavy_check_mark:                                                                                            | N/A                                                                                                           |
| `clearingMethod`                                                                                              | [models.ClearingMethod](../models/clearing-method.md)                                                         | :heavy_minus_sign:                                                                                            | How the bank paid an own check. Defaults to `deposito`, the only value a deposited third-party check accepts. |