# OutsideBalance

Not in any balance. Amounts are signed: negative is money to pay.

## Example Usage

```typescript
import { OutsideBalance } from "lapyme/models/operations";

let value: OutsideBalance = {
  undated: {
    count: 774007,
    amount: 832831,
  },
  afterPeriod: {
    count: 950085,
    amount: 738143,
  },
  creditsAndAdvances: {
    count: 852774,
    amount: 649417,
  },
  cardSettlements: {
    amount: 23376,
  },
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `undated`                                                                       | [models.ApiSharedObject17adce53f9](../../models/api-shared-object17adce53f9.md) | :heavy_check_mark:                                                              | N/A                                                                             |
| `afterPeriod`                                                                   | [operations.AfterPeriod](../../models/operations/after-period.md)               | :heavy_check_mark:                                                              | Documents and checks whose money moves after the last period.                   |
| `creditsAndAdvances`                                                            | [models.ApiSharedObject17adce53f9](../../models/api-shared-object17adce53f9.md) | :heavy_check_mark:                                                              | N/A                                                                             |
| `cardSettlements`                                                               | [operations.CardSettlements](../../models/operations/card-settlements.md)       | :heavy_check_mark:                                                              | N/A                                                                             |