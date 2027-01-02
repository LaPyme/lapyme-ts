# ListApiCashProjectionItemsResponse

## Example Usage

```typescript
import { ListApiCashProjectionItemsResponse } from "lapyme/models/operations";

let value: ListApiCashProjectionItemsResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
  },
  result: {
    requestId: "<id>",
    data: [],
    effectiveScope: "all",
    object: "list",
    url: "https://trusty-lay.net/",
    hasMore: true,
    nextCursor: "<value>",
  },
};
```

## Fields

| Field                                                                                                                        | Type                                                                                                                         | Required                                                                                                                     | Description                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                                    | Record<string, *string*[]>                                                                                                   | :heavy_check_mark:                                                                                                           | N/A                                                                                                                          |
| `result`                                                                                                                     | [operations.ListApiCashProjectionItemsResponseBody](../../models/operations/list-api-cash-projection-items-response-body.md) | :heavy_check_mark:                                                                                                           | N/A                                                                                                                          |