# Source

## Example Usage

```typescript
import { Source } from "lapyme/models/operations";

let value: Source = {
  id: "016f1c90-ffc9-4c5a-94dc-73b276b4f8b1",
  type: "register",
  name: "<value>",
  amount: 79621,
  exact: false,
};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `id`                                                                        | *string*                                                                    | :heavy_check_mark:                                                          | N/A                                                                         |
| `type`                                                                      | [models.ApiSharedEnum53162db3eb](../../models/api-shared-enum53162db3eb.md) | :heavy_check_mark:                                                          | N/A                                                                         |
| `name`                                                                      | *string*                                                                    | :heavy_check_mark:                                                          | N/A                                                                         |
| `amount`                                                                    | *number*                                                                    | :heavy_check_mark:                                                          | N/A                                                                         |
| `exact`                                                                     | *boolean*                                                                   | :heavy_check_mark:                                                          | False when the balance in the currency of the account is not available.     |