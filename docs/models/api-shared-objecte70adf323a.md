# ApiSharedObjecte70adf323a

## Example Usage

```typescript
import { ApiSharedObjecte70adf323a } from "lapyme/models";

let value: ApiSharedObjecte70adf323a = {
  bankAccountId: "365e7885-1a12-4d81-8579-5007d1118ae3",
  depositDate: new Date("2025-11-04"),
  reference: "<value>",
  journalEntryIds: [
    "49089def-cb27-4e26-8cbe-6ae8f846e373",
    "fa911e8a-75a1-4766-8428-565092248d25",
    "ed49aba5-8757-47e2-bd42-1d60dcda2575",
  ],
};
```

## Fields

| Field                              | Type                               | Required                           | Description                        |
| ---------------------------------- | ---------------------------------- | ---------------------------------- | ---------------------------------- |
| `bankAccountId`                    | *string*                           | :heavy_check_mark:                 | N/A                                |
| `depositDate`                      | [Date](../types/rfcdate.md)        | :heavy_check_mark:                 | N/A                                |
| `reference`                        | *string*                           | :heavy_check_mark:                 | N/A                                |
| `journalEntryIds`                  | *string*[]                         | :heavy_check_mark:                 | Every journal entry of this check. |