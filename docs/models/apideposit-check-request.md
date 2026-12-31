# ApidepositCheckRequest

## Example Usage

```typescript
import { ApidepositCheckRequest } from "lapyme/models";

let value: ApidepositCheckRequest = {
  bankAccountId: "c89253a4-38f0-4998-bb5c-08000e663823",
  depositDate: new Date("2026-04-08"),
};
```

## Fields

| Field                       | Type                        | Required                    | Description                 |
| --------------------------- | --------------------------- | --------------------------- | --------------------------- |
| `bankAccountId`             | *string*                    | :heavy_check_mark:          | N/A                         |
| `depositDate`               | [Date](../types/rfcdate.md) | :heavy_check_mark:          | N/A                         |
| `reference`                 | *string*                    | :heavy_minus_sign:          | N/A                         |