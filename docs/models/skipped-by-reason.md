# SkippedByReason

## Example Usage

```typescript
import { SkippedByReason } from "lapyme/models";

let value: SkippedByReason = {};
```

## Fields

| Field                                                                                                              | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `compositePricing`                                                                                                 | *number*                                                                                                           | :heavy_minus_sign:                                                                                                 | N/A                                                                                                                |
| `zeroBaseForPercentage`                                                                                            | *number*                                                                                                           | :heavy_minus_sign:                                                                                                 | N/A                                                                                                                |
| `negativeResult`                                                                                                   | *number*                                                                                                           | :heavy_minus_sign:                                                                                                 | N/A                                                                                                                |
| `unchanged`                                                                                                        | *number*                                                                                                           | :heavy_minus_sign:                                                                                                 | N/A                                                                                                                |
| `changedConcurrently`                                                                                              | *number*                                                                                                           | :heavy_minus_sign:                                                                                                 | Products whose price, cost, currency, markup or tax changed while the adjustment ran. They were left as they were. |