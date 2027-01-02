# UpdateApiReconciliationRuleResponse

## Example Usage

```typescript
import { UpdateApiReconciliationRuleResponse } from "lapyme/models/operations";

let value: UpdateApiReconciliationRuleResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "reconciliation_rule",
      id: "839ab305-5be6-44e6-8ed3-2454f3136c3f",
      bankAccountId: "dcfee8e2-84af-4d06-bd59-d80aa910fcb6",
      text: "<value>",
      direction: "credit",
      accountId: "616a7d0f-45dd-4ed1-a1e3-e6687cb21b38",
      contactId: "9d718570-107e-4e3d-923b-4581905f1e79",
      costCenter1Id: "d1a607a0-59b8-4ab6-b908-eeeefdb7ec35",
      costCenter2Id: "ce7a1b28-3f4a-4b84-a883-76394fa5d1dd",
      costCenter3Id: "4e97a579-be2b-40d6-9fa6-2321f6cb7065",
      status: "active",
      resolvedLineCount: 177586,
      createdAt: new Date("2026-04-13T05:08:35.691Z"),
      updatedAt: new Date("2026-03-03T18:02:04.783Z"),
    },
  },
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `headers`                                                                       | Record<string, *string*[]>                                                      | :heavy_check_mark:                                                              | N/A                                                                             |
| `result`                                                                        | [models.ApiSharedObjectd1717cf5f5](../../models/api-shared-objectd1717cf5f5.md) | :heavy_check_mark:                                                              | N/A                                                                             |