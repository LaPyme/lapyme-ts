# UpdateApiOrderPreparationResponse

## Example Usage

```typescript
import { UpdateApiOrderPreparationResponse } from "lapyme/models/operations";

let value: UpdateApiOrderPreparationResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [
      "<value 1>",
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      order: {
        object: "order",
        id: "59658c39-c825-4e87-8eb5-c84b1313295f",
        orderNumber: "<value>",
        rawOrderNumber: 771118,
        externalOrderReference: "<value>",
        orderDate: new Date("2025-04-22T03:41:12.476Z"),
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
        discountSource: "automatic",
        discountId: "65cf26ef-701d-4204-ac69-93628cf63c56",
        discountName: null,
        discountAmount: 430642,
        discountPercentage: null,
        subtotal: 470516,
        taxAmount: 961268,
        total: 793999,
        currency: "ARS",
        orderStatus: "cancelled",
        preparationStatus: "unfulfilled",
        invoicingStatus: "pending",
        notes: "<value>",
        createdAt: new Date("2025-03-15T02:56:12.063Z"),
        updatedAt: new Date("2027-01-26T02:39:46.491Z"),
        createdByName: "<value>",
        salespersonId: "45875468-e06c-4ee8-8a83-5d0be4c60c14",
        salespersonName: "<value>",
        createdBy: "f3dcbe40-22ec-43be-b36e-c45ecdf840e6",
        voucherType: 90,
        lineItems: [
          {
            id: "271abc0d-9a55-412a-886c-3a6f84ae1caf",
            lineNumber: 156874,
            productId: "b49799f7-66d8-4c07-b3e9-a7d44da26583",
            productName: "<value>",
            sku: "<value>",
            orderedQuantity: 6096.95,
            allocatedQuantity: 5284.1,
            fulfilledQuantity: 3310.11,
            invoicedQuantity: 9144.03,
            cancelledQuantity: 2931.34,
            unitPrice: 118740,
            taxRateId: 507533,
            discountAmount: 694562,
            discountPercentage: 3103.8,
            discountSource: "manual",
            discountId: "5f0dfa58-e45e-4a09-927e-6d7197754d67",
            discountName: "<value>",
            subtotal: 688361,
          },
        ],
        activeWarehouses: [],
        pendingPreparationWarehouseId: "303abcd6-3abb-465c-8fc5-532581936d3c",
        preparationGroups: [
          {
            id: "d0a6bb0e-f518-4bd7-8fd1-a735554429d0",
            status: "cancelled",
            warehouseId: "b2dad7ad-b501-44ec-bdb2-9d8a2cefe860",
            warehouseName: "<value>",
            deliveryMethod: "pickup",
            requestedAt: new Date("2027-05-19T19:14:55.606Z"),
            startedAt: new Date("2025-06-13T01:12:09.499Z"),
            closedAt: new Date("2026-07-24T08:36:38.160Z"),
            cancelledAt: new Date("2026-09-06T04:38:33.893Z"),
            notes: "<value>",
            lines: [],
          },
        ],
        preparations: [],
        invoices: [
          {
            object: "order_invoice",
            id: "95055d21-b386-45b6-946a-2585a3cce931",
            formattedInvoiceNumber: "<value>",
            invoiceDate: "<value>",
            createdAt: new Date("2027-08-26T21:55:38.125Z"),
            invoiceStatus: "issued",
            itemsCount: 624392,
            totalUnits: 6612.65,
            total: 12479,
          },
        ],
      },
    },
    warnings: [
      "<value 1>",
    ],
  },
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `headers`                                                                | Record<string, *string*[]>                                               | :heavy_check_mark:                                                       | N/A                                                                      |
| `result`                                                                 | [models.ApiOrderWriteResponse](../../models/api-order-write-response.md) | :heavy_check_mark:                                                       | N/A                                                                      |