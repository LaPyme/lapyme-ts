# GetApiDueDateForecastData

## Example Usage

```typescript
import { GetApiDueDateForecastData } from "lapyme/models/operations";

let value: GetApiDueDateForecastData = {
  object: "due_date_forecast",
  referenceDate: new Date("2025-04-09"),
  balanceAsOfDate: new Date("2025-05-27"),
  functionalCurrency: "ARS",
  periods: [],
  groups: {
    overdue: {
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
    },
    undated: {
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
    },
    afterPeriod: {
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
    },
    creditsAndAdvances: {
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
    },
  },
  upcomingCash: {
    inflows: 739634,
    outflows: 89408,
    net: 820841,
    itemCount: 328577,
    unvaluedCheckCount: 118589,
  },
  aging: {
    payables: 119607,
    receivables: 892064,
  },
};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `object`                                                                                                | [operations.GetApiDueDateForecastObject](../../models/operations/get-api-due-date-forecast-object.md)   | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `referenceDate`                                                                                         | [Date](../../types/rfcdate.md)                                                                          | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `balanceAsOfDate`                                                                                       | [Date](../../types/rfcdate.md)                                                                          | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `functionalCurrency`                                                                                    | [operations.FunctionalCurrency](../../models/operations/functional-currency.md)                         | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `periods`                                                                                               | [operations.GetApiDueDateForecastPeriod](../../models/operations/get-api-due-date-forecast-period.md)[] | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `groups`                                                                                                | [operations.Groups](../../models/operations/groups.md)                                                  | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `upcomingCash`                                                                                          | [models.ApiSharedObject2ebcc69a3d](../../models/api-shared-object2ebcc69a3d.md)                         | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `aging`                                                                                                 | [operations.Aging](../../models/operations/aging.md)                                                    | :heavy_check_mark:                                                                                      | N/A                                                                                                     |