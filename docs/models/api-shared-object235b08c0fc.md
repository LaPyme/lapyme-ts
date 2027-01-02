# ApiSharedObject235b08c0fc

## Example Usage

```typescript
import { ApiSharedObject235b08c0fc } from "lapyme/models";

let value: ApiSharedObject235b08c0fc = {
  object: "reconciliation_rule",
  id: "8cb258a8-f288-4b74-9687-d37214248a3f",
  bankAccountId: "ef02f6ef-d301-4e44-b96c-b85786be87d1",
  text: "<value>",
  direction: "debit",
  accountId: "c6a539a4-5ede-4b6a-9ec5-76dd95533bbe",
  contactId: "69746dfc-3eeb-4054-bec0-d43cfb684530",
  costCenter1Id: "b8a49acb-c93a-41bd-90bf-cd8d0a8ec4af",
  costCenter2Id: "5ca6742a-fe41-4789-9750-534e2ac60bd3",
  costCenter3Id: "106b636e-f25d-497f-89a9-6917ac4ed488",
  status: "paused",
  resolvedLineCount: 992292,
  createdAt: new Date("2027-03-14T04:37:29.384Z"),
  updatedAt: new Date("2026-09-09T19:13:01.641Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `object`                                                                                      | *"reconciliation_rule"*                                                                       | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `bankAccountId`                                                                               | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `text`                                                                                        | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `direction`                                                                                   | [models.ApiSharedEnum1d20f1f7e9](../models/api-shared-enum1d20f1f7e9.md)                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `accountId`                                                                                   | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `processorBankAccountId`                                                                      | *string*                                                                                      | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `contactId`                                                                                   | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `costCenter1Id`                                                                               | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `costCenter2Id`                                                                               | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `costCenter3Id`                                                                               | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `status`                                                                                      | [models.ApiSharedEnum2a6c2e1246](../models/api-shared-enum2a6c2e1246.md)                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `resolvedLineCount`                                                                           | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `updatedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |