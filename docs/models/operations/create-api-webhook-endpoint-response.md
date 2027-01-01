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
      lastSuccessAt: new Date("2025-12-26T05:30:51.982Z"),
      lastFailureAt: new Date("2026-01-06T13:35:08.107Z"),
      disabledAt: new Date("2026-03-02T13:09:27.654Z"),
      createdAt: new Date("2027-12-30T08:56:38.937Z"),
      updatedAt: new Date("2025-01-25T13:39:25.799Z"),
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