# GetApiCashProjectionPeriod

## Example Usage

```typescript
import { GetApiCashProjectionPeriod } from "lapyme/models/operations";

let value: GetApiCashProjectionPeriod = {
  key: "<key>",
  startDate: new Date("2025-09-26"),
  endDateExclusive: new Date("2026-06-26"),
  openingBalance: 291901,
  inflows: 656401,
  outflows: 977913,
  net: 553090,
  closingBalance: 657248,
  mainScenarioClosingBalance: 754853,
  lowestDay: {
    date: new Date("2024-05-25"),
    balance: 825662,
  },
};
```

## Fields

| Field                                                                                                           | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `key`                                                                                                           | *string*                                                                                                        | :heavy_check_mark:                                                                                              | The start date of the period.                                                                                   |
| `startDate`                                                                                                     | [Date](../../types/rfcdate.md)                                                                                  | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `endDateExclusive`                                                                                              | [Date](../../types/rfcdate.md)                                                                                  | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `openingBalance`                                                                                                | *number*                                                                                                        | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `inflows`                                                                                                       | *number*                                                                                                        | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `outflows`                                                                                                      | *number*                                                                                                        | :heavy_check_mark:                                                                                              | Not negative: money that goes out.                                                                              |
| `net`                                                                                                           | *number*                                                                                                        | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `closingBalance`                                                                                                | *number*                                                                                                        | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `mainScenarioClosingBalance`                                                                                    | *number*                                                                                                        | :heavy_check_mark:                                                                                              | The closing balance in the main scenario, to compare. Null when the projection is the one of the main scenario. |
| `lowestDay`                                                                                                     | [models.ApiSharedObjectd2d938f201](../../models/api-shared-objectd2d938f201.md)                                 | :heavy_check_mark:                                                                                              | N/A                                                                                                             |