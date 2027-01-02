# ApiWebhookEndpointSecretResponseData

## Example Usage

```typescript
import { ApiWebhookEndpointSecretResponseData } from "lapyme/models";

let value: ApiWebhookEndpointSecretResponseData = {
  object: "webhook_endpoint",
  id: "72c06df4-21f5-4335-9624-12d5a95a576e",
  label: "<value>",
  url: "https://perfumed-hexagon.biz",
  enabledEvents: [
    "fulfillment.created",
  ],
  apiVersion: "2026-06-29",
  status: "disabled",
  ownerType: "organization",
  failureCount: 740661,
  lastSuccessAt: new Date("2026-08-28T17:20:15.440Z"),
  lastFailureAt: new Date("2027-12-18T09:39:30.553Z"),
  disabledAt: new Date("2027-07-10T22:44:58.943Z"),
  createdAt: new Date("2027-10-11T19:09:49.285Z"),
  updatedAt: new Date("2025-03-14T11:55:55.292Z"),
  signingSecret: "<value>",
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `object`                                                                                      | *"webhook_endpoint"*                                                                          | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `label`                                                                                       | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `url`                                                                                         | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `enabledEvents`                                                                               | [models.ApiSharedEnum09382f5041](../models/api-shared-enum09382f5041.md)[]                    | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `apiVersion`                                                                                  | [models.ApiSharedEnumd02c94570e](../models/api-shared-enumd02c94570e.md)                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `status`                                                                                      | [models.ApiSharedEnum1c9cda998e](../models/api-shared-enum1c9cda998e.md)                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `ownerType`                                                                                   | [models.ApiSharedEnum4b017f6476](../models/api-shared-enum4b017f6476.md)                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `failureCount`                                                                                | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `lastSuccessAt`                                                                               | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `lastFailureAt`                                                                               | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `disabledAt`                                                                                  | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `updatedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `signingSecret`                                                                               | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |