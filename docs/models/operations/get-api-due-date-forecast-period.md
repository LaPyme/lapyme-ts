# GetApiDueDateForecastPeriod

## Example Usage

```typescript
import { GetApiDueDateForecastPeriod } from "lapyme/models/operations";

let value: GetApiDueDateForecastPeriod = {
  key: "<key>",
  rows: {
    payables: {
      inflows: 125873,
      outflows: 313187,
      net: 482910,
      itemCount: 585559,
      unvaluedCheckCount: 85739,
    },
    receivables: {
      inflows: 785587,
      outflows: 434960,
      net: 794638,
      itemCount: 211725,
      unvaluedCheckCount: 656451,
    },
    issuedChecks: {
      inflows: 335727,
      outflows: 76509,
      net: 257111,
      itemCount: 218499,
      unvaluedCheckCount: 263181,
    },
    receivedChecks: {
      inflows: 892573,
      outflows: 732192,
      net: 772985,
      itemCount: 182191,
      unvaluedCheckCount: 126872,
    },
  },
  totals: {
    inflows: 685408,
    outflows: 347246,
    net: 545835,
    itemCount: 825134,
    unvaluedCheckCount: 346016,
  },
  startDate: new Date("2026-03-14"),
  endDateExclusive: new Date("2026-09-07"),
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `key`                                                                           | *string*                                                                        | :heavy_check_mark:                                                              | N/A                                                                             |
| `rows`                                                                          | [models.ApiSharedObjectbe95c9a3e4](../../models/api-shared-objectbe95c9a3e4.md) | :heavy_check_mark:                                                              | N/A                                                                             |
| `totals`                                                                        | [models.ApiSharedObject2ebcc69a3d](../../models/api-shared-object2ebcc69a3d.md) | :heavy_check_mark:                                                              | N/A                                                                             |
| `startDate`                                                                     | [Date](../../types/rfcdate.md)                                                  | :heavy_check_mark:                                                              | N/A                                                                             |
| `endDateExclusive`                                                              | [Date](../../types/rfcdate.md)                                                  | :heavy_check_mark:                                                              | N/A                                                                             |