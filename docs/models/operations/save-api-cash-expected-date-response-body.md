# SaveApiCashExpectedDateResponseBody

Treasury result or immutable replay

## Example Usage

```typescript
import { SaveApiCashExpectedDateResponseBody } from "lapyme/models/operations";

let value: SaveApiCashExpectedDateResponseBody = {
  requestId: "<id>",
  data: {
    object: "cash_expected_date",
    id: "853bf84f-a94c-4baf-a77c-34e92dcdf262",
    sourceType: "purchase",
    sourceId: "93b16a2e-ef79-407f-851f-be58df0a6fca",
    installmentPosition: 580574,
    dueDate: new Date("2024-04-24"),
    originalDueDate: new Date("2024-12-23"),
    originalAmount: 257067,
    expectedDate: new Date("2024-04-09"),
    applies: true,
    note: "<value>",
    updatedAt: new Date("2024-10-09T15:26:51.579Z"),
  },
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `requestId`                                                                     | *string*                                                                        | :heavy_check_mark:                                                              | N/A                                                                             |
| `data`                                                                          | [models.ApiSharedObject01514afe5c](../../models/api-shared-object01514afe5c.md) | :heavy_check_mark:                                                              | N/A                                                                             |