# ApiTagCreateResponseData

## Example Usage

```typescript
import { ApiTagCreateResponseData } from "lapyme/models";

let value: ApiTagCreateResponseData = {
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
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `tag`                                                                        | [models.ApiSharedObjected3905a55b](../models/api-shared-objected3905a55b.md) | :heavy_check_mark:                                                           | N/A                                                                          |
| `idempotentReplay`                                                           | *boolean*                                                                    | :heavy_check_mark:                                                           | N/A                                                                          |