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
      itemsCount: 545610,
      totalUnits: 5106.78,
      discountAmount: 8487,
      discountPercentage: 7194.27,
      subtotal: 779409,
      taxAmount: 368091,
      total: 459308,
      currency: "ARS",
      orderStatus: "open",
      preparationStatus: "partially_fulfilled",
      invoicingStatus: "pending",
      notes: "<value>",
      createdAt: new Date("2025-11-27T23:30:13.246Z"),
      updatedAt: new Date("2025-11-21T14:23:27.029Z"),
      createdByName: "<value>",
      salespersonId: "9f037159-d992-4089-b19a-afd6665cf26e",
      salespersonName: "<value>",
      createdBy: "701d204c-6993-4628-bcf6-3c56a0607fc1",
      voucherType: 90,
      lineItems: [],
      activeWarehouses: [],
      pendingPreparationWarehouseId: "1b458754-68e0-46ce-8e8a-835d0be4c60c",
      preparationGroups: [],
      preparations: [],
      invoices: [
        {
          object: "order_invoice",
          id: "3dcbe402-2ec3-4be3-a6ec-45ecdf840e6f",
          formattedInvoiceNumber: "<value>",
          invoiceDate: "<value>",
          createdAt: new Date("2025-05-02T05:51:43.538Z"),
          invoiceStatus: "not_required",
          itemsCount: 643251,
          totalUnits: 7439.86,
          total: 755678,
        },
      ],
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