# CreateApiTagResponse

## Example Usage

```typescript
import { CreateApiTagResponse } from "lapyme/models/operations";

let value: CreateApiTagResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
    "key2": [],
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
      idempotentReplay: true,
    },
    warnings: [
      "<value 1>",
    ],
  },
};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `headers`                                                              | Record<string, *string*[]>                                             | :heavy_check_mark:                                                     | N/A                                                                    |
| `result`                                                               | [models.ApiTagCreateResponse](../../models/api-tag-create-response.md) | :heavy_check_mark:                                                     | N/A                                                                    |