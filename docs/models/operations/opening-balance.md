# OpeningBalance

Active bank accounts, registers and safes. Credit cards are left out.

## Example Usage

```typescript
import { OpeningBalance } from "lapyme/models/operations";

let value: OpeningBalance = {
  amount: 935021,
  sources: [
    {
      id: "772f3cdc-ca6a-44af-b844-32caf47bab7f",
      type: "register",
      name: "<value>",
      amount: 649296,
      exact: false,
    },
  ],
};
```

## Fields

| Field                                                    | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `amount`                                                 | *number*                                                 | :heavy_check_mark:                                       | N/A                                                      |
| `sources`                                                | [operations.Source](../../models/operations/source.md)[] | :heavy_check_mark:                                       | N/A                                                      |