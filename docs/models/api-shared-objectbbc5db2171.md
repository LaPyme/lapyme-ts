# ApiSharedObjectbbc5db2171

## Example Usage

```typescript
import { ApiSharedObjectbbc5db2171 } from "lapyme/models";

let value: ApiSharedObjectbbc5db2171 = {};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `minimumQuantity`                                                                      | *number*                                                                               | :heavy_minus_sign:                                                                     | Units from which the tier applies. For minimum_type quantity.                          |
| `minimumAmount`                                                                        | *number*                                                                               | :heavy_minus_sign:                                                                     | ARS cents with IVA from which the tier applies. For minimum_type amount.               |
| `percentage`                                                                           | *number*                                                                               | :heavy_minus_sign:                                                                     | 30 is 30%. For value_type percentage.                                                  |
| `amount`                                                                               | *number*                                                                               | :heavy_minus_sign:                                                                     | ARS cents with IVA: what is taken off (amount) or the price of the unit (final_price). |