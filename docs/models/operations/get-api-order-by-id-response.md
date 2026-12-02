# GetApiOrderByIdResponse

## Example Usage

```typescript
import { GetApiOrderByIdResponse } from "lapyme/models/operations";

let value: GetApiOrderByIdResponse = {
  headers: {},
  result: {
    requestId: "<id>",
    data: {
      object: "order",
      id: "ecd88c10-d2c7-4079-ad43-8055af3ce45a",
      orderNumber: "<value>",
      rawOrderNumber: 333031,
      externalOrderReference: "<value>",
      orderDate: new Date("2025-08-08T13:56:23.378Z"),
      customerId: "75a9a001-4f63-4b6e-8a5a-87a7cbd1b404",
      customerName: "<value>",
      customerTaxId: "<id>",
      itemsCount: 574102,
      totalUnits: 2873.18,
      discountAmount: 827815,
      discountPercentage: 9834.09,
      subtotal: 308884,
      taxAmount: 110789,
      total: 843677,
      currency: "USD",
      orderStatus: "completed",
      preparationStatus: "in_progress",
      invoicingStatus: "pending",
      notes: "<value>",
      createdAt: new Date("2026-09-11T06:20:37.450Z"),
      updatedAt: new Date("2024-10-05T20:11:14.963Z"),
      createdByName: "<value>",
      salespersonId: "277b8ccb-bfb6-45f9-978e-da866a6a67e3",
      salespersonName: "<value>",
      createdBy: "e909ec68-c354-41cb-b511-9ac04243bc83",
      voucherType: 90,
      lineItems: [
        {
          id: "a3998fea-4a0b-4449-a433-6fea01a3326b",
          lineNumber: 952223,
          productId: "90852873-ceab-4d1b-835d-7ead30af7c4b",
          productName: "<value>",
          sku: "<value>",
          orderedQuantity: 9798.55,
          allocatedQuantity: 4408.76,
          fulfilledQuantity: 1293.75,
          invoicedQuantity: 2598.21,
          cancelledQuantity: 3488.44,
          unitPrice: 360446,
          taxRateId: 301920,
          discountAmount: null,
          discountPercentage: 4668.62,
          subtotal: 106592,
        },
      ],
      activeWarehouses: [
        {
          id: "9a745089-ddd5-4575-b6ff-2494d9d9a409",
          name: "<value>",
          isDefault: false,
        },
      ],
      pendingPreparationWarehouseId: "52288076-441e-43ac-9a39-69a519bfd32d",
      preparationGroups: [
        {
          id: "7f4051f3-77ec-4ebd-89e9-380ff26954db",
          status: "closed",
          warehouseId: "5f3e2102-2b44-4fab-9075-364df03bc86b",
          warehouseName: "<value>",
          deliveryMethod: "shipping",
          requestedAt: new Date("2024-09-03T04:04:08.479Z"),
          startedAt: new Date("2024-07-17T01:28:11.052Z"),
          closedAt: new Date("2026-12-30T23:55:44.368Z"),
          cancelledAt: new Date("2025-05-24T13:34:01.148Z"),
          notes: "<value>",
          lines: [],
        },
      ],
      preparations: [
        {
          object: "order_preparation",
          id: "9fc801e1-893a-4b8b-8d7d-6c3b0ddfa7ad",
          preparedAt: new Date("2026-08-25T18:24:54.921Z"),
          warehouseName: "<value>",
          deliveryMethod: "local_delivery",
          remitoDeliveryId: "69396fd8-acef-439a-acd9-a3b131a09695",
          formattedRemitoNumber: "<value>",
          lines: [],
        },
      ],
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
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `headers`                                                                  | Record<string, *string*[]>                                                 | :heavy_check_mark:                                                         | N/A                                                                        |
| `result`                                                                   | [models.ApiOrderDetailResponse](../../models/api-order-detail-response.md) | :heavy_check_mark:                                                         | N/A                                                                        |