# ListApiRemitosResponse

## Example Usage

```typescript
import { ListApiRemitosResponse } from "lapyme/models/operations";

let value: ListApiRemitosResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [
      "<value 1>",
    ],
  },
  result: {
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
    hasMore: false,
    nextCursor: "<value>",
    object: "list",
    url: "https://improbable-citizen.biz",
  },
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `headers`                                                                | Record<string, *string*[]>                                               | :heavy_check_mark:                                                       | N/A                                                                      |
| `result`                                                                 | [models.ApiRemitoListResponse](../../models/api-remito-list-response.md) | :heavy_check_mark:                                                       | N/A                                                                      |