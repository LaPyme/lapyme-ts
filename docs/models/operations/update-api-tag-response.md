# UpdateApiTagResponse

## Example Usage

```typescript
import { UpdateApiTagResponse } from "lapyme/models/operations";

let value: UpdateApiTagResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [],
  },
  result: {
    requestId: "<id>",
    data: {
      tag: {
        object: "tag",
        id: "cb30a291-3737-40d0-a7c8-d2fc3523a4b7",
        scope: "sale",
        name: "<value>",
        slug: "<value>",
        color: "blue",
        description: null,
        archivedAt: new Date("2025-02-12T01:11:09.749Z"),
        createdAt: new Date("2026-01-28T07:01:30.668Z"),
        updatedAt: new Date("2025-01-16T00:42:55.839Z"),
      },
    },
    warnings: [],
  },
};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `headers`                                                              | Record<string, *string*[]>                                             | :heavy_check_mark:                                                     | N/A                                                                    |
| `result`                                                               | [models.ApiTagUpdateResponse](../../models/api-tag-update-response.md) | :heavy_check_mark:                                                     | N/A                                                                    |