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
      issueDate: new Date("2025-06-18"),
      dueDate: null,
      format: "electronic",
      origin: "own",
      status: "returned",
      sourceReceiptId: "87991542-7bce-471f-b800-d1e64b1cbdcc",
      supplierPaymentId: "b0d35a48-839d-4894-b8fb-bb196ec2e957",
      checkDepositId: "d542e8c2-36cb-4c0a-a8bc-2b74933abf5d",
      deposit: {
        bankAccountId: "92db784e-587d-4e1f-b04c-f69f6e27a780",
        depositDate: new Date("2026-05-28"),
        reference: "<value>",
        journalEntryIds: [],
      },
      allowedActions: [
        "<value 1>",
        "<value 2>",
        "<value 3>",
      ],
      createdAt: new Date("2026-08-25T22:41:23.753Z"),
      updatedAt: new Date("2026-10-27T14:20:16.266Z"),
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
| `data`                                                                         | [models.ApiSharedObjectf8c12a37bd](../models/api-shared-objectf8c12a37bd.md)[] | :heavy_check_mark:                                                             | N/A                                                                            |
| `hasMore`                                                                      | *boolean*                                                                      | :heavy_check_mark:                                                             | N/A                                                                            |
| `nextCursor`                                                                   | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |