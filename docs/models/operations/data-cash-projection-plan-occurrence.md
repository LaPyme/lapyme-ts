# DataCashProjectionPlanOccurrence

## Example Usage

```typescript
import { DataCashProjectionPlanOccurrence } from "lapyme/models/operations";

let value: DataCashProjectionPlanOccurrence = {
  object: "cash_projection_plan_occurrence",
  cashPlanItemId: "ef92e4fe-ac44-4cac-8856-e2b9d6555a68",
  description: "but speedily vanish shrilly amid hollow",
  amountMode: "history",
  historyRule: "monthly_average_6m",
  occurrenceDate: new Date("2025-12-20"),
  timing: "spread",
  date: new Date("2024-12-21"),
  lastDate: new Date("2026-12-20"),
  exception: "skip",
  planAmount: 955171,
  remainingAmount: 780430,
};
```

## Fields

| Field                                                                                                           | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `object`                                                                                                        | *"cash_projection_plan_occurrence"*                                                                             | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `cashPlanItemId`                                                                                                | *string*                                                                                                        | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `description`                                                                                                   | *string*                                                                                                        | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `amountMode`                                                                                                    | [models.ApiSharedEnum2a73bf5722](../../models/api-shared-enum2a73bf5722.md)                                     | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `historyRule`                                                                                                   | [models.ApiSharedEnum6d3e910b4a](../../models/api-shared-enum6d3e910b4a.md)                                     | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `occurrenceDate`                                                                                                | [Date](../../types/rfcdate.md)                                                                                  | :heavy_check_mark:                                                                                              | The date of the schedule. It identifies the occurrence.                                                         |
| `timing`                                                                                                        | [operations.ListApiCashProjectionItemsTiming](../../models/operations/list-api-cash-projection-items-timing.md) | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `date`                                                                                                          | [Date](../../types/rfcdate.md)                                                                                  | :heavy_check_mark:                                                                                              | The date on which the money moves. For a spread occurrence, its first day in the period.                        |
| `lastDate`                                                                                                      | [Date](../../types/rfcdate.md)                                                                                  | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `exception`                                                                                                     | [models.ApiSharedEnum1a3963dfd7](../../models/api-shared-enum1a3963dfd7.md)                                     | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `planAmount`                                                                                                    | *number*                                                                                                        | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `remainingAmount`                                                                                               | *number*                                                                                                        | :heavy_check_mark:                                                                                              | The part of the plan in the balance of the period.                                                              |