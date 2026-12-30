# ApidiscountCheckRequest

## Example Usage

```typescript
import { ApidiscountCheckRequest } from "lapyme/models";

let value: ApidiscountCheckRequest = {
  discountDate: new Date("2024-06-16"),
  feeAmount: 552636,
};
```

## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `bankAccountId`                                               | *string*                                                      | :heavy_minus_sign:                                            | Where the money goes. Send this or register_id, not both.     |
| `registerId`                                                  | *string*                                                      | :heavy_minus_sign:                                            | Where the money goes. Send this or bank_account_id, not both. |
| `discountDate`                                                | [Date](../types/rfcdate.md)                                   | :heavy_check_mark:                                            | N/A                                                           |
| `feeAmount`                                                   | *number*                                                      | :heavy_check_mark:                                            | Discount cost in centavos, less than the check amount.        |
| `reference`                                                   | *string*                                                      | :heavy_minus_sign:                                            | N/A                                                           |
| `costCenter1Id`                                               | *string*                                                      | :heavy_minus_sign:                                            | N/A                                                           |
| `costCenter2Id`                                               | *string*                                                      | :heavy_minus_sign:                                            | N/A                                                           |
| `costCenter3Id`                                               | *string*                                                      | :heavy_minus_sign:                                            | N/A                                                           |