# ApiWebhookEventTypeListResponseData

## Example Usage

```typescript
import { ApiWebhookEventTypeListResponseData } from "lapyme/models";

let value: ApiWebhookEventTypeListResponseData = {
  object: "webhook_event_type_reference",
  code: "order.cancelled",
  resource: "<value>",
  description: "hmph whenever limply",
  requiredScopes: [
    "<value 1>",
    "<value 2>",
    "<value 3>",
  ],
  apiVersions: [
    "2026-12-03",
  ],
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `object`                                                                   | *"webhook_event_type_reference"*                                           | :heavy_check_mark:                                                         | N/A                                                                        |
| `code`                                                                     | [models.ApiSharedEnum09382f5041](../models/api-shared-enum09382f5041.md)   | :heavy_check_mark:                                                         | N/A                                                                        |
| `resource`                                                                 | *string*                                                                   | :heavy_check_mark:                                                         | N/A                                                                        |
| `description`                                                              | *string*                                                                   | :heavy_check_mark:                                                         | N/A                                                                        |
| `requiredScopes`                                                           | *string*[]                                                                 | :heavy_check_mark:                                                         | N/A                                                                        |
| `apiVersions`                                                              | [models.ApiSharedEnumd02c94570e](../models/api-shared-enumd02c94570e.md)[] | :heavy_check_mark:                                                         | N/A                                                                        |