# GetApiCashProjectionData

## Example Usage

```typescript
import { GetApiCashProjectionData } from "lapyme/models/operations";

let value: GetApiCashProjectionData = {
  object: "cash_projection",
  referenceDate: new Date("2027-01-29"),
  periodSize: "month",
  overdue: "exclude",
  scenarioId: "24dcaed2-e80b-4fb7-8e7a-cb203bb9b48c",
  functionalCurrency: "ARS",
  openingBalance: {
    amount: 312451,
    sources: [
      {
        id: "772f3cdc-ca6a-44af-b844-32caf47bab7f",
        type: "register",
        name: "<value>",
        amount: 649296,
        exact: false,
      },
    ],
  },
  periods: [
    {
      key: "<key>",
      startDate: new Date("2025-11-23"),
      endDateExclusive: new Date("2027-04-24"),
      openingBalance: 958302,
      inflows: 856024,
      outflows: 272404,
      net: 778636,
      closingBalance: 579518,
      mainScenarioClosingBalance: 966419,
      lowestDay: {
        date: new Date("2025-05-26"),
        balance: 825662,
      },
    },
  ],
  days: [
    {
      date: new Date("2025-08-31"),
      balance: 489976,
      mainScenarioBalance: 730587,
    },
  ],
  overdueTotals: {
    inflows: 541298,
    outflows: 566264,
  },
  rows: [
    {
      key: "<key>",
      direction: "outflow",
      kind: "plan_item",
      label: "<value>",
      amounts: {
        "key": 644050,
        "key1": 474184,
        "key2": 258434,
      },
    },
  ],
  lowestBalance: {
    amount: 112215,
    periodKey: "<value>",
  },
  lowestDay: {
    date: new Date("2025-05-26"),
    balance: 825662,
  },
  minimumBalance: 292334,
  suggestedMinimumBalance: 370160,
  firstPeriodBelowMinimum: "<value>",
  firstDayBelowMinimum: {
    date: new Date("2025-06-15"),
    balance: 802723,
  },
  outsideBalance: {
    undated: {
      count: 774007,
      amount: 832831,
    },
    afterPeriod: {
      count: 950085,
      amount: 738143,
    },
    creditsAndAdvances: {
      count: 852774,
      amount: 649417,
    },
    cardSettlements: {
      amount: 23376,
    },
  },
  unvaluedCheckCount: 370108,
};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `object`                                                                                             | *"cash_projection"*                                                                                  | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `referenceDate`                                                                                      | [Date](../../types/rfcdate.md)                                                                       | :heavy_check_mark:                                                                                   | Today in the time zone of the company.                                                               |
| `periodSize`                                                                                         | [operations.PeriodSize](../../models/operations/period-size.md)                                      | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `overdue`                                                                                            | [operations.Overdue](../../models/operations/overdue.md)                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `scenarioId`                                                                                         | *string*                                                                                             | :heavy_check_mark:                                                                                   | Null for the main scenario before the first write of the plan.                                       |
| `functionalCurrency`                                                                                 | *"ARS"*                                                                                              | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `openingBalance`                                                                                     | [operations.OpeningBalance](../../models/operations/opening-balance.md)                              | :heavy_check_mark:                                                                                   | Active bank accounts, registers and safes. Credit cards are left out.                                |
| `periods`                                                                                            | [operations.GetApiCashProjectionPeriod](../../models/operations/get-api-cash-projection-period.md)[] | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `days`                                                                                               | [operations.Day](../../models/operations/day.md)[]                                                   | :heavy_check_mark:                                                                                   | The balance at the end of each day, from today.                                                      |
| `overdueTotals`                                                                                      | [operations.OverdueTotals](../../models/operations/overdue-totals.md)                                | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `rows`                                                                                               | [operations.GetApiCashProjectionRow](../../models/operations/get-api-cash-projection-row.md)[]       | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `lowestBalance`                                                                                      | [operations.LowestBalance](../../models/operations/lowest-balance.md)                                | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `lowestDay`                                                                                          | [models.ApiSharedObjectd2d938f201](../../models/api-shared-objectd2d938f201.md)                      | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `minimumBalance`                                                                                     | *number*                                                                                             | :heavy_check_mark:                                                                                   | The minimum that the company set, or null.                                                           |
| `suggestedMinimumBalance`                                                                            | *number*                                                                                             | :heavy_check_mark:                                                                                   | The average monthly cash outflow of the last 3 full months. Null without history.                    |
| `firstPeriodBelowMinimum`                                                                            | *string*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `firstDayBelowMinimum`                                                                               | [models.ApiSharedObjectd2d938f201](../../models/api-shared-objectd2d938f201.md)                      | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `outsideBalance`                                                                                     | [operations.OutsideBalance](../../models/operations/outside-balance.md)                              | :heavy_check_mark:                                                                                   | Not in any balance. Amounts are signed: negative is money to pay.                                    |
| `unvaluedCheckCount`                                                                                 | *number*                                                                                             | :heavy_check_mark:                                                                                   | Checks in another currency without a rate, so without an amount in ARS.                              |