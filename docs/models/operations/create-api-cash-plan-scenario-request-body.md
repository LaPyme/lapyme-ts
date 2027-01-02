# CreateApiCashPlanScenarioRequestBody

## Example Usage

```typescript
import { CreateApiCashPlanScenarioRequestBody } from "lapyme/models/operations";

let value: CreateApiCashPlanScenarioRequestBody = {
  name: "<value>",
};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `name`                                                                                          | *string*                                                                                        | :heavy_check_mark:                                                                              | Unique in the company.                                                                          |
| `parentId`                                                                                      | *string*                                                                                        | :heavy_minus_sign:                                                                              | Scenario to copy the plan items and their exceptions from. Defaults to the main scenario, Base. |