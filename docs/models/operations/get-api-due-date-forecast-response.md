# GetApiDueDateForecastResponse

## Example Usage

```typescript
import { GetApiDueDateForecastResponse } from "lapyme/models/operations";

let value: GetApiDueDateForecastResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [],
  },
  result: {
    requestId: "<id>",
    effectiveScope: "all",
    data: {
      object: "due_date_forecast",
      referenceDate: new Date("2025-03-26"),
      balanceAsOfDate: new Date("2025-11-04"),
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
    },
  },
};
```

## Fields

| Field                                                                                                              | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `headers`                                                                                                          | Record<string, *string*[]>                                                                                         | :heavy_check_mark:                                                                                                 | N/A                                                                                                                |
| `result`                                                                                                           | [operations.GetApiDueDateForecastResponseBody](../../models/operations/get-api-due-date-forecast-response-body.md) | :heavy_check_mark:                                                                                                 | N/A                                                                                                                |