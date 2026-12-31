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
      discountSource: "automatic",
      discountId: "a6a67e34-e909-4ec6-98c3-541cb5119ac0",
      discountName: "<value>",
      discountAmount: 284164,
      discountPercentage: 7354.8,
      subtotal: 764574,
      taxAmount: 533962,
      total: 241081,
      currency: "USD",
      orderStatus: "completed",
      preparationStatus: "fulfilled",
      invoicingStatus: "pending",
      notes: "<value>",
      createdAt: new Date("2025-11-15T15:36:03.056Z"),
      updatedAt: new Date("2025-07-18T11:14:46.344Z"),
      createdByName: "<value>",
      salespersonId: "fea4a0b4-4943-436f-aea0-1a3326b9f690",
      salespersonName: "<value>",
      createdBy: "52873cea-bd1b-435d-87ea-d30af7c4b0f7",
      voucherType: 90,
      lineItems: [],
      activeWarehouses: [],
      pendingPreparationWarehouseId: "4197189a-7450-489d-bdd5-5756ff2494d9",
      preparationGroups: [
        {
          id: "d0a6bb0e-f518-4bd7-8fd1-a735554429d0",
          status: "cancelled",
          warehouseId: "b2dad7ad-b501-44ec-bdb2-9d8a2cefe860",
          warehouseName: "<value>",
          deliveryMethod: "pickup",
          requestedAt: new Date("2026-05-19T14:17:27.657Z"),
          startedAt: new Date("2024-06-12T04:46:34.823Z"),
          closedAt: new Date("2025-07-23T21:05:22.907Z"),
          cancelledAt: new Date("2025-09-05T18:04:57.376Z"),
          notes: "<value>",
          lines: [],
        },
      ],
      preparations: [
        {
          object: "order_preparation",
          id: "409eff52-2880-4764-a41e-3aca3969a519",
          orderId: "fd32d5a7-f405-41f3-877e-cebd9e9380ff",
          preparedAt: new Date("2025-03-31T23:34:43.348Z"),
          warehouseName: "<value>",
          deliveryMethod: "local_delivery",
          remitoDeliveryId: "4db395f3-e210-422b-a44f-ab075364df03",
          formattedRemitoNumber: "<value>",
          lines: [
            {
              id: "6b7723d2-7fc7-4c38-b9fc-801e1893ab8b",
              orderLineId: "7d6c3b0d-dfa7-4ad3-8e56-69396fd8acef",
              productId: "acd9a3b1-31a0-4969-85ba-38358671629d",
              productName: "<value>",
              sku: "<value>",
              variantOptions: {
                "key": "<value>",
                "key1": "<value>",
              },
              optionNames: [
                "<value 1>",
                "<value 2>",
                "<value 3>",
              ],
              quantity: 4484.47,
              orderedQuantity: 9820.7,
              unitPrice: 987454,
              discountPercentage: 1218.28,
            },
          ],
        },
      ],
      invoices: [
        {
          object: "order_invoice",
          id: "95055d21-b386-45b6-946a-2585a3cce931",
          formattedInvoiceNumber: "<value>",
          invoiceDate: "<value>",
          createdAt: new Date("2026-08-26T19:08:30.489Z"),
          invoiceStatus: "issued",
          itemsCount: 624392,
          totalUnits: 6612.65,
          total: 12479,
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