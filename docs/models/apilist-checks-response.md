# ApilistChecksResponse

## Example Usage

```typescript
import { ApilistChecksResponse } from "lapyme/models";

let value: ApilistChecksResponse = {
  requestId: "<id>",
  object: "list",
  url: "https://animated-brace.biz/",
  data: [
    {
      object: "check",
      id: "14fcc760-7ba6-4bb0-9934-35df1f99e2a5",
      number: "<value>",
      bankName: "<value>",
      issuerName: "<value>",
      amount: 255497,
      currency: "USD",
      issueDate: new Date("2024-06-17"),
      dueDate: null,
      format: "electronic",
      origin: "own",
      status: "returned",
      sourceReceiptId: "87991542-7bce-471f-b800-d1e64b1cbdcc",
      supplierPaymentId: "b0d35a48-839d-4894-b8fb-bb196ec2e957",
      checkDepositId: "d542e8c2-36cb-4c0a-a8bc-2b74933abf5d",
      allowedActions: [],
      createdAt: new Date("2025-09-24T01:33:47.268Z"),
      updatedAt: new Date("2024-05-25T19:06:39.836Z"),
    },
  ],
  hasMore: true,
  nextCursor: "<value>",
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `requestId`                                                                    | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `object`                                                                       | *"list"*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `url`                                                                          | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `data`                                                                         | [models.ApiSharedObject60c595cf68](../models/api-shared-object60c595cf68.md)[] | :heavy_check_mark:                                                             | N/A                                                                            |
| `hasMore`                                                                      | *boolean*                                                                      | :heavy_check_mark:                                                             | N/A                                                                            |
| `nextCursor`                                                                   | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |