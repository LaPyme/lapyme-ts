# Day

## Example Usage

```typescript
import { Day } from "lapyme/models/operations";

let value: Day = {
  date: new Date("2025-07-15"),
  balance: 734511,
  mainScenarioBalance: 486850,
};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `date`                                                                                      | [Date](../../types/rfcdate.md)                                                              | :heavy_check_mark:                                                                          | N/A                                                                                         |
| `balance`                                                                                   | *number*                                                                                    | :heavy_check_mark:                                                                          | N/A                                                                                         |
| `mainScenarioBalance`                                                                       | *number*                                                                                    | :heavy_check_mark:                                                                          | The balance in the main scenario. Null when the projection is the one of the main scenario. |