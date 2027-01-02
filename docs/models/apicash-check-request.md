# ApicashCheckRequest

## Example Usage

```typescript
import { ApicashCheckRequest } from "lapyme/models";

let value: ApicashCheckRequest = {
  registerId: "feafc820-d06c-40e1-9bb3-d683f5ffd203",
  clearedAt: new Date("2025-02-14"),
};
```

## Fields

| Field                                                          | Type                                                           | Required                                                       | Description                                                    |
| -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| `registerId`                                                   | *string*                                                       | :heavy_check_mark:                                             | The register that receives the cash. Its session must be open. |
| `clearedAt`                                                    | [Date](../types/rfcdate.md)                                    | :heavy_check_mark:                                             | N/A                                                            |