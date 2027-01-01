# ApiBankAccountCreateRequest

## Example Usage

```typescript
import { ApiBankAccountCreateRequest } from "lapyme/models";

let value: ApiBankAccountCreateRequest = {
  bankName: "<value>",
  accountName: "<value>",
};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `kind`                                                                                      | [models.ApiBankAccountCreateRequestKind](../models/api-bank-account-create-request-kind.md) | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `adoptAccountId`                                                                            | *string*                                                                                    | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `bankName`                                                                                  | *string*                                                                                    | :heavy_check_mark:                                                                          | N/A                                                                                         |
| `accountName`                                                                               | *string*                                                                                    | :heavy_check_mark:                                                                          | N/A                                                                                         |
| `cbu`                                                                                       | *string*                                                                                    | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `alias`                                                                                     | *string*                                                                                    | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `currency`                                                                                  | [models.ApiSharedEnumc519f4ab77](../models/api-shared-enumc519f4ab77.md)                    | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `openingBalance`                                                                            | *number*                                                                                    | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `openingBalanceDate`                                                                        | [Date](../types/rfcdate.md)                                                                 | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `rate`                                                                                      | [models.ApiSharedObject5ef6f42eb2](../models/api-shared-object5ef6f42eb2.md)                | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `usesCheckbook`                                                                             | *boolean*                                                                                   | :heavy_minus_sign:                                                                          | N/A                                                                                         |