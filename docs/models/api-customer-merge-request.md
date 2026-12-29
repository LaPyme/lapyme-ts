# ApiCustomerMergeRequest

## Example Usage

```typescript
import { ApiCustomerMergeRequest } from "lapyme/models";

let value: ApiCustomerMergeRequest = {
  targetCustomerId: "1b975e1b-a8c0-40de-bc8f-cee918b1ed9e",
  sources: [
    {
      customerId: "b2308799-b0bf-477d-b48a-b5f6d3d5a266",
      mode: "location",
      locationName: "<value>",
    },
  ],
};
```

## Fields

| Field                | Type                 | Required             | Description          |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `targetCustomerId`   | *string*             | :heavy_check_mark:   | N/A                  |
| `targetName`         | *string*             | :heavy_minus_sign:   | N/A                  |
| `targetLocationName` | *string*             | :heavy_minus_sign:   | N/A                  |
| `sources`            | *models.Source*[]    | :heavy_check_mark:   | N/A                  |
| `dryRun`             | *boolean*            | :heavy_minus_sign:   | N/A                  |