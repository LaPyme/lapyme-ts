# ApireturnCheckResponse

## Example Usage

```typescript
import { ApireturnCheckResponse } from "lapyme/models";

let value: ApireturnCheckResponse = {
  requestId: "<id>",
  data: {
    object: "check",
    id: "b5e33a1e-a316-4b29-8b52-6f45a8868747",
    number: "<value>",
    bankName: "<value>",
    issuerName: "<value>",
    amount: 414601,
    currency: "USD",
    issueDate: new Date("2027-05-24"),
    dueDate: new Date("2025-04-25"),
    format: "electronic",
    origin: "third_party",
    status: "received",
    sourceReceiptId: "cc9e7f46-a180-46de-b3a3-f70c4b50cde4",
    supplierPaymentId: "e8090cfc-a42c-4f1c-9cec-2e01d3bd593a",
    checkDepositId: "19827edc-8083-43a0-948a-74167f0c6695",
    deposit: {
      bankAccountId: "92db784e-587d-4e1f-b04c-f69f6e27a780",
      depositDate: new Date("2026-05-28"),
      reference: "<value>",
      journalEntryIds: [],
    },
    allowedActions: [
      "<value 1>",
      "<value 2>",
    ],
    createdAt: new Date("2027-03-06T07:30:31.875Z"),
    updatedAt: new Date("2026-08-26T11:48:23.308Z"),
  },
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `requestId`                                                                    | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `data`                                                                         | [models.ApiSharedObjectf8c12a37bd](../models/api-shared-objectf8c12a37bd.md)   | :heavy_check_mark:                                                             | N/A                                                                            |
| `warnings`                                                                     | [models.ApiSharedObject76de9df039](../models/api-shared-object76de9df039.md)[] | :heavy_minus_sign:                                                             | Present when Accounting must review the entry of the bounce.                   |