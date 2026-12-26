# GetApiCashProjectionRow

## Example Usage

```typescript
import { GetApiCashProjectionRow } from "lapyme/models/operations";

let value: GetApiCashProjectionRow = {
  key: "<key>",
  direction: "outflow",
  kind: "plan_item",
  label: "<value>",
  amounts: {},
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `key`                                                                                | *string*                                                                             | :heavy_check_mark:                                                                   | A document group, or the ID of a cash plan item.                                     |
| `direction`                                                                          | [models.ApiSharedEnumba3dc7ee2b](../../models/api-shared-enumba3dc7ee2b.md)          | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `kind`                                                                               | [operations.Kind](../../models/operations/kind.md)                                   | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `label`                                                                              | *string*                                                                             | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `amountMode`                                                                         | [models.ApiSharedEnum2a73bf5722](../../models/api-shared-enum2a73bf5722.md)          | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `historyRule`                                                                        | [models.ApiSharedEnum6d3e910b4a](../../models/api-shared-enum6d3e910b4a.md)          | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `amounts`                                                                            | Record<string, *number*>                                                             | :heavy_check_mark:                                                                   | Not negative; direction gives the sign. One amount for each period key, and overdue. |