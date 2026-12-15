# ApiRemitoListResponse

## Example Usage

```typescript
import { ApiRemitoListResponse } from "lapyme/models";

let value: ApiRemitoListResponse = {
  requestId: "<id>",
  data: [
    {
      id: "68f8714c-9876-47ad-9d41-cc6f24c220fd",
      number: "<value>",
      date: new Date("2026-11-07"),
      customer: {
        id: "ef11a53d-2ff0-454b-9a6d-7e55c6543057",
        name: null,
      },
      customerLocationId: null,
      customerLocation: {
        id: "7bc9d399-b96f-4d46-a585-35e062e8f21f",
        name: "<value>",
      },
      origin: {
        type: "custom",
      },
      created: new Date("2026-02-21T20:21:00.925Z"),
    },
  ],
  hasMore: true,
  nextCursor: "<value>",
  object: "list",
  url: "https://multicolored-aftermath.name/",
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `requestId`                                                                      | *string*                                                                         | :heavy_check_mark:                                                               | N/A                                                                              |
| `data`                                                                           | [models.ApiRemitoListResponseData](../models/api-remito-list-response-data.md)[] | :heavy_check_mark:                                                               | N/A                                                                              |
| `hasMore`                                                                        | *boolean*                                                                        | :heavy_check_mark:                                                               | N/A                                                                              |
| `nextCursor`                                                                     | *string*                                                                         | :heavy_check_mark:                                                               | N/A                                                                              |
| `object`                                                                         | [models.ApiSharedEnum8d46e1ec20](../models/api-shared-enum8d46e1ec20.md)         | :heavy_check_mark:                                                               | List-envelope discriminator.                                                     |
| `url`                                                                            | *string*                                                                         | :heavy_check_mark:                                                               | Requested list path.                                                             |