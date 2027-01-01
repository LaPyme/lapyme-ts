# ListApiCashProjectionItemsResponseBody

Treasury result or immutable replay

## Example Usage

```typescript
import { ListApiCashProjectionItemsResponseBody } from "lapyme/models/operations";

let value: ListApiCashProjectionItemsResponseBody = {
  requestId: "<id>",
  data: [],
  effectiveScope: "all",
  object: "list",
  url: "https://sudden-hierarchy.org",
  hasMore: false,
  nextCursor: "<value>",
};
```

## Fields

| Field                                           | Type                                            | Required                                        | Description                                     |
| ----------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- |
| `requestId`                                     | *string*                                        | :heavy_check_mark:                              | N/A                                             |
| `data`                                          | *operations.Data*[]                             | :heavy_check_mark:                              | N/A                                             |
| `effectiveScope`                                | *"all"*                                         | :heavy_check_mark:                              | The projection always covers the whole company. |
| `object`                                        | *"list"*                                        | :heavy_check_mark:                              | N/A                                             |
| `url`                                           | *string*                                        | :heavy_check_mark:                              | N/A                                             |
| `hasMore`                                       | *boolean*                                       | :heavy_check_mark:                              | N/A                                             |
| `nextCursor`                                    | *string*                                        | :heavy_check_mark:                              | N/A                                             |