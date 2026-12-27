# DisableApiWebhookEndpointResponse

## Example Usage

```typescript
import { DisableApiWebhookEndpointResponse } from "lapyme/models/operations";

let value: DisableApiWebhookEndpointResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "webhook_endpoint",
      id: "96e89f1a-76a6-4cc4-bf15-db5be7aea665",
      label: "<value>",
      url: "https://stormy-numeric.name/",
      enabledEvents: [
        "order.completed",
      ],
      apiVersion: "2026-12-03",
      status: "paused",
      ownerType: "organization",
      failureCount: 4842,
      lastSuccessAt: null,
      lastFailureAt: new Date("2025-07-06T13:50:47.257Z"),
      disabledAt: new Date("2024-05-16T02:12:46.854Z"),
      createdAt: new Date("2024-12-20T08:32:15.524Z"),
      updatedAt: new Date("2026-12-31T19:05:13.284Z"),
    },
  },
};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `headers`                                                                          | Record<string, *string*[]>                                                         | :heavy_check_mark:                                                                 | N/A                                                                                |
| `result`                                                                           | [models.ApiWebhookEndpointResponse](../../models/api-webhook-endpoint-response.md) | :heavy_check_mark:                                                                 | N/A                                                                                |