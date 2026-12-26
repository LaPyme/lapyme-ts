# ArchiveApiCashPlanScenarioResponse

## Example Usage

```typescript
import { ArchiveApiCashPlanScenarioResponse } from "lapyme/models/operations";

let value: ArchiveApiCashPlanScenarioResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "cash_plan_scenario",
      id: "a96a4a22-20f1-42ce-ad70-f4ee1e2a5309",
      name: "<value>",
      color: "blue",
      isMain: false,
      parentId: "7234c0c4-f9f6-4fce-b23b-0082e393083e",
      archivedAt: new Date("2025-08-19T14:14:54.553Z"),
      createdAt: new Date("2024-08-07T18:20:41.930Z"),
    },
  },
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `headers`                                                                       | Record<string, *string*[]>                                                      | :heavy_check_mark:                                                              | N/A                                                                             |
| `result`                                                                        | [models.ApiSharedObject5466b2160e](../../models/api-shared-object5466b2160e.md) | :heavy_check_mark:                                                              | N/A                                                                             |