# ApiWebhookEndpointResponse

## Example Usage

```typescript
import { ApiWebhookEndpointResponse } from "lapyme/models";

let value: ApiWebhookEndpointResponse = {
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
    lastFailureAt: new Date("2026-07-07T01:44:46.447Z"),
    disabledAt: new Date("2025-05-16T23:13:58.417Z"),
    createdAt: new Date("2025-12-21T00:46:40.911Z"),
    updatedAt: new Date("2027-12-31T19:05:29.422Z"),
  },
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `requestId`                                                                  | *string*                                                                     | :heavy_check_mark:                                                           | N/A                                                                          |
| `data`                                                                       | [models.ApiSharedObject78a2b8005b](../models/api-shared-object78a2b8005b.md) | :heavy_check_mark:                                                           | N/A                                                                          |