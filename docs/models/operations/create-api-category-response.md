# CreateApiCategoryResponse

## Example Usage

```typescript
import { CreateApiCategoryResponse } from "lapyme/models/operations";

let value: CreateApiCategoryResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
    ],
    "key2": [],
  },
  result: {
    requestId: "<id>",
    data: {
      category: {
        object: "category",
        id: "30c19cb6-55cd-418d-b8b1-948ac90050ba",
        name: "<value>",
        parentId: "cdcfd3db-f56a-4f0a-a77f-bfaf01a805f3",
        defaultEconomicActivity: "<value>",
        createdAt: new Date("2027-09-22T18:37:43.599Z"),
        updatedAt: new Date("2027-09-09T03:28:48.247Z"),
      },
      idempotentReplay: true,
    },
    warnings: [
      "<value 1>",
      "<value 2>",
    ],
  },
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `headers`                                                                        | Record<string, *string*[]>                                                       | :heavy_check_mark:                                                               | N/A                                                                              |
| `result`                                                                         | [models.ApiCategoryCreateResponse](../../models/api-category-create-response.md) | :heavy_check_mark:                                                               | N/A                                                                              |