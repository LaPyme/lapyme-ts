# ApiSaleTransactionSuccessResponseData

## Example Usage

```typescript
import { ApiSaleTransactionSuccessResponseData } from "lapyme/models";

let value: ApiSaleTransactionSuccessResponseData = {
  sale: {
    installments: [
      {
        position: 823068,
        dueDate: new Date("2027-11-13"),
        amount: 116105,
        openAmount: 393179,
        settlement: "pending",
        isOverdue: true,
      },
    ],
    nextOpenInstallment: {
      dueDate: new Date("2025-11-20"),
      openAmount: 92845,
    },
    overdueOpenTotal: 770361,
    balanceAboveSchedule: 833156,
    saleId: "794b6740-c2e0-482b-acec-1855cef0d7b4",
    invoicePdf: "<value>",
    customerId: "ded41bc6-dabc-4d4e-b141-fdffaaba418a",
    voucherType: "<value>",
    pointOfSaleId: "ed0c542a-1077-4b22-b4a4-ac1029727eb7",
    invoiceNumber: 828162,
    formattedInvoiceNumber: "<value>",
    invoiceStatus: "issued",
    invoiceDate: new Date("2027-05-16"),
    dueDate: new Date("2025-05-22"),
    currency: "Riel",
    subtotal: 385710,
    taxAmount: 792308,
    total: 736782,
    exemptAmount: 725806,
    nonTaxedAmount: 491567,
    tributesAmount: 917378,
    discountAmount: 487825,
    discountSource: null,
    discountId: "401eda48-5a3e-4523-b1d6-b87fd39ef4b2",
    discountName: "<value>",
    balance: 7435.08,
    createdAt: new Date("2025-04-11T21:48:36.021Z"),
  },
  normalizedSale: {
    customerId: "5ca544e9-cb53-4b0d-8c6c-7ee52b151db6",
    customerTaxCategoryOverride: "<value>",
    voucherType: 1006.57,
    pointOfSaleId: "d7664987-bf83-458a-9d2f-fc3abb352289",
    registerId: "91c0282f-0956-4dfc-9b42-a40ddf0a9e00",
    operatorId: "14ecf727-7ba1-4200-9d22-fae006673b6b",
    invoiceDate: new Date("2027-01-20"),
    dueDate: new Date("2025-02-08"),
    transferType: "ADC",
    serviceFrom: new Date("2026-10-24"),
    serviceTo: null,
    currency: "ARS",
    exchangeRate: 1858.18,
    sameCurrencyPayment: false,
    notes: "<value>",
    subtotal: 478807,
    taxAmount: 495108,
    total: 788208,
    exemptAmount: 860451,
    nonTaxedAmount: 652697,
    tributesAmount: 945907,
    nationalPerceptionAmount: 382307,
    grossIncomePerceptionAmount: 186311,
    grossIncomeTaxBreakdown: [],
    municipalPerceptionAmount: 481833,
    internalTributeAmount: 790609,
    uncategorizedVatPerceptionAmount: 504775,
    otherTributeAmount: 73047,
    discountType: "amount",
    discountValue: null,
    discountAmount: 485407,
    discountSource: "manual",
    discountId: "a75f6c66-72dd-4648-813d-a15863ea6816",
    discountName: "<value>",
    balance: 9250.16,
    isFullAmountPending: false,
    items: [],
    paymentMethods: [
      {
        methodId: "8514dae7-5282-4b11-8e2d-ef058a36bb27",
        amount: 641105,
        description: "snoopy whenever within",
        reference: "<value>",
        feeAmount: 270278,
        terminalId: "7ee521e3-7a84-4bb7-9be1-822a77b83dfd",
        cardBatchNumber: "<value>",
        cardCouponNumber: "<value>",
        cardInstallmentPlanCode: "<value>",
        cardBrand: "<value>",
        cashSource: {
          type: "register",
          id: "da423a76-c9b9-4036-b613-632e71534c51",
        },
      },
    ],
  },
  projectedEffects: {
    inventory: {
      willAffectStock: true,
      warehouseIds: [],
      productLineCount: 335436,
      totalQuantity: 1257.25,
    },
    accounting: {
      willCreateSaleEntry: true,
      willCreatePaymentEntry: true,
    },
    fiscal: {
      invoiceStatus: "pending",
      willIssueInvoice: false,
    },
    payments: {
      willCreatePayments: false,
      paymentMethodCount: 527283,
      totalAmount: 1691.77,
      pendingAmount: 58.24,
    },
  },
  idempotentReplay: false,
};
```

## Fields

| Field                                                                                                                                                | Type                                                                                                                                                 | Required                                                                                                                                             | Description                                                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `items`                                                                                                                                              | [models.ApiSharedObject0440e56bc9](../models/api-shared-object0440e56bc9.md)[]                                                                       | :heavy_minus_sign:                                                                                                                                   | N/A                                                                                                                                                  |
| `sale`                                                                                                                                               | [models.Sale](../models/sale.md)                                                                                                                     | :heavy_check_mark:                                                                                                                                   | N/A                                                                                                                                                  |
| `normalizedSale`                                                                                                                                     | [models.NormalizedSale](../models/normalized-sale.md)                                                                                                | :heavy_check_mark:                                                                                                                                   | N/A                                                                                                                                                  |
| `projectedEffects`                                                                                                                                   | [models.ApiSaleTransactionSuccessResponseProjectedEffects](../models/api-sale-transaction-success-response-projected-effects.md)                     | :heavy_check_mark:                                                                                                                                   | N/A                                                                                                                                                  |
| `idempotentReplay`                                                                                                                                   | *boolean*                                                                                                                                            | :heavy_check_mark:                                                                                                                                   | N/A                                                                                                                                                  |
| `registerSessionStarted`                                                                                                                             | *true*                                                                                                                                               | :heavy_minus_sign:                                                                                                                                   | Presente cuando la caja de la venta no tenía un turno abierto y la venta lo inició. Una repetición con la misma clave de idempotencia no lo incluye. |