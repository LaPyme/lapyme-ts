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
      customerLocationId: "4def41de-9502-4e42-a77b-8ccbbfb65f97",
      customerLocation: {
        id: "7bc9d399-b96f-4d46-a585-35e062e8f21f",
        name: "<value>",
      },
      itemsCount: 866347,
      totalUnits: 6298.76,
      discountAmount: 516712,
      discountPercentage: 4229.81,
      subtotal: 676303,
      taxAmount: 411932,
      total: 650563,
      currency: "ARS",
      orderStatus: "completed",
      preparationStatus: "cancelled",
      invoicingStatus: "pending",
      notes: "<value>",
      createdAt: new Date("2026-10-08T17:14:29.637Z"),
      updatedAt: new Date("2025-10-25T17:56:17.830Z"),
      createdByName: "<value>",
      salespersonId: "09ec68c3-541c-4b51-a19a-c04243bc83e9",
      salespersonName: "<value>",
      createdBy: "3998fea4-a0b4-4494-b336-fea01a3326b9",
      voucherType: 90,
      lineItems: [],
      activeWarehouses: [
        {
          id: "0852873c-eabd-41b3-b5d7-ead30af7c4b0",
          name: "<value>",
          isDefault: true,
        },
      ],
      pendingPreparationWarehouseId: "45541971-89a7-4450-989d-dd55756ff249",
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
      preparations: [
        {
          object: "order_preparation",
          id: "d9a409ef-f522-4880-9764-41e3aca3969a",
          orderId: "19bfd32d-5a7f-4405-81f3-77ecebd9e938",
          preparedAt: new Date("2026-10-30T14:54:17.545Z"),
          warehouseName: "<value>",
          deliveryMethod: "pickup",
          remitoDeliveryId: "6954db39-5f3e-4210-b22b-44fab075364d",
          formattedRemitoNumber: null,
          lines: [],
        },
      ],
      invoices: [
        {
          object: "order_invoice",
          id: "c86b7723-d27f-4c7c-a389-fc801e1893ab",
          formattedInvoiceNumber: "<value>",
          invoiceDate: "<value>",
          createdAt: new Date("2026-07-09T18:59:28.332Z"),
          invoiceStatus: "pending",
          itemsCount: 813182,
          totalUnits: 3818.3,
          total: 753228,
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