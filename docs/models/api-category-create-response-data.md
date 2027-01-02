# ApiCategoryCreateResponseData

## Example Usage

```typescript
import { ApiCategoryCreateResponseData } from "lapyme/models";

let value: ApiCategoryCreateResponseData = {
  category: {
    object: "category",
    id: "30c19cb6-55cd-418d-b8b1-948ac90050ba",
    name: "<value>",
    parentId: "cdcfd3db-f56a-4f0a-a77f-bfaf01a805f3",
    defaultEconomicActivity: "<value>",
    createdAt: new Date("2027-09-22T18:37:43.599Z"),
    updatedAt: new Date("2027-09-09T03:28:48.247Z"),
  },
  idempotentReplay: false,
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `category`                                                                   | [models.ApiSharedObjectf86e1828bb](../models/api-shared-objectf86e1828bb.md) | :heavy_check_mark:                                                           | N/A                                                                          |
| `idempotentReplay`                                                           | *boolean*                                                                    | :heavy_check_mark:                                                           | N/A                                                                          |