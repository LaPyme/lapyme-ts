# ApiCategoryDetailResponse

## Example Usage

```typescript
import { ApiCategoryDetailResponse } from "lapyme/models";

let value: ApiCategoryDetailResponse = {
  requestId: "<id>",
  data: {
    object: "category",
    id: "d3fc9535-daeb-4f4c-a067-479d09572a87",
    name: "<value>",
    parentId: "6f9b820c-9c2f-4bc9-b4a9-a388c9e6beca",
    defaultEconomicActivity: "<value>",
    createdAt: new Date("2026-06-20T16:18:24.027Z"),
    updatedAt: new Date("2025-03-25T01:18:56.050Z"),
  },
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `requestId`                                                                  | *string*                                                                     | :heavy_check_mark:                                                           | N/A                                                                          |
| `data`                                                                       | [models.ApiSharedObjectf86e1828bb](../models/api-shared-objectf86e1828bb.md) | :heavy_check_mark:                                                           | N/A                                                                          |