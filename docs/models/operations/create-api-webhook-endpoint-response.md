# CreateApiWebhookEndpointResponse

## Example Usage

```typescript
import { CreateApiWebhookEndpointResponse } from "lapyme/models/operations";

let value: CreateApiWebhookEndpointResponse = {
  headers: {
    "key": [],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "webhook_endpoint",
      id: "f6cb4c35-21f0-4204-9a29-788fef8a4a49",
      label: "<value>",
      url: "https://variable-effector.biz/",
      enabledEvents: [],
      apiVersion: "2026-06-29",
      status: "disabled",
      ownerType: "organization",
      failureCount: 752726,
      lastSuccessAt: new Date("2024-12-25T13:23:16.687Z"),
      lastFailureAt: new Date("2025-01-05T21:42:27.292Z"),
      disabledAt: new Date("2025-03-01T22:29:05.159Z"),
      createdAt: new Date("2026-12-30T08:54:30.535Z"),
      updatedAt: new Date("2024-01-25T14:11:44.398Z"),
      signingSecret: "<value>",
    },
  },
};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `headers`                                                                                       | Record<string, *string*[]>                                                                      | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `result`                                                                                        | [models.ApiWebhookEndpointSecretResponse](../../models/api-webhook-endpoint-secret-response.md) | :heavy_check_mark:                                                                              | N/A                                                                                             |