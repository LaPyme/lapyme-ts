# ApiCurrentMemberResponse

## Example Usage

```typescript
import { ApiCurrentMemberResponse } from "lapyme/models";

let value: ApiCurrentMemberResponse = {
  requestId: "<id>",
  data: {
    object: "member",
    id: "057a9dc8-c933-43dd-84f5-a8beb8a3d850",
    name: "<value>",
    isActive: true,
    isOwner: false,
    authority: "member",
    role: {
      id: "bb507432-1d46-4360-aa84-46deba2fcf9f",
      name: "<value>",
    },
    permissions: [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    dataVisibility: "assigned_customers",
    warehouseVisibility: "all",
    assignedWarehouses: [
      {
        id: "b0fcec8a-da12-40c4-a3bc-934e11af5af6",
        name: "<value>",
      },
    ],
    assignedPointsOfSale: [
      {
        id: "b6bcac2b-3bca-49e5-b872-c1ab8cdf6bd2",
        name: "<value>",
      },
    ],
  },
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `requestId`                                                                          | *string*                                                                             | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `data`                                                                               | [models.ApiCurrentMemberResponseData](../models/api-current-member-response-data.md) | :heavy_check_mark:                                                                   | N/A                                                                                  |