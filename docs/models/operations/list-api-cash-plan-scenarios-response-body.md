# ListApiCashPlanScenariosResponseBody

Treasury result or immutable replay

## Example Usage

```typescript
import { ListApiCashPlanScenariosResponseBody } from "lapyme/models/operations";

let value: ListApiCashPlanScenariosResponseBody = {
  requestId: "<id>",
  data: [],
  object: "list",
  url: "https://proper-thunderbolt.biz",
  hasMore: true,
  nextCursor: "<value>",
};
```

## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `requestId`                                                                       | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `data`                                                                            | [models.ApiSharedObject5e724bd112](../../models/api-shared-object5e724bd112.md)[] | :heavy_check_mark:                                                                | N/A                                                                               |
| `object`                                                                          | *"list"*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `url`                                                                             | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `hasMore`                                                                         | *boolean*                                                                         | :heavy_check_mark:                                                                | N/A                                                                               |
| `nextCursor`                                                                      | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |