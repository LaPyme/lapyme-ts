# ApiJournalEntriesListResponse

## Example Usage

```typescript
import { ApiJournalEntriesListResponse } from "lapyme/models";

let value: ApiJournalEntriesListResponse = {
  requestId: "<id>",
  effectiveScope: {
    circuitId: "5643363b-d6a2-421b-a1bd-db42e516c729",
    circuitName: "<value>",
  },
  object: "list",
  url: "https://gifted-illusion.org/",
  data: [
    {
      object: "journal_entry",
      id: "820e6c78-beb0-4ac9-b5f7-d5d049f5941e",
      version: 660669,
      entryNumber: 712390,
      date: new Date("2024-11-04"),
      description:
        "inquisitively scratchy diligently even strictly concerning polished yet",
      reference: "<value>",
      sourceType: "<value>",
      sourceId: "83425417-afde-4149-ace9-2e1151c46426",
      currency: "Australian Dollar",
      exchangeRate: 6780.7,
      circuitId: "ee14c16a-6498-4868-bc81-f0074072c0db",
      createdAt: new Date("2026-02-07T22:58:50.640Z"),
      updatedAt: new Date("2026-07-30T16:36:50.081Z"),
      lines: [],
    },
  ],
  hasMore: true,
  nextCursor: "<value>",
};
```

## Fields

| Field                                                                                                                         | Type                                                                                                                          | Required                                                                                                                      | Description                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `requestId`                                                                                                                   | *string*                                                                                                                      | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           |
| `effectiveScope`                                                                                                              | *models.ApiJournalEntriesListResponseEffectiveScope*                                                                          | :heavy_check_mark:                                                                                                            | Circuito sobre el que corrió el reporte: `all` para todos los circuitos, o el circuito pedido (`circuit_id` null es General). |
| `object`                                                                                                                      | *"list"*                                                                                                                      | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           |
| `url`                                                                                                                         | *string*                                                                                                                      | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           |
| `data`                                                                                                                        | [models.ApiJournalEntriesListResponseData](../models/api-journal-entries-list-response-data.md)[]                             | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           |
| `hasMore`                                                                                                                     | *boolean*                                                                                                                     | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           |
| `nextCursor`                                                                                                                  | *string*                                                                                                                      | :heavy_check_mark:                                                                                                            | N/A                                                                                                                           |