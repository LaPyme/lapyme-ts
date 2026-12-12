# ApiOrderWriteResponse

## Example Usage

```typescript
import { ApiOrderWriteResponse } from "lapyme/models";

let value: ApiOrderWriteResponse = {
  requestId: "<id>",
  data: {
    order: {
      object: "order",
      id: "59658c39-c825-4e87-8eb5-c84b1313295f",
      orderNumber: "<value>",
      rawOrderNumber: 771118,
      externalOrderReference: "<value>",
      orderDate: new Date("2024-04-21T06:07:22.953Z"),
      customerId: "3d149c5e-be20-4dcc-a5d0-7d40c7509174",
      customerName: "<value>",
      customerTaxId: "<id>",
      customerLocationId: "80ebc575-2749-4aa9-af03-7159d9920891",
      customerLocation: {
        id: "7bc9d399-b96f-4d46-a585-35e062e8f21f",
        name: "<value>",
      },
      itemsCount: 636515,
      totalUnits: 9870.75,
      discountAmount: 853624,
      discountPercentage: 4353.68,
      subtotal: 398727,
      taxAmount: 374425,
      total: 774492,
      currency: "USD",
      orderStatus: "open",
      preparationStatus: "partially_fulfilled",
      invoicingStatus: "invoiced",
      notes: "<value>",
      createdAt: new Date("2025-06-03T00:43:34.708Z"),
      updatedAt: new Date("2024-02-14T17:29:04.373Z"),
      createdByName: "<value>",
      salespersonId: "1d204c69-9362-48cf-863c-56a0607fc1d0",
      salespersonName: "<value>",
      createdBy: "61b45875-468e-406c-bee8-a835d0be4c60",
      voucherType: 90,
      lineItems: [],
      activeWarehouses: [],
      pendingPreparationWarehouseId: "f3dcbe40-22ec-43be-b36e-c45ecdf840e6",
      preparationGroups: [
        {
          id: "271abc0d-9a55-412a-886c-3a6f84ae1caf",
          status: "open",
          warehouseId: "4b49799f-766d-48c0-873e-9a7d44da2658",
          warehouseName: "<value>",
          deliveryMethod: "local_delivery",
          requestedAt: new Date("2025-08-02T03:17:07.184Z"),
          startedAt: new Date("2026-09-29T04:26:25.255Z"),
          closedAt: new Date("2024-05-10T03:20:26.834Z"),
          cancelledAt: new Date("2025-12-24T20:49:06.023Z"),
          notes: "<value>",
          lines: [],
        },
      ],
      preparations: [],
      invoices: [],
    },
  },
  warnings: [
    "<value 1>",
    "<value 2>",
    "<value 3>",
  ],
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `requestId`                                                                    | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `data`                                                                         | [models.ApiOrderWriteResponseData](../models/api-order-write-response-data.md) | :heavy_check_mark:                                                             | N/A                                                                            |
| `warnings`                                                                     | *any*[]                                                                        | :heavy_check_mark:                                                             | N/A                                                                            |