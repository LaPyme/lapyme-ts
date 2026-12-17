# ApiJournalEntriesListResponseData

## Example Usage

```typescript
import { ApiJournalEntriesListResponseData } from "lapyme/models";

let value: ApiJournalEntriesListResponseData = {
  object: "journal_entry",
  id: "51b7b6d6-5c87-4a53-9dbf-a77f66b880d1",
  version: 210953,
  entryNumber: 9860,
  date: new Date("2024-02-02"),
  description:
    "than blond state kielbasa uh-huh relieve nifty even productive but",
  reference: "<value>",
  sourceType: null,
  sourceId: "eb69c92c-01a9-4570-bf7c-afef308b0f40",
  currency: "Solomon Islands Dollar",
  exchangeRate: null,
  circuitId: "6b254647-0a17-4320-827d-c25b63bc01ff",
  createdAt: new Date("2025-12-14T14:00:04.258Z"),
  updatedAt: new Date("2025-01-25T21:21:51.465Z"),
  lines: [],
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `object`                                                                                      | *"journal_entry"*                                                                             | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `version`                                                                                     | *number*                                                                                      | :heavy_check_mark:                                                                            | Versión actual del asiento. Empieza en 1 y sube con cada cambio contable.                     |
| `entryNumber`                                                                                 | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `date`                                                                                        | [Date](../types/rfcdate.md)                                                                   | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `description`                                                                                 | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `reference`                                                                                   | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `sourceType`                                                                                  | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `sourceId`                                                                                    | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `currency`                                                                                    | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `exchangeRate`                                                                                | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `circuitId`                                                                                   | *string*                                                                                      | :heavy_check_mark:                                                                            | Circuito contable del asiento. null es el circuito General.                                   |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `updatedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `lines`                                                                                       | [models.ApiSharedObjectbed5d5812a](../models/api-shared-objectbed5d5812a.md)[]                | :heavy_check_mark:                                                                            | N/A                                                                                           |