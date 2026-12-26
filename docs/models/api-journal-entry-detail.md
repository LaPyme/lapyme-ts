# ApiJournalEntryDetail

## Example Usage

```typescript
import { ApiJournalEntryDetail } from "lapyme/models";

let value: ApiJournalEntryDetail = {
  object: "journal_entry",
  id: "3d01a07f-ed7c-407a-b17d-da17ce420010",
  version: 332266,
  entryNumber: 811709,
  date: new Date("2024-12-13"),
  description: "lobotomise meanwhile yowza customise unless",
  reference: "<value>",
  sourceType: null,
  sourceId: "d67196a1-9b2a-409e-8921-e333fb0997f0",
  currency: "East Caribbean Dollar",
  exchangeRate: 7553.49,
  circuitId: "a51f4372-9aea-4438-83d2-c3f2334c71e6",
  createdAt: new Date("2024-11-23T23:14:14.245Z"),
  updatedAt: new Date("2025-07-31T00:34:18.515Z"),
  lines: [],
  revisions: [
    {
      version: 789554,
      operation: "delete",
      revisedAt: new Date("2026-02-22T04:23:19.854Z"),
      revisedBy: "27aa63f1-a136-429c-a6f4-87260602d22a",
    },
  ],
};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `object`                                                                                             | *"journal_entry"*                                                                                    | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `id`                                                                                                 | *string*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `version`                                                                                            | *number*                                                                                             | :heavy_check_mark:                                                                                   | Versión actual del asiento. Empieza en 1 y sube con cada cambio contable.                            |
| `entryNumber`                                                                                        | *number*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `date`                                                                                               | [Date](../types/rfcdate.md)                                                                          | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `description`                                                                                        | *string*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `reference`                                                                                          | *string*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `sourceType`                                                                                         | *string*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `sourceId`                                                                                           | *string*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `currency`                                                                                           | *string*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `exchangeRate`                                                                                       | *number*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `circuitId`                                                                                          | *string*                                                                                             | :heavy_check_mark:                                                                                   | Circuito contable del asiento. null es el circuito General.                                          |
| `createdAt`                                                                                          | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)        | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `updatedAt`                                                                                          | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)        | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `lines`                                                                                              | [models.ApiSharedObjectbed5d5812a](../models/api-shared-objectbed5d5812a.md)[]                       | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `revisions`                                                                                          | [models.Revision](../models/revision.md)[]                                                           | :heavy_check_mark:                                                                                   | Historial de cambios contables, del más reciente al más antiguo. Vacío si el asiento nunca se editó. |