# ListApiBankAccountsResponse

## Example Usage

```typescript
import { ListApiBankAccountsResponse } from "lapyme/models/operations";

let value: ListApiBankAccountsResponse = {
  headers: {},
  result: {
    requestId: "<id>",
    data: [
      {
        object: "bank_account",
        id: "48b42072-3d66-4da6-a3ff-81c490e7efe8",
        kind: "processor",
        bankName: "<value>",
        accountName: "<value>",
        cbu: "<value>",
        alias: "<value>",
        currency: "USD",
        openingBalance: 445631,
        openingBalanceDate: new Date("2025-05-22"),
        usesCheckbook: true,
        status: "active",
        createdAt: new Date("2026-10-04T07:04:53.550Z"),
        updatedAt: new Date("2026-02-27T06:20:00.036Z"),
      },
    ],
    hasMore: true,
    nextCursor: "<value>",
    object: "list",
    url: "https://impartial-disposer.org",
  },
};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `headers`                                                                           | Record<string, *string*[]>                                                          | :heavy_check_mark:                                                                  | N/A                                                                                 |
| `result`                                                                            | [models.ApiBankAccountListResponse](../../models/api-bank-account-list-response.md) | :heavy_check_mark:                                                                  | N/A                                                                                 |