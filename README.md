# lapyme

Official TypeScript SDK for La Pyme's public API.

Use La Pyme as the business operations layer for custom backends, scripts,
workers, and automations. Manage customers, products, sales, purchases,
inventory, payments, and reports with typed requests and responses.

To learn more, check the [API reference](https://docs.lapyme.com.ar/api-reference)
and the copy-pasteable workflows in [`examples/`](examples/).

```bash
pnpm add lapyme
```

```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  bearerAuth: process.env["LAPYME_API_KEY"] ?? "",
});

const externalOrderId = "shopify-1001";
const customerId = "cus_...";
const pointOfSaleId = "pos_...";
const productId = "prod_...";

const sale = await lapyme.sales.create({
  idempotencyKey: `sale:shopify:${externalOrderId}`,
  body: {
    customerId,
    pointOfSaleId,
    voucherType: 6,
    invoiceDate: new Date("2026-05-24"),
    currency: "PES",
    items: [
      {
        productId,
        quantity: 1,
        unitPrice: 125000,
      },
    ],
  },
});

console.log(sale.result.data.sale.id);
```

Set API keys as `LAPYME_API_KEY` in your server environment and pass that value
to the SDK constructor as `bearerAuth`. Do not expose API keys in browser code.

See [`examples/`](examples/) for copy-pasteable workflows, including
credential checks, sales, purchase orders, reports, and error handling.

[![License: MIT](https://img.shields.io/badge/LICENSE_//_MIT-3b5bdb?style=for-the-badge&labelColor=eff6ff)](https://opensource.org/licenses/MIT)


<!-- Start Summary [summary] -->
## Summary

La Pyme API: Resources and workflows for purchases, sales, inventory, contacts, products, reports, and settings.
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [lapyme](#lapyme)
  * [SDK Installation](#sdk-installation)
  * [Requirements](#requirements)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Standalone functions](#standalone-functions)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Debugging](#debugging)
* [Development](#development)
  * [Versioning](#versioning)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

The SDK can be installed with either [npm](https://www.npmjs.com/), [pnpm](https://pnpm.io/), [bun](https://bun.sh/) or [yarn](https://classic.yarnpkg.com/en/) package managers.

### NPM

```bash
npm add lapyme
```

### PNPM

```bash
pnpm add lapyme
```

### Bun

```bash
bun add lapyme
```

### Yarn

```bash
yarn add lapyme
```

> [!NOTE]
> This package is published as an ES Module (ESM) only. For applications using
> CommonJS, use `await import("lapyme")` to import and use this package.
<!-- End SDK Installation [installation] -->

<!-- Start Requirements [requirements] -->
## Requirements

For supported JavaScript runtimes, please consult [RUNTIMES.md](RUNTIMES.md).

### Lazy operation loading in Node.js

The `/node` entry point and its lazy SDK classes are generated for every SDK. No `gen.yaml` flag is needed; Node.js applications opt in to loading operation functions on first use by changing their import:

```typescript
import { Lapyme } from "lapyme/node";

const sdk = new Lapyme();
```

The `/node` entry point keeps the same method signatures, pagination behaviour, and response helpers. Operation modules load through dynamic imports when a method is called. Models and error classes are shared with the standard entry points, rather than bundled into separate copies.

The standard package entry point and SDK subpaths retain their static imports. Keep using those entry points in browser bundles, including IIFE and UMD builds, to avoid dynamic-import chunks. Custom root exports may still load additional modules.

The Node SDK classes live in `src/sdk/*.lazy.ts`. Custom code regions in the standard SDK classes are not copied to these classes; apply any required customisations to their separate regions. Accept-header enums have the same values, but their enum objects are specific to each entry point.

Generated model schemas are constructed synchronously and cached on first use with either entry point. Importing a model does not construct its schema; parsing or inspecting a schema does. This does not require changing the configured Zod version.

`Object.freeze`, `Object.seal`, and `Object.preventExtensions` construct the schema and apply to the cached Zod object. Zod's own restrictions on frozen schemas still apply, including methods that install properties on first access.
<!-- End Requirements [requirements] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await lapyme.api.getApiBalanceSheet({});

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name         | Type | Scheme      | Environment Variable |
| ------------ | ---- | ----------- | -------------------- |
| `bearerAuth` | http | HTTP Bearer | `LAPYME_BEARER_AUTH` |

To authenticate with the API the `bearerAuth` parameter must be set when initializing the SDK client instance. For example:
```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await lapyme.api.getApiBalanceSheet({});

  console.log(result);
}

run();

```
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Api](docs/sdks/api/README.md)

* [getApiBalanceSheet](docs/sdks/api/README.md#getapibalancesheet) - Obtener balance general
* [getApiCashFlow](docs/sdks/api/README.md#getapicashflow) - Obtener flujo de efectivo
* [getApiIncomeStatementByPeriod](docs/sdks/api/README.md#getapiincomestatementbyperiod) - Obtener estado de resultados por período
* [getApiContactStatement](docs/sdks/api/README.md#getapicontactstatement) - Obtener cuenta corriente de un contacto
* [getApiAccountLedgers](docs/sdks/api/README.md#getapiaccountledgers) - Listar movimientos de varias cuentas
* [sendApiSale](docs/sdks/api/README.md#sendapisale) - Solicitar el envío del comprobante
* [uploadApiPurchaseAttachment](docs/sdks/api/README.md#uploadapipurchaseattachment) - Reservar o completar la carga de un archivo adjunto
* [uploadApiCustomerPaymentAttachment](docs/sdks/api/README.md#uploadapicustomerpaymentattachment) - Reservar o completar la carga de un archivo adjunto
* [uploadApiSupplierPaymentAttachment](docs/sdks/api/README.md#uploadapisupplierpaymentattachment) - Reservar o completar la carga de un archivo adjunto
* [createApiStatement](docs/sdks/api/README.md#createapistatement) - Import statement
* [getApiStatement](docs/sdks/api/README.md#getapistatement) - Get statement
* [listApiStatementPeriods](docs/sdks/api/README.md#listapistatementperiods) - List statement periods
* [listApiStatementLines](docs/sdks/api/README.md#listapistatementlines) - List statement lines
* [resolveApiStatementLine](docs/sdks/api/README.md#resolveapistatementline) - Resolve statement line
* [confirmApiStatementSuggestions](docs/sdks/api/README.md#confirmapistatementsuggestions) - Confirm statement suggestions
* [listApiReconciliationRules](docs/sdks/api/README.md#listapireconciliationrules) - List reconciliation rules
* [createApiReconciliationRule](docs/sdks/api/README.md#createapireconciliationrule) - Create reconciliation rule
* [updateApiReconciliationRule](docs/sdks/api/README.md#updateapireconciliationrule) - Update reconciliation rule
* [deleteApiReconciliationRule](docs/sdks/api/README.md#deleteapireconciliationrule) - Delete reconciliation rule
* [previewApiUsdTreasuryRevaluation](docs/sdks/api/README.md#previewapiusdtreasuryrevaluation) - Preview USD Treasury revaluation
* [applyApiUsdTreasuryRevaluation](docs/sdks/api/README.md#applyapiusdtreasuryrevaluation) - Apply USD Treasury revaluation
* [getApiCashProjection](docs/sdks/api/README.md#getapicashprojection) - Get cash projection
* [listApiCashProjectionItems](docs/sdks/api/README.md#listapicashprojectionitems) - List cash projection items
* [listApiCashExpectedDates](docs/sdks/api/README.md#listapicashexpecteddates) - List cash expected dates
* [saveApiCashExpectedDate](docs/sdks/api/README.md#saveapicashexpecteddate) - Save cash expected date
* [deleteApiCashExpectedDate](docs/sdks/api/README.md#deleteapicashexpecteddate) - Delete cash expected date
* [listApiCashPlanItems](docs/sdks/api/README.md#listapicashplanitems) - List cash plan items
* [createApiCashPlanItem](docs/sdks/api/README.md#createapicashplanitem) - Create cash plan item
* [getApiCashPlanItem](docs/sdks/api/README.md#getapicashplanitem) - Get cash plan item
* [updateApiCashPlanItem](docs/sdks/api/README.md#updateapicashplanitem) - Update cash plan item
* [deleteApiCashPlanItem](docs/sdks/api/README.md#deleteapicashplanitem) - Delete cash plan item
* [saveApiCashPlanItemException](docs/sdks/api/README.md#saveapicashplanitemexception) - Save cash plan item exception
* [deleteApiCashPlanItemException](docs/sdks/api/README.md#deleteapicashplanitemexception) - Delete cash plan item exception
* [splitApiCashPlanItem](docs/sdks/api/README.md#splitapicashplanitem) - Split cash plan item
* [convertApiCashPlanItemToFixed](docs/sdks/api/README.md#convertapicashplanitemtofixed) - Convert cash plan item to fixed
* [listApiCashPlanSuggestions](docs/sdks/api/README.md#listapicashplansuggestions) - List cash plan suggestions
* [acceptApiCashPlanSuggestions](docs/sdks/api/README.md#acceptapicashplansuggestions) - Accept cash plan suggestions
* [dismissApiCashPlanSuggestions](docs/sdks/api/README.md#dismissapicashplansuggestions) - Dismiss cash plan suggestions
* [listApiCashPlanScenarios](docs/sdks/api/README.md#listapicashplanscenarios) - List cash plan scenarios
* [createApiCashPlanScenario](docs/sdks/api/README.md#createapicashplanscenario) - Create cash plan scenario
* [updateApiCashPlanScenario](docs/sdks/api/README.md#updateapicashplanscenario) - Update cash plan scenario
* [archiveApiCashPlanScenario](docs/sdks/api/README.md#archiveapicashplanscenario) - Archive cash plan scenario
* [updateApiCashProjectionSettings](docs/sdks/api/README.md#updateapicashprojectionsettings) - Update cash projection settings
* [listApiDiscounts](docs/sdks/api/README.md#listapidiscounts) - List discounts
* [createApiDiscount](docs/sdks/api/README.md#createapidiscount) - Create discount
* [getApiDiscount](docs/sdks/api/README.md#getapidiscount) - Get discount
* [updateApiDiscount](docs/sdks/api/README.md#updateapidiscount) - Update discount
* [deleteApiDiscount](docs/sdks/api/README.md#deleteapidiscount) - Delete discount
* [pauseApiDiscount](docs/sdks/api/README.md#pauseapidiscount) - Pause discount
* [resumeApiDiscount](docs/sdks/api/README.md#resumeapidiscount) - Resume discount
* [listApiSettlementPendingItems](docs/sdks/api/README.md#listapisettlementpendingitems) - List pending processor items
* [listApiSettlements](docs/sdks/api/README.md#listapisettlements) - List settlements
* [createApiSettlement](docs/sdks/api/README.md#createapisettlement) - Create settlement
* [getApiSettlement](docs/sdks/api/README.md#getapisettlement) - Get settlement
* [voidApiSettlement](docs/sdks/api/README.md#voidapisettlement) - Void settlement
* [createApiProcessorCorrection](docs/sdks/api/README.md#createapiprocessorcorrection) - Create processor correction
* [getApiOrganization](docs/sdks/api/README.md#getapiorganization) - Obtener la organización autenticada
* [listApiMembers](docs/sdks/api/README.md#listapimembers) - Listar miembros de la organización
* [getApiCurrentMember](docs/sdks/api/README.md#getapicurrentmember) - Obtener el miembro autenticado
* [listApiBankAccounts](docs/sdks/api/README.md#listapibankaccounts) - Listar cuentas bancarias
* [createApiBankAccount](docs/sdks/api/README.md#createapibankaccount) - Crear una cuenta bancaria
* [getApiBankAccount](docs/sdks/api/README.md#getapibankaccount) - Obtener una cuenta bancaria
* [updateApiBankAccount](docs/sdks/api/README.md#updateapibankaccount) - Actualizar una cuenta bancaria
* [listApiTreasuryBalances](docs/sdks/api/README.md#listapitreasurybalances) - Listar saldos de tesorería
* [getApiTreasuryMovement](docs/sdks/api/README.md#getapitreasurymovement) - get manual Treasury movement
* [updateApiTreasuryMovement](docs/sdks/api/README.md#updateapitreasurymovement) - update manual Treasury movement
* [deleteApiTreasuryMovement](docs/sdks/api/README.md#deleteapitreasurymovement) - delete manual Treasury movement
* [createApiTreasuryMovement](docs/sdks/api/README.md#createapitreasurymovement) - create manual Treasury movement
* [listApiTreasuryMovements](docs/sdks/api/README.md#listapitreasurymovements) - Listar movimientos de tesorería
* [createApiCustomerMerge](docs/sdks/api/README.md#createapicustomermerge) - Combinar clientes
* [listApiFundsTransfers](docs/sdks/api/README.md#listapifundstransfers) - Listar transferencias de fondos
* [createApiFundsTransfer](docs/sdks/api/README.md#createapifundstransfer) - Crear una transferencia de fondos
* [getApiFundsTransfer](docs/sdks/api/README.md#getapifundstransfer) - Obtener una transferencia de fondos
* [voidApiFundsTransfer](docs/sdks/api/README.md#voidapifundstransfer) - Anular una transferencia de fondos
* [listApiTaxRates](docs/sdks/api/README.md#listapitaxrates) - Listar alícuotas impositivas
* [listApiVoucherTypes](docs/sdks/api/README.md#listapivouchertypes) - Listar tipos de comprobante válidos
* [bulkSaveApiProducts](docs/sdks/api/README.md#bulksaveapiproducts) - Guardar productos en lote
* [listApiProductMetafieldDefinitions](docs/sdks/api/README.md#listapiproductmetafielddefinitions) - Listar definiciones de campos personalizados de productos
* [createApiProductMetafieldDefinition](docs/sdks/api/README.md#createapiproductmetafielddefinition) - Crear definición de campo personalizado
* [listApiProductVariantMetafieldDefinitions](docs/sdks/api/README.md#listapiproductvariantmetafielddefinitions) - Listar definiciones de campos personalizados de variantes
* [createApiProductVariantMetafieldDefinition](docs/sdks/api/README.md#createapiproductvariantmetafielddefinition) - Crear definición de campo personalizado
* [saveApiProductVariants](docs/sdks/api/README.md#saveapiproductvariants) - Guardar las variantes de un producto
* [deleteApiProduct](docs/sdks/api/README.md#deleteapiproduct) - Eliminar o archivar producto
* [patchApiProductMetafields](docs/sdks/api/README.md#patchapiproductmetafields) - Actualizar campos personalizados de un producto
* [deleteApiPriceList](docs/sdks/api/README.md#deleteapipricelist) - Eliminar lista de precios
* [saveApiPriceListPrices](docs/sdks/api/README.md#saveapipricelistprices) - Guardar precios de productos en una lista
* [listApiPriceListPrices](docs/sdks/api/README.md#listapipricelistprices) - Listar precios resueltos de una lista
* [getApiPriceListPrice](docs/sdks/api/README.md#getapipricelistprice) - Obtener un precio resuelto de una lista
* [listApiWebhookEventTypes](docs/sdks/api/README.md#listapiwebhookeventtypes) - Listar tipos de evento de webhook
* [listApiWebhookEndpoints](docs/sdks/api/README.md#listapiwebhookendpoints) - Listar endpoints de webhook
* [createApiWebhookEndpoint](docs/sdks/api/README.md#createapiwebhookendpoint) - Crear endpoint de webhook
* [getApiWebhookEndpoint](docs/sdks/api/README.md#getapiwebhookendpoint) - Obtener endpoint de webhook
* [updateApiWebhookEndpoint](docs/sdks/api/README.md#updateapiwebhookendpoint) - Actualizar endpoint de webhook
* [pauseApiWebhookEndpoint](docs/sdks/api/README.md#pauseapiwebhookendpoint) - Pausar endpoint de webhook
* [resumeApiWebhookEndpoint](docs/sdks/api/README.md#resumeapiwebhookendpoint) - Reanudar endpoint de webhook
* [disableApiWebhookEndpoint](docs/sdks/api/README.md#disableapiwebhookendpoint) - Deshabilitar endpoint de webhook
* [rotateSecretApiWebhookEndpoint](docs/sdks/api/README.md#rotatesecretapiwebhookendpoint) - Rotar secreto de webhook
* [testApiWebhookEndpoint](docs/sdks/api/README.md#testapiwebhookendpoint) - Probar endpoint de webhook
* [listApiQuotes](docs/sdks/api/README.md#listapiquotes) - Listar presupuestos
* [createApiQuote](docs/sdks/api/README.md#createapiquote) - Crear presupuesto
* [getApiQuoteById](docs/sdks/api/README.md#getapiquotebyid) - Obtener presupuesto por ID
* [updateApiQuote](docs/sdks/api/README.md#updateapiquote) - Reemplazar presupuesto en borrador
* [listApiDeliveryNotes](docs/sdks/api/README.md#listapideliverynotes) - Listar remitos
* [createApiDeliveryNote](docs/sdks/api/README.md#createapideliverynote) - Crear remito
* [getApiDeliveryNoteById](docs/sdks/api/README.md#getapideliverynotebyid) - Obtener remito por ID
* [issueApiDeliveryNote](docs/sdks/api/README.md#issueapideliverynote) - Emitir remito
* [voidApiDeliveryNote](docs/sdks/api/README.md#voidapideliverynote) - Anular remito
* [~~listApiRemitos~~](docs/sdks/api/README.md#listapiremitos) - Listar remitos (ruta anterior) :warning: **Deprecated**
* [~~getApiRemitoById~~](docs/sdks/api/README.md#getapiremitobyid) - Obtener remito por ID (ruta anterior) :warning: **Deprecated**
* [queryApiReferenceCandidates](docs/sdks/api/README.md#queryapireferencecandidates) - Consultar candidatos de referencia en lote
* [listApiReferenceCandidates](docs/sdks/api/README.md#listapireferencecandidates) - Listar candidatos de referencia
* [getApiReportCatalog](docs/sdks/api/README.md#getapireportcatalog) - Consultar catálogo de reportes
* [updateApiPurchase](docs/sdks/api/README.md#updateapipurchase) - Actualizar compra
* [deleteApiPurchase](docs/sdks/api/README.md#deleteapipurchase) - Eliminar compra
* [updateApiPurchaseOrder](docs/sdks/api/README.md#updateapipurchaseorder) - Actualizar orden de compra
* [deleteApiDraftPurchaseOrder](docs/sdks/api/README.md#deleteapidraftpurchaseorder) - Eliminar orden de compra en borrador
* [archiveApiOrder](docs/sdks/api/README.md#archiveapiorder) - Archivar pedido
* [updateApiOrderPreparation](docs/sdks/api/README.md#updateapiorderpreparation) - Actualizar preparación pendiente
* [createApiOrderPreparation](docs/sdks/api/README.md#createapiorderpreparation) - Marcar líneas como preparadas
* [cancelApiOrderPreparation](docs/sdks/api/README.md#cancelapiorderpreparation) - Cancelar preparación
* [downloadApiPurchaseDocument](docs/sdks/api/README.md#downloadapipurchasedocument) - Descargar documento de compra
* [createApiOrderInvoice](docs/sdks/api/README.md#createapiorderinvoice) - Facturar pedido
* [invoiceApiSale](docs/sdks/api/README.md#invoiceapisale) - Facturar una venta existente
* [listApiCustomerMetafieldDefinitions](docs/sdks/api/README.md#listapicustomermetafielddefinitions) - Listar definiciones de campos personalizados de clientes
* [createApiCustomerMetafieldDefinition](docs/sdks/api/README.md#createapicustomermetafielddefinition) - Crear definición de campo personalizado
* [listApiSaleMetafieldDefinitions](docs/sdks/api/README.md#listapisalemetafielddefinitions) - Listar definiciones de campos personalizados de ventas
* [createApiSaleMetafieldDefinition](docs/sdks/api/README.md#createapisalemetafielddefinition) - Crear definición de campo personalizado
* [listApiCustomerLocations](docs/sdks/api/README.md#listapicustomerlocations) - Listar sucursales del cliente
* [createApiCustomerLocation](docs/sdks/api/README.md#createapicustomerlocation) - Crear sucursal del cliente
* [getApiCustomerLocation](docs/sdks/api/README.md#getapicustomerlocation) - Obtener sucursal del cliente
* [updateApiCustomerLocation](docs/sdks/api/README.md#updateapicustomerlocation) - Actualizar sucursal del cliente
* [downloadApiSaleDocument](docs/sdks/api/README.md#downloadapisaledocument) - Descargar comprobante de venta
* [createApiStandaloneCreditNote](docs/sdks/api/README.md#createapistandalonecreditnote) - Crear nota de crédito independiente
* [applyApiCreditNote](docs/sdks/api/README.md#applyapicreditnote) - Aplicar una nota de crédito emitida
* [previewApiSupplierPaymentGanancias](docs/sdks/api/README.md#previewapisupplierpaymentganancias) - Calcular retención de Ganancias sin registrar un pago
* [downloadApiSupplierPaymentWithholdingCertificate](docs/sdks/api/README.md#downloadapisupplierpaymentwithholdingcertificate) - Descargar certificado de retención de un pago a proveedor
* [updateApiSupplierPayment](docs/sdks/api/README.md#updateapisupplierpayment) - Actualizar pago a proveedor
* [listApiCashSources](docs/sdks/api/README.md#listapicashsources) - Listar cajas para efectivo
* [createApiInventoryAssembly](docs/sdks/api/README.md#createapiinventoryassembly) - Assemble or disassemble stock
* [createApiInventoryCount](docs/sdks/api/README.md#createapiinventorycount) - Create inventory count
* [getApiInventoryCount](docs/sdks/api/README.md#getapiinventorycount) - Get count and warning fingerprint
* [saveApiInventoryCountLines](docs/sdks/api/README.md#saveapiinventorycountlines) - Save counted numbers and quantities
* [reviewApiInventoryCount](docs/sdks/api/README.md#reviewapiinventorycount) - Start inventory count review
* [reopenApiInventoryCount](docs/sdks/api/README.md#reopenapiinventorycount) - Reopen inventory count for recount
* [completeApiInventoryCount](docs/sdks/api/README.md#completeapiinventorycount) - Complete inventory count
* [listApiInventoryLots](docs/sdks/api/README.md#listapiinventorylots) - List inventory lots
* [getApiInventoryLot](docs/sdks/api/README.md#getapiinventorylot) - Get lot balances and movements
* [listApiPendingInventoryLots](docs/sdks/api/README.md#listapipendinginventorylots) - List pending numbers
* [assignApiPendingInventoryLot](docs/sdks/api/README.md#assignapipendinginventorylot) - Assign pending number
* [listApiAccountingAccounts](docs/sdks/api/README.md#listapiaccountingaccounts) - Listar cuentas contables
* [createApiAccountingAccount](docs/sdks/api/README.md#createapiaccountingaccount) - Crear cuenta contable
* [getApiAccountingAccount](docs/sdks/api/README.md#getapiaccountingaccount) - Obtener cuenta contable
* [updateApiAccountingAccount](docs/sdks/api/README.md#updateapiaccountingaccount) - Actualizar cuenta contable
* [deactivateApiAccountingAccount](docs/sdks/api/README.md#deactivateapiaccountingaccount) - Desactivar cuenta contable
* [listApiCostCenterDimensions](docs/sdks/api/README.md#listapicostcenterdimensions) - Listar dimensiones de centros de costo
* [saveApiCostCenters](docs/sdks/api/README.md#saveapicostcenters) - Guardar una dimensión y sus centros de costo
* [listApiCostCenters](docs/sdks/api/README.md#listapicostcenters) - Listar centros de costo
* [getApiTrialBalance](docs/sdks/api/README.md#getapitrialbalance) - Obtener sumas y saldos
* [getApiAccountsReceivable](docs/sdks/api/README.md#getapiaccountsreceivable) - Obtener cuentas a cobrar
* [getApiAccountsPayable](docs/sdks/api/README.md#getapiaccountspayable) - Obtener cuentas a pagar
* [getApiDueDateForecast](docs/sdks/api/README.md#getapiduedateforecast) - Obtener pronóstico de vencimientos
* [listApiDueDateForecastItems](docs/sdks/api/README.md#listapiduedateforecastitems) - Listar el detalle de una celda de vencimientos
* [getApiIncomeStatement](docs/sdks/api/README.md#getapiincomestatement) - Obtener estado de resultados
* [getApiComparativeIncomeStatement](docs/sdks/api/README.md#getapicomparativeincomestatement) - Obtener estado de resultados comparativo
* [getApiIncomeStatementByCostCenter](docs/sdks/api/README.md#getapiincomestatementbycostcenter) - Obtener estado de resultados por centro de costo
* [listApiSummarizedJournal](docs/sdks/api/README.md#listapisummarizedjournal) - Listar libro diario resumido
* [previewApiInflationAdjustment](docs/sdks/api/README.md#previewapiinflationadjustment) - Previsualizar ajuste por inflación
* [createApiInflationAdjustment](docs/sdks/api/README.md#createapiinflationadjustment) - Crear ajuste por inflación
* [listApiAccountingJournalEntries](docs/sdks/api/README.md#listapiaccountingjournalentries) - Listar asientos contables
* [createApiManualJournalEntry](docs/sdks/api/README.md#createapimanualjournalentry) - Crear asiento manual
* [getApiAccountingJournalEntry](docs/sdks/api/README.md#getapiaccountingjournalentry) - Obtener asiento contable
* [updateApiManualJournalEntry](docs/sdks/api/README.md#updateapimanualjournalentry) - Reemplazar asiento manual
* [deleteApiManualJournalEntry](docs/sdks/api/README.md#deleteapimanualjournalentry) - Eliminar asiento manual
* [getApiAccountLedger](docs/sdks/api/README.md#getapiaccountledger) - Obtener mayor de cuenta
* [updateApiProductMetafieldDefinition](docs/sdks/api/README.md#updateapiproductmetafielddefinition) - Actualizar definición de campo personalizado
* [deleteApiProductMetafieldDefinition](docs/sdks/api/README.md#deleteapiproductmetafielddefinition) - Eliminar definición de campo personalizado
* [updateApiProductVariantMetafieldDefinition](docs/sdks/api/README.md#updateapiproductvariantmetafielddefinition) - Actualizar definición de campo personalizado
* [deleteApiProductVariantMetafieldDefinition](docs/sdks/api/README.md#deleteapiproductvariantmetafielddefinition) - Eliminar definición de campo personalizado
* [updateApiCustomerMetafieldDefinition](docs/sdks/api/README.md#updateapicustomermetafielddefinition) - Actualizar definición de campo personalizado
* [deleteApiCustomerMetafieldDefinition](docs/sdks/api/README.md#deleteapicustomermetafielddefinition) - Eliminar definición de campo personalizado
* [updateApiSaleMetafieldDefinition](docs/sdks/api/README.md#updateapisalemetafielddefinition) - Actualizar definición de campo personalizado
* [deleteApiSaleMetafieldDefinition](docs/sdks/api/README.md#deleteapisalemetafielddefinition) - Eliminar definición de campo personalizado
* [listApiChecks](docs/sdks/api/README.md#listapichecks) - List checks
* [getApiCheck](docs/sdks/api/README.md#getapicheck) - Get check
* [updateApiCheck](docs/sdks/api/README.md#updateapicheck) - Correct check
* [depositApiCheck](docs/sdks/api/README.md#depositapicheck) - Deposit check
* [clearApiCheck](docs/sdks/api/README.md#clearapicheck) - Clear check
* [cashApiCheck](docs/sdks/api/README.md#cashapicheck) - Cash check
* [discountApiCheck](docs/sdks/api/README.md#discountapicheck) - Discount check
* [returnApiCheck](docs/sdks/api/README.md#returnapicheck) - Return check
* [voidApiCheck](docs/sdks/api/README.md#voidapicheck) - Void check
* [~~listApiCheckDeposits~~](docs/sdks/api/README.md#listapicheckdeposits) - List check deposits :warning: **Deprecated**
* [~~createApiCheckDeposit~~](docs/sdks/api/README.md#createapicheckdeposit) - Create check deposit :warning: **Deprecated**
* [~~getApiCheckDeposit~~](docs/sdks/api/README.md#getapicheckdeposit) - Get check deposit :warning: **Deprecated**

### [Categories](docs/sdks/categories/README.md)

* [get](docs/sdks/categories/README.md#get) - Listar categorías
* [create](docs/sdks/categories/README.md#create) - Crear categoría
* [getById](docs/sdks/categories/README.md#getbyid) - Obtener categoría
* [updateCategory](docs/sdks/categories/README.md#updatecategory) - Actualizar categoría

### [CustomerPayments](docs/sdks/customerpayments/README.md)

* [listCustomerPayments](docs/sdks/customerpayments/README.md#listcustomerpayments) - Listar cobranzas de clientes
* [createCustomerPayment](docs/sdks/customerpayments/README.md#createcustomerpayment) - Crear cobranza de cliente
* [getCustomerPayment](docs/sdks/customerpayments/README.md#getcustomerpayment) - Obtener cobranza de cliente
* [void](docs/sdks/customerpayments/README.md#void) - Anular cobranza de cliente

### [Customers](docs/sdks/customers/README.md)

* [get](docs/sdks/customers/README.md#get) - Listar clientes
* [create](docs/sdks/customers/README.md#create) - Crear cliente
* [getCustomerById](docs/sdks/customers/README.md#getcustomerbyid) - Obtener cliente por ID
* [updateCustomer](docs/sdks/customers/README.md#updatecustomer) - Actualizar cliente
* [applyTags](docs/sdks/customers/README.md#applytags) - Aplicar etiquetas a clientes

### [Inventory](docs/sdks/inventory/README.md)

* [listInventory](docs/sdks/inventory/README.md#listinventory) - Consultar inventario por depósito
* [listInventoryMovements](docs/sdks/inventory/README.md#listinventorymovements) - Listar movimientos de inventario

### [Orders](docs/sdks/orders/README.md)

* [listOrders](docs/sdks/orders/README.md#listorders) - Listar pedidos
* [createOrder](docs/sdks/orders/README.md#createorder) - Crear pedido
* [getOrderById](docs/sdks/orders/README.md#getorderbyid) - Obtener pedido
* [updateOrderNotes](docs/sdks/orders/README.md#updateordernotes) - Editar pedido
* [deleteArchived](docs/sdks/orders/README.md#deletearchived) - Eliminar pedido archivado
* [cancel](docs/sdks/orders/README.md#cancel) - Cancelar pedido
* [unarchive](docs/sdks/orders/README.md#unarchive) - Desarchivar pedido

### [PaymentMethods](docs/sdks/paymentmethods/README.md)

* [list](docs/sdks/paymentmethods/README.md#list) - Listar métodos de pago
* [create](docs/sdks/paymentmethods/README.md#create) - Crear método de pago
* [get](docs/sdks/paymentmethods/README.md#get) - Obtener método de pago
* [updatePaymentMethod](docs/sdks/paymentmethods/README.md#updatepaymentmethod) - Actualizar método de pago

### [PointsOfSale](docs/sdks/pointsofsale/README.md)

* [listPointsOfSale](docs/sdks/pointsofsale/README.md#listpointsofsale) - Listar puntos de venta

### [PriceLists](docs/sdks/pricelists/README.md)

* [get](docs/sdks/pricelists/README.md#get) - Listar listas de precios
* [createPriceList](docs/sdks/pricelists/README.md#createpricelist) - Crear lista de precios
* [getPriceListById](docs/sdks/pricelists/README.md#getpricelistbyid) - Obtener lista de precios por ID
* [updatePriceList](docs/sdks/pricelists/README.md#updatepricelist) - Actualizar lista de precios

### [ProductBulkAdjustments](docs/sdks/productbulkadjustments/README.md)

* [create](docs/sdks/productbulkadjustments/README.md#create) - Actualizar productos masivamente

### [Products](docs/sdks/products/README.md)

* [list](docs/sdks/products/README.md#list) - Listar productos
* [create](docs/sdks/products/README.md#create) - Crear producto
* [getProductById](docs/sdks/products/README.md#getproductbyid) - Obtener producto por ID
* [update](docs/sdks/products/README.md#update) - Actualizar producto
* [applyProductTags](docs/sdks/products/README.md#applyproducttags) - Aplicar etiquetas a productos

### [PurchaseOrders](docs/sdks/purchaseorders/README.md)

* [listPurchaseOrders](docs/sdks/purchaseorders/README.md#listpurchaseorders) - Listar órdenes de compra
* [createPurchaseOrder](docs/sdks/purchaseorders/README.md#createpurchaseorder) - Crear orden de compra
* [getPurchaseOrderById](docs/sdks/purchaseorders/README.md#getpurchaseorderbyid) - Obtener orden de compra por ID
* [confirm](docs/sdks/purchaseorders/README.md#confirm) - Confirmar orden de compra
* [close](docs/sdks/purchaseorders/README.md#close) - Cerrar orden de compra
* [reopen](docs/sdks/purchaseorders/README.md#reopen) - Reabrir orden de compra

#### [PurchaseOrders.Receipts](docs/sdks/receipts/README.md)

* [receive](docs/sdks/receipts/README.md#receive) - Recibir orden de compra

### [Purchases](docs/sdks/purchases/README.md)

* [listPurchases](docs/sdks/purchases/README.md#listpurchases) - Listar compras
* [createPurchase](docs/sdks/purchases/README.md#createpurchase) - Crear compra
* [getPurchaseById](docs/sdks/purchases/README.md#getpurchasebyid) - Obtener compra por ID
* [applyPurchaseTags](docs/sdks/purchases/README.md#applypurchasetags) - Aplicar etiquetas a compras

### [Reports](docs/sdks/reports/README.md)

* [query](docs/sdks/reports/README.md#query) - Consultar reporte

### [Sales](docs/sdks/sales/README.md)

* [list](docs/sdks/sales/README.md#list) - Listar ventas
* [create](docs/sdks/sales/README.md#create) - Crear venta
* [getSaleById](docs/sdks/sales/README.md#getsalebyid) - Obtener venta por ID
* [patchMetadata](docs/sdks/sales/README.md#patchmetadata) - Actualizar metadatos de venta

### [SaleTags](docs/sdks/saletags/README.md)

* [apply](docs/sdks/saletags/README.md#apply) - Aplicar etiquetas a ventas

### [StockMovements](docs/sdks/stockmovements/README.md)

* [createStockMovement](docs/sdks/stockmovements/README.md#createstockmovement) - Crear movimiento de stock

### [StockTransfers](docs/sdks/stocktransfers/README.md)

* [listStockTransfers](docs/sdks/stocktransfers/README.md#liststocktransfers) - Listar transferencias de stock
* [createStockTransfer](docs/sdks/stocktransfers/README.md#createstocktransfer) - Crear transferencia de stock
* [getStockTransferById](docs/sdks/stocktransfers/README.md#getstocktransferbyid) - Obtener transferencia por ID

### [SupplierPayments](docs/sdks/supplierpayments/README.md)

* [listSupplierPayments](docs/sdks/supplierpayments/README.md#listsupplierpayments) - Listar pagos a proveedores
* [createSupplierPayment](docs/sdks/supplierpayments/README.md#createsupplierpayment) - Crear pago a proveedor
* [getSupplierPayment](docs/sdks/supplierpayments/README.md#getsupplierpayment) - Obtener pago a proveedor
* [voidSupplierPayment](docs/sdks/supplierpayments/README.md#voidsupplierpayment) - Anular pago a proveedor

### [Suppliers](docs/sdks/suppliers/README.md)

* [list](docs/sdks/suppliers/README.md#list) - Listar proveedores
* [createSupplier](docs/sdks/suppliers/README.md#createsupplier) - Crear proveedor
* [getSupplier](docs/sdks/suppliers/README.md#getsupplier) - Obtener proveedor
* [updateSupplier](docs/sdks/suppliers/README.md#updatesupplier) - Actualizar proveedor
* [applySupplierTags](docs/sdks/suppliers/README.md#applysuppliertags) - Aplicar etiquetas a proveedores

### [Tags](docs/sdks/tags/README.md)

* [listTags](docs/sdks/tags/README.md#listtags) - Listar etiquetas
* [createTag](docs/sdks/tags/README.md#createtag) - Crear etiqueta
* [updateTag](docs/sdks/tags/README.md#updatetag) - Actualizar etiqueta

### [Warehouses](docs/sdks/warehouses/README.md)

* [list](docs/sdks/warehouses/README.md#list) - Listar depósitos
* [create](docs/sdks/warehouses/README.md#create) - Crear depósito
* [getWarehouseById](docs/sdks/warehouses/README.md#getwarehousebyid) - Obtener depósito por ID
* [updateWarehouse](docs/sdks/warehouses/README.md#updatewarehouse) - Actualizar depósito

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Standalone functions [standalone-funcs] -->
## Standalone functions

All the methods listed above are available as standalone functions. These
functions are ideal for use in applications running in the browser, serverless
runtimes or other environments where application bundle size is a primary
concern. When using a bundler to build your application, all unused
functionality will be either excluded from the final bundle or tree-shaken away.

To read more about standalone functions, check [FUNCTIONS.md](./FUNCTIONS.md).

<details>

<summary>Available standalone functions</summary>

- [`apiAcceptAPICashPlanSuggestions`](docs/sdks/api/README.md#acceptapicashplansuggestions) - Accept cash plan suggestions
- [`apiApplyAPICreditNote`](docs/sdks/api/README.md#applyapicreditnote) - Aplicar una nota de crédito emitida
- [`apiApplyAPIUsdTreasuryRevaluation`](docs/sdks/api/README.md#applyapiusdtreasuryrevaluation) - Apply USD Treasury revaluation
- [`apiArchiveAPICashPlanScenario`](docs/sdks/api/README.md#archiveapicashplanscenario) - Archive cash plan scenario
- [`apiArchiveAPIOrder`](docs/sdks/api/README.md#archiveapiorder) - Archivar pedido
- [`apiAssignAPIPendingInventoryLot`](docs/sdks/api/README.md#assignapipendinginventorylot) - Assign pending number
- [`apiBulkSaveAPIProducts`](docs/sdks/api/README.md#bulksaveapiproducts) - Guardar productos en lote
- [`apiCancelAPIOrderPreparation`](docs/sdks/api/README.md#cancelapiorderpreparation) - Cancelar preparación
- [`apiCashAPICheck`](docs/sdks/api/README.md#cashapicheck) - Cash check
- [`apiClearAPICheck`](docs/sdks/api/README.md#clearapicheck) - Clear check
- [`apiCompleteAPIInventoryCount`](docs/sdks/api/README.md#completeapiinventorycount) - Complete inventory count
- [`apiConfirmAPIStatementSuggestions`](docs/sdks/api/README.md#confirmapistatementsuggestions) - Confirm statement suggestions
- [`apiConvertAPICashPlanItemToFixed`](docs/sdks/api/README.md#convertapicashplanitemtofixed) - Convert cash plan item to fixed
- [`apiCreateAPIAccountingAccount`](docs/sdks/api/README.md#createapiaccountingaccount) - Crear cuenta contable
- [`apiCreateAPIBankAccount`](docs/sdks/api/README.md#createapibankaccount) - Crear una cuenta bancaria
- [`apiCreateAPICashPlanItem`](docs/sdks/api/README.md#createapicashplanitem) - Create cash plan item
- [`apiCreateAPICashPlanScenario`](docs/sdks/api/README.md#createapicashplanscenario) - Create cash plan scenario
- [`apiCreateAPICustomerLocation`](docs/sdks/api/README.md#createapicustomerlocation) - Crear sucursal del cliente
- [`apiCreateAPICustomerMerge`](docs/sdks/api/README.md#createapicustomermerge) - Combinar clientes
- [`apiCreateAPICustomerMetafieldDefinition`](docs/sdks/api/README.md#createapicustomermetafielddefinition) - Crear definición de campo personalizado
- [`apiCreateAPIDeliveryNote`](docs/sdks/api/README.md#createapideliverynote) - Crear remito
- [`apiCreateAPIDiscount`](docs/sdks/api/README.md#createapidiscount) - Create discount
- [`apiCreateAPIFundsTransfer`](docs/sdks/api/README.md#createapifundstransfer) - Crear una transferencia de fondos
- [`apiCreateAPIInflationAdjustment`](docs/sdks/api/README.md#createapiinflationadjustment) - Crear ajuste por inflación
- [`apiCreateAPIInventoryAssembly`](docs/sdks/api/README.md#createapiinventoryassembly) - Assemble or disassemble stock
- [`apiCreateAPIInventoryCount`](docs/sdks/api/README.md#createapiinventorycount) - Create inventory count
- [`apiCreateAPIManualJournalEntry`](docs/sdks/api/README.md#createapimanualjournalentry) - Crear asiento manual
- [`apiCreateAPIOrderInvoice`](docs/sdks/api/README.md#createapiorderinvoice) - Facturar pedido
- [`apiCreateAPIOrderPreparation`](docs/sdks/api/README.md#createapiorderpreparation) - Marcar líneas como preparadas
- [`apiCreateAPIProcessorCorrection`](docs/sdks/api/README.md#createapiprocessorcorrection) - Create processor correction
- [`apiCreateAPIProductMetafieldDefinition`](docs/sdks/api/README.md#createapiproductmetafielddefinition) - Crear definición de campo personalizado
- [`apiCreateAPIProductVariantMetafieldDefinition`](docs/sdks/api/README.md#createapiproductvariantmetafielddefinition) - Crear definición de campo personalizado
- [`apiCreateAPIQuote`](docs/sdks/api/README.md#createapiquote) - Crear presupuesto
- [`apiCreateAPIReconciliationRule`](docs/sdks/api/README.md#createapireconciliationrule) - Create reconciliation rule
- [`apiCreateAPISaleMetafieldDefinition`](docs/sdks/api/README.md#createapisalemetafielddefinition) - Crear definición de campo personalizado
- [`apiCreateAPISettlement`](docs/sdks/api/README.md#createapisettlement) - Create settlement
- [`apiCreateAPIStandaloneCreditNote`](docs/sdks/api/README.md#createapistandalonecreditnote) - Crear nota de crédito independiente
- [`apiCreateAPIStatement`](docs/sdks/api/README.md#createapistatement) - Import statement
- [`apiCreateAPITreasuryMovement`](docs/sdks/api/README.md#createapitreasurymovement) - create manual Treasury movement
- [`apiCreateAPIWebhookEndpoint`](docs/sdks/api/README.md#createapiwebhookendpoint) - Crear endpoint de webhook
- [`apiDeactivateAPIAccountingAccount`](docs/sdks/api/README.md#deactivateapiaccountingaccount) - Desactivar cuenta contable
- [`apiDeleteAPICashExpectedDate`](docs/sdks/api/README.md#deleteapicashexpecteddate) - Delete cash expected date
- [`apiDeleteAPICashPlanItem`](docs/sdks/api/README.md#deleteapicashplanitem) - Delete cash plan item
- [`apiDeleteAPICashPlanItemException`](docs/sdks/api/README.md#deleteapicashplanitemexception) - Delete cash plan item exception
- [`apiDeleteAPICustomerMetafieldDefinition`](docs/sdks/api/README.md#deleteapicustomermetafielddefinition) - Eliminar definición de campo personalizado
- [`apiDeleteAPIDiscount`](docs/sdks/api/README.md#deleteapidiscount) - Delete discount
- [`apiDeleteAPIDraftPurchaseOrder`](docs/sdks/api/README.md#deleteapidraftpurchaseorder) - Eliminar orden de compra en borrador
- [`apiDeleteAPIManualJournalEntry`](docs/sdks/api/README.md#deleteapimanualjournalentry) - Eliminar asiento manual
- [`apiDeleteAPIPriceList`](docs/sdks/api/README.md#deleteapipricelist) - Eliminar lista de precios
- [`apiDeleteAPIProduct`](docs/sdks/api/README.md#deleteapiproduct) - Eliminar o archivar producto
- [`apiDeleteAPIProductMetafieldDefinition`](docs/sdks/api/README.md#deleteapiproductmetafielddefinition) - Eliminar definición de campo personalizado
- [`apiDeleteAPIProductVariantMetafieldDefinition`](docs/sdks/api/README.md#deleteapiproductvariantmetafielddefinition) - Eliminar definición de campo personalizado
- [`apiDeleteAPIPurchase`](docs/sdks/api/README.md#deleteapipurchase) - Eliminar compra
- [`apiDeleteAPIReconciliationRule`](docs/sdks/api/README.md#deleteapireconciliationrule) - Delete reconciliation rule
- [`apiDeleteAPISaleMetafieldDefinition`](docs/sdks/api/README.md#deleteapisalemetafielddefinition) - Eliminar definición de campo personalizado
- [`apiDeleteAPITreasuryMovement`](docs/sdks/api/README.md#deleteapitreasurymovement) - delete manual Treasury movement
- [`apiDepositAPICheck`](docs/sdks/api/README.md#depositapicheck) - Deposit check
- [`apiDisableAPIWebhookEndpoint`](docs/sdks/api/README.md#disableapiwebhookendpoint) - Deshabilitar endpoint de webhook
- [`apiDiscountAPICheck`](docs/sdks/api/README.md#discountapicheck) - Discount check
- [`apiDismissAPICashPlanSuggestions`](docs/sdks/api/README.md#dismissapicashplansuggestions) - Dismiss cash plan suggestions
- [`apiDownloadAPIPurchaseDocument`](docs/sdks/api/README.md#downloadapipurchasedocument) - Descargar documento de compra
- [`apiDownloadAPISaleDocument`](docs/sdks/api/README.md#downloadapisaledocument) - Descargar comprobante de venta
- [`apiDownloadAPISupplierPaymentWithholdingCertificate`](docs/sdks/api/README.md#downloadapisupplierpaymentwithholdingcertificate) - Descargar certificado de retención de un pago a proveedor
- [`apiGetAPIAccountingAccount`](docs/sdks/api/README.md#getapiaccountingaccount) - Obtener cuenta contable
- [`apiGetAPIAccountingJournalEntry`](docs/sdks/api/README.md#getapiaccountingjournalentry) - Obtener asiento contable
- [`apiGetAPIAccountLedger`](docs/sdks/api/README.md#getapiaccountledger) - Obtener mayor de cuenta
- [`apiGetAPIAccountLedgers`](docs/sdks/api/README.md#getapiaccountledgers) - Listar movimientos de varias cuentas
- [`apiGetAPIAccountsPayable`](docs/sdks/api/README.md#getapiaccountspayable) - Obtener cuentas a pagar
- [`apiGetAPIAccountsReceivable`](docs/sdks/api/README.md#getapiaccountsreceivable) - Obtener cuentas a cobrar
- [`apiGetAPIBalanceSheet`](docs/sdks/api/README.md#getapibalancesheet) - Obtener balance general
- [`apiGetAPIBankAccount`](docs/sdks/api/README.md#getapibankaccount) - Obtener una cuenta bancaria
- [`apiGetAPICashFlow`](docs/sdks/api/README.md#getapicashflow) - Obtener flujo de efectivo
- [`apiGetAPICashPlanItem`](docs/sdks/api/README.md#getapicashplanitem) - Get cash plan item
- [`apiGetAPICashProjection`](docs/sdks/api/README.md#getapicashprojection) - Get cash projection
- [`apiGetAPICheck`](docs/sdks/api/README.md#getapicheck) - Get check
- [`apiGetAPIComparativeIncomeStatement`](docs/sdks/api/README.md#getapicomparativeincomestatement) - Obtener estado de resultados comparativo
- [`apiGetAPIContactStatement`](docs/sdks/api/README.md#getapicontactstatement) - Obtener cuenta corriente de un contacto
- [`apiGetAPICurrentMember`](docs/sdks/api/README.md#getapicurrentmember) - Obtener el miembro autenticado
- [`apiGetAPICustomerLocation`](docs/sdks/api/README.md#getapicustomerlocation) - Obtener sucursal del cliente
- [`apiGetAPIDeliveryNoteById`](docs/sdks/api/README.md#getapideliverynotebyid) - Obtener remito por ID
- [`apiGetAPIDiscount`](docs/sdks/api/README.md#getapidiscount) - Get discount
- [`apiGetAPIDueDateForecast`](docs/sdks/api/README.md#getapiduedateforecast) - Obtener pronóstico de vencimientos
- [`apiGetAPIFundsTransfer`](docs/sdks/api/README.md#getapifundstransfer) - Obtener una transferencia de fondos
- [`apiGetAPIIncomeStatement`](docs/sdks/api/README.md#getapiincomestatement) - Obtener estado de resultados
- [`apiGetAPIIncomeStatementByCostCenter`](docs/sdks/api/README.md#getapiincomestatementbycostcenter) - Obtener estado de resultados por centro de costo
- [`apiGetAPIIncomeStatementByPeriod`](docs/sdks/api/README.md#getapiincomestatementbyperiod) - Obtener estado de resultados por período
- [`apiGetAPIInventoryCount`](docs/sdks/api/README.md#getapiinventorycount) - Get count and warning fingerprint
- [`apiGetAPIInventoryLot`](docs/sdks/api/README.md#getapiinventorylot) - Get lot balances and movements
- [`apiGetAPIOrganization`](docs/sdks/api/README.md#getapiorganization) - Obtener la organización autenticada
- [`apiGetAPIPriceListPrice`](docs/sdks/api/README.md#getapipricelistprice) - Obtener un precio resuelto de una lista
- [`apiGetAPIQuoteById`](docs/sdks/api/README.md#getapiquotebyid) - Obtener presupuesto por ID
- [`apiGetAPIReportCatalog`](docs/sdks/api/README.md#getapireportcatalog) - Consultar catálogo de reportes
- [`apiGetAPISettlement`](docs/sdks/api/README.md#getapisettlement) - Get settlement
- [`apiGetAPIStatement`](docs/sdks/api/README.md#getapistatement) - Get statement
- [`apiGetAPITreasuryMovement`](docs/sdks/api/README.md#getapitreasurymovement) - get manual Treasury movement
- [`apiGetAPITrialBalance`](docs/sdks/api/README.md#getapitrialbalance) - Obtener sumas y saldos
- [`apiGetAPIWebhookEndpoint`](docs/sdks/api/README.md#getapiwebhookendpoint) - Obtener endpoint de webhook
- [`apiInvoiceAPISale`](docs/sdks/api/README.md#invoiceapisale) - Facturar una venta existente
- [`apiIssueAPIDeliveryNote`](docs/sdks/api/README.md#issueapideliverynote) - Emitir remito
- [`apiListAPIAccountingAccounts`](docs/sdks/api/README.md#listapiaccountingaccounts) - Listar cuentas contables
- [`apiListAPIAccountingJournalEntries`](docs/sdks/api/README.md#listapiaccountingjournalentries) - Listar asientos contables
- [`apiListAPIBankAccounts`](docs/sdks/api/README.md#listapibankaccounts) - Listar cuentas bancarias
- [`apiListAPICashExpectedDates`](docs/sdks/api/README.md#listapicashexpecteddates) - List cash expected dates
- [`apiListAPICashPlanItems`](docs/sdks/api/README.md#listapicashplanitems) - List cash plan items
- [`apiListAPICashPlanScenarios`](docs/sdks/api/README.md#listapicashplanscenarios) - List cash plan scenarios
- [`apiListAPICashPlanSuggestions`](docs/sdks/api/README.md#listapicashplansuggestions) - List cash plan suggestions
- [`apiListAPICashProjectionItems`](docs/sdks/api/README.md#listapicashprojectionitems) - List cash projection items
- [`apiListAPICashSources`](docs/sdks/api/README.md#listapicashsources) - Listar cajas para efectivo
- [`apiListAPIChecks`](docs/sdks/api/README.md#listapichecks) - List checks
- [`apiListAPICostCenterDimensions`](docs/sdks/api/README.md#listapicostcenterdimensions) - Listar dimensiones de centros de costo
- [`apiListAPICostCenters`](docs/sdks/api/README.md#listapicostcenters) - Listar centros de costo
- [`apiListAPICustomerLocations`](docs/sdks/api/README.md#listapicustomerlocations) - Listar sucursales del cliente
- [`apiListAPICustomerMetafieldDefinitions`](docs/sdks/api/README.md#listapicustomermetafielddefinitions) - Listar definiciones de campos personalizados de clientes
- [`apiListAPIDeliveryNotes`](docs/sdks/api/README.md#listapideliverynotes) - Listar remitos
- [`apiListAPIDiscounts`](docs/sdks/api/README.md#listapidiscounts) - List discounts
- [`apiListAPIDueDateForecastItems`](docs/sdks/api/README.md#listapiduedateforecastitems) - Listar el detalle de una celda de vencimientos
- [`apiListAPIFundsTransfers`](docs/sdks/api/README.md#listapifundstransfers) - Listar transferencias de fondos
- [`apiListAPIInventoryLots`](docs/sdks/api/README.md#listapiinventorylots) - List inventory lots
- [`apiListAPIMembers`](docs/sdks/api/README.md#listapimembers) - Listar miembros de la organización
- [`apiListAPIPendingInventoryLots`](docs/sdks/api/README.md#listapipendinginventorylots) - List pending numbers
- [`apiListAPIPriceListPrices`](docs/sdks/api/README.md#listapipricelistprices) - Listar precios resueltos de una lista
- [`apiListAPIProductMetafieldDefinitions`](docs/sdks/api/README.md#listapiproductmetafielddefinitions) - Listar definiciones de campos personalizados de productos
- [`apiListAPIProductVariantMetafieldDefinitions`](docs/sdks/api/README.md#listapiproductvariantmetafielddefinitions) - Listar definiciones de campos personalizados de variantes
- [`apiListAPIQuotes`](docs/sdks/api/README.md#listapiquotes) - Listar presupuestos
- [`apiListAPIReconciliationRules`](docs/sdks/api/README.md#listapireconciliationrules) - List reconciliation rules
- [`apiListAPIReferenceCandidates`](docs/sdks/api/README.md#listapireferencecandidates) - Listar candidatos de referencia
- [`apiListAPISaleMetafieldDefinitions`](docs/sdks/api/README.md#listapisalemetafielddefinitions) - Listar definiciones de campos personalizados de ventas
- [`apiListAPISettlementPendingItems`](docs/sdks/api/README.md#listapisettlementpendingitems) - List pending processor items
- [`apiListAPISettlements`](docs/sdks/api/README.md#listapisettlements) - List settlements
- [`apiListAPIStatementLines`](docs/sdks/api/README.md#listapistatementlines) - List statement lines
- [`apiListAPIStatementPeriods`](docs/sdks/api/README.md#listapistatementperiods) - List statement periods
- [`apiListAPISummarizedJournal`](docs/sdks/api/README.md#listapisummarizedjournal) - Listar libro diario resumido
- [`apiListAPITaxRates`](docs/sdks/api/README.md#listapitaxrates) - Listar alícuotas impositivas
- [`apiListAPITreasuryBalances`](docs/sdks/api/README.md#listapitreasurybalances) - Listar saldos de tesorería
- [`apiListAPITreasuryMovements`](docs/sdks/api/README.md#listapitreasurymovements) - Listar movimientos de tesorería
- [`apiListAPIVoucherTypes`](docs/sdks/api/README.md#listapivouchertypes) - Listar tipos de comprobante válidos
- [`apiListAPIWebhookEndpoints`](docs/sdks/api/README.md#listapiwebhookendpoints) - Listar endpoints de webhook
- [`apiListAPIWebhookEventTypes`](docs/sdks/api/README.md#listapiwebhookeventtypes) - Listar tipos de evento de webhook
- [`apiPatchAPIProductMetafields`](docs/sdks/api/README.md#patchapiproductmetafields) - Actualizar campos personalizados de un producto
- [`apiPauseAPIDiscount`](docs/sdks/api/README.md#pauseapidiscount) - Pause discount
- [`apiPauseAPIWebhookEndpoint`](docs/sdks/api/README.md#pauseapiwebhookendpoint) - Pausar endpoint de webhook
- [`apiPreviewAPIInflationAdjustment`](docs/sdks/api/README.md#previewapiinflationadjustment) - Previsualizar ajuste por inflación
- [`apiPreviewAPISupplierPaymentGanancias`](docs/sdks/api/README.md#previewapisupplierpaymentganancias) - Calcular retención de Ganancias sin registrar un pago
- [`apiPreviewAPIUsdTreasuryRevaluation`](docs/sdks/api/README.md#previewapiusdtreasuryrevaluation) - Preview USD Treasury revaluation
- [`apiQueryAPIReferenceCandidates`](docs/sdks/api/README.md#queryapireferencecandidates) - Consultar candidatos de referencia en lote
- [`apiReopenAPIInventoryCount`](docs/sdks/api/README.md#reopenapiinventorycount) - Reopen inventory count for recount
- [`apiResolveAPIStatementLine`](docs/sdks/api/README.md#resolveapistatementline) - Resolve statement line
- [`apiResumeAPIDiscount`](docs/sdks/api/README.md#resumeapidiscount) - Resume discount
- [`apiResumeAPIWebhookEndpoint`](docs/sdks/api/README.md#resumeapiwebhookendpoint) - Reanudar endpoint de webhook
- [`apiReturnAPICheck`](docs/sdks/api/README.md#returnapicheck) - Return check
- [`apiReviewAPIInventoryCount`](docs/sdks/api/README.md#reviewapiinventorycount) - Start inventory count review
- [`apiRotateSecretAPIWebhookEndpoint`](docs/sdks/api/README.md#rotatesecretapiwebhookendpoint) - Rotar secreto de webhook
- [`apiSaveAPICashExpectedDate`](docs/sdks/api/README.md#saveapicashexpecteddate) - Save cash expected date
- [`apiSaveAPICashPlanItemException`](docs/sdks/api/README.md#saveapicashplanitemexception) - Save cash plan item exception
- [`apiSaveAPICostCenters`](docs/sdks/api/README.md#saveapicostcenters) - Guardar una dimensión y sus centros de costo
- [`apiSaveAPIInventoryCountLines`](docs/sdks/api/README.md#saveapiinventorycountlines) - Save counted numbers and quantities
- [`apiSaveAPIPriceListPrices`](docs/sdks/api/README.md#saveapipricelistprices) - Guardar precios de productos en una lista
- [`apiSaveAPIProductVariants`](docs/sdks/api/README.md#saveapiproductvariants) - Guardar las variantes de un producto
- [`apiSendAPISale`](docs/sdks/api/README.md#sendapisale) - Solicitar el envío del comprobante
- [`apiSplitAPICashPlanItem`](docs/sdks/api/README.md#splitapicashplanitem) - Split cash plan item
- [`apiTestAPIWebhookEndpoint`](docs/sdks/api/README.md#testapiwebhookendpoint) - Probar endpoint de webhook
- [`apiUpdateAPIAccountingAccount`](docs/sdks/api/README.md#updateapiaccountingaccount) - Actualizar cuenta contable
- [`apiUpdateAPIBankAccount`](docs/sdks/api/README.md#updateapibankaccount) - Actualizar una cuenta bancaria
- [`apiUpdateAPICashPlanItem`](docs/sdks/api/README.md#updateapicashplanitem) - Update cash plan item
- [`apiUpdateAPICashPlanScenario`](docs/sdks/api/README.md#updateapicashplanscenario) - Update cash plan scenario
- [`apiUpdateAPICashProjectionSettings`](docs/sdks/api/README.md#updateapicashprojectionsettings) - Update cash projection settings
- [`apiUpdateAPICheck`](docs/sdks/api/README.md#updateapicheck) - Correct check
- [`apiUpdateAPICustomerLocation`](docs/sdks/api/README.md#updateapicustomerlocation) - Actualizar sucursal del cliente
- [`apiUpdateAPICustomerMetafieldDefinition`](docs/sdks/api/README.md#updateapicustomermetafielddefinition) - Actualizar definición de campo personalizado
- [`apiUpdateAPIDiscount`](docs/sdks/api/README.md#updateapidiscount) - Update discount
- [`apiUpdateAPIManualJournalEntry`](docs/sdks/api/README.md#updateapimanualjournalentry) - Reemplazar asiento manual
- [`apiUpdateAPIOrderPreparation`](docs/sdks/api/README.md#updateapiorderpreparation) - Actualizar preparación pendiente
- [`apiUpdateAPIProductMetafieldDefinition`](docs/sdks/api/README.md#updateapiproductmetafielddefinition) - Actualizar definición de campo personalizado
- [`apiUpdateAPIProductVariantMetafieldDefinition`](docs/sdks/api/README.md#updateapiproductvariantmetafielddefinition) - Actualizar definición de campo personalizado
- [`apiUpdateAPIPurchase`](docs/sdks/api/README.md#updateapipurchase) - Actualizar compra
- [`apiUpdateAPIPurchaseOrder`](docs/sdks/api/README.md#updateapipurchaseorder) - Actualizar orden de compra
- [`apiUpdateAPIQuote`](docs/sdks/api/README.md#updateapiquote) - Reemplazar presupuesto en borrador
- [`apiUpdateAPIReconciliationRule`](docs/sdks/api/README.md#updateapireconciliationrule) - Update reconciliation rule
- [`apiUpdateAPISaleMetafieldDefinition`](docs/sdks/api/README.md#updateapisalemetafielddefinition) - Actualizar definición de campo personalizado
- [`apiUpdateAPISupplierPayment`](docs/sdks/api/README.md#updateapisupplierpayment) - Actualizar pago a proveedor
- [`apiUpdateAPITreasuryMovement`](docs/sdks/api/README.md#updateapitreasurymovement) - update manual Treasury movement
- [`apiUpdateAPIWebhookEndpoint`](docs/sdks/api/README.md#updateapiwebhookendpoint) - Actualizar endpoint de webhook
- [`apiUploadAPICustomerPaymentAttachment`](docs/sdks/api/README.md#uploadapicustomerpaymentattachment) - Reservar o completar la carga de un archivo adjunto
- [`apiUploadAPIPurchaseAttachment`](docs/sdks/api/README.md#uploadapipurchaseattachment) - Reservar o completar la carga de un archivo adjunto
- [`apiUploadAPISupplierPaymentAttachment`](docs/sdks/api/README.md#uploadapisupplierpaymentattachment) - Reservar o completar la carga de un archivo adjunto
- [`apiVoidAPICheck`](docs/sdks/api/README.md#voidapicheck) - Void check
- [`apiVoidAPIDeliveryNote`](docs/sdks/api/README.md#voidapideliverynote) - Anular remito
- [`apiVoidAPIFundsTransfer`](docs/sdks/api/README.md#voidapifundstransfer) - Anular una transferencia de fondos
- [`apiVoidAPISettlement`](docs/sdks/api/README.md#voidapisettlement) - Void settlement
- [`categoriesCreate`](docs/sdks/categories/README.md#create) - Crear categoría
- [`categoriesGet`](docs/sdks/categories/README.md#get) - Listar categorías
- [`categoriesGetById`](docs/sdks/categories/README.md#getbyid) - Obtener categoría
- [`categoriesUpdateCategory`](docs/sdks/categories/README.md#updatecategory) - Actualizar categoría
- [`customerPaymentsCreateCustomerPayment`](docs/sdks/customerpayments/README.md#createcustomerpayment) - Crear cobranza de cliente
- [`customerPaymentsGetCustomerPayment`](docs/sdks/customerpayments/README.md#getcustomerpayment) - Obtener cobranza de cliente
- [`customerPaymentsListCustomerPayments`](docs/sdks/customerpayments/README.md#listcustomerpayments) - Listar cobranzas de clientes
- [`customerPaymentsVoid`](docs/sdks/customerpayments/README.md#void) - Anular cobranza de cliente
- [`customersApplyTags`](docs/sdks/customers/README.md#applytags) - Aplicar etiquetas a clientes
- [`customersCreate`](docs/sdks/customers/README.md#create) - Crear cliente
- [`customersGet`](docs/sdks/customers/README.md#get) - Listar clientes
- [`customersGetCustomerById`](docs/sdks/customers/README.md#getcustomerbyid) - Obtener cliente por ID
- [`customersUpdateCustomer`](docs/sdks/customers/README.md#updatecustomer) - Actualizar cliente
- [`inventoryListInventory`](docs/sdks/inventory/README.md#listinventory) - Consultar inventario por depósito
- [`inventoryListInventoryMovements`](docs/sdks/inventory/README.md#listinventorymovements) - Listar movimientos de inventario
- [`ordersCancel`](docs/sdks/orders/README.md#cancel) - Cancelar pedido
- [`ordersCreateOrder`](docs/sdks/orders/README.md#createorder) - Crear pedido
- [`ordersDeleteArchived`](docs/sdks/orders/README.md#deletearchived) - Eliminar pedido archivado
- [`ordersGetOrderById`](docs/sdks/orders/README.md#getorderbyid) - Obtener pedido
- [`ordersListOrders`](docs/sdks/orders/README.md#listorders) - Listar pedidos
- [`ordersUnarchive`](docs/sdks/orders/README.md#unarchive) - Desarchivar pedido
- [`ordersUpdateOrderNotes`](docs/sdks/orders/README.md#updateordernotes) - Editar pedido
- [`paymentMethodsCreate`](docs/sdks/paymentmethods/README.md#create) - Crear método de pago
- [`paymentMethodsGet`](docs/sdks/paymentmethods/README.md#get) - Obtener método de pago
- [`paymentMethodsList`](docs/sdks/paymentmethods/README.md#list) - Listar métodos de pago
- [`paymentMethodsUpdatePaymentMethod`](docs/sdks/paymentmethods/README.md#updatepaymentmethod) - Actualizar método de pago
- [`pointsOfSaleListPointsOfSale`](docs/sdks/pointsofsale/README.md#listpointsofsale) - Listar puntos de venta
- [`priceListsCreatePriceList`](docs/sdks/pricelists/README.md#createpricelist) - Crear lista de precios
- [`priceListsGet`](docs/sdks/pricelists/README.md#get) - Listar listas de precios
- [`priceListsGetPriceListById`](docs/sdks/pricelists/README.md#getpricelistbyid) - Obtener lista de precios por ID
- [`priceListsUpdatePriceList`](docs/sdks/pricelists/README.md#updatepricelist) - Actualizar lista de precios
- [`productBulkAdjustmentsCreate`](docs/sdks/productbulkadjustments/README.md#create) - Actualizar productos masivamente
- [`productsApplyProductTags`](docs/sdks/products/README.md#applyproducttags) - Aplicar etiquetas a productos
- [`productsCreate`](docs/sdks/products/README.md#create) - Crear producto
- [`productsGetProductById`](docs/sdks/products/README.md#getproductbyid) - Obtener producto por ID
- [`productsList`](docs/sdks/products/README.md#list) - Listar productos
- [`productsUpdate`](docs/sdks/products/README.md#update) - Actualizar producto
- [`purchaseOrdersClose`](docs/sdks/purchaseorders/README.md#close) - Cerrar orden de compra
- [`purchaseOrdersConfirm`](docs/sdks/purchaseorders/README.md#confirm) - Confirmar orden de compra
- [`purchaseOrdersCreatePurchaseOrder`](docs/sdks/purchaseorders/README.md#createpurchaseorder) - Crear orden de compra
- [`purchaseOrdersGetPurchaseOrderById`](docs/sdks/purchaseorders/README.md#getpurchaseorderbyid) - Obtener orden de compra por ID
- [`purchaseOrdersListPurchaseOrders`](docs/sdks/purchaseorders/README.md#listpurchaseorders) - Listar órdenes de compra
- [`purchaseOrdersReceiptsReceive`](docs/sdks/receipts/README.md#receive) - Recibir orden de compra
- [`purchaseOrdersReopen`](docs/sdks/purchaseorders/README.md#reopen) - Reabrir orden de compra
- [`purchasesApplyPurchaseTags`](docs/sdks/purchases/README.md#applypurchasetags) - Aplicar etiquetas a compras
- [`purchasesCreatePurchase`](docs/sdks/purchases/README.md#createpurchase) - Crear compra
- [`purchasesGetPurchaseById`](docs/sdks/purchases/README.md#getpurchasebyid) - Obtener compra por ID
- [`purchasesListPurchases`](docs/sdks/purchases/README.md#listpurchases) - Listar compras
- [`reportsQuery`](docs/sdks/reports/README.md#query) - Consultar reporte
- [`salesCreate`](docs/sdks/sales/README.md#create) - Crear venta
- [`salesGetSaleById`](docs/sdks/sales/README.md#getsalebyid) - Obtener venta por ID
- [`salesList`](docs/sdks/sales/README.md#list) - Listar ventas
- [`salesPatchMetadata`](docs/sdks/sales/README.md#patchmetadata) - Actualizar metadatos de venta
- [`saleTagsApply`](docs/sdks/saletags/README.md#apply) - Aplicar etiquetas a ventas
- [`stockMovementsCreateStockMovement`](docs/sdks/stockmovements/README.md#createstockmovement) - Crear movimiento de stock
- [`stockTransfersCreateStockTransfer`](docs/sdks/stocktransfers/README.md#createstocktransfer) - Crear transferencia de stock
- [`stockTransfersGetStockTransferById`](docs/sdks/stocktransfers/README.md#getstocktransferbyid) - Obtener transferencia por ID
- [`stockTransfersListStockTransfers`](docs/sdks/stocktransfers/README.md#liststocktransfers) - Listar transferencias de stock
- [`supplierPaymentsCreateSupplierPayment`](docs/sdks/supplierpayments/README.md#createsupplierpayment) - Crear pago a proveedor
- [`supplierPaymentsGetSupplierPayment`](docs/sdks/supplierpayments/README.md#getsupplierpayment) - Obtener pago a proveedor
- [`supplierPaymentsListSupplierPayments`](docs/sdks/supplierpayments/README.md#listsupplierpayments) - Listar pagos a proveedores
- [`supplierPaymentsVoidSupplierPayment`](docs/sdks/supplierpayments/README.md#voidsupplierpayment) - Anular pago a proveedor
- [`suppliersApplySupplierTags`](docs/sdks/suppliers/README.md#applysuppliertags) - Aplicar etiquetas a proveedores
- [`suppliersCreateSupplier`](docs/sdks/suppliers/README.md#createsupplier) - Crear proveedor
- [`suppliersGetSupplier`](docs/sdks/suppliers/README.md#getsupplier) - Obtener proveedor
- [`suppliersList`](docs/sdks/suppliers/README.md#list) - Listar proveedores
- [`suppliersUpdateSupplier`](docs/sdks/suppliers/README.md#updatesupplier) - Actualizar proveedor
- [`tagsCreateTag`](docs/sdks/tags/README.md#createtag) - Crear etiqueta
- [`tagsListTags`](docs/sdks/tags/README.md#listtags) - Listar etiquetas
- [`tagsUpdateTag`](docs/sdks/tags/README.md#updatetag) - Actualizar etiqueta
- [`warehousesCreate`](docs/sdks/warehouses/README.md#create) - Crear depósito
- [`warehousesGetWarehouseById`](docs/sdks/warehouses/README.md#getwarehousebyid) - Obtener depósito por ID
- [`warehousesList`](docs/sdks/warehouses/README.md#list) - Listar depósitos
- [`warehousesUpdateWarehouse`](docs/sdks/warehouses/README.md#updatewarehouse) - Actualizar depósito
- ~~[`apiCreateAPICheckDeposit`](docs/sdks/api/README.md#createapicheckdeposit)~~ - Create check deposit :warning: **Deprecated**
- ~~[`apiGetAPICheckDeposit`](docs/sdks/api/README.md#getapicheckdeposit)~~ - Get check deposit :warning: **Deprecated**
- ~~[`apiGetAPIRemitoById`](docs/sdks/api/README.md#getapiremitobyid)~~ - Obtener remito por ID (ruta anterior) :warning: **Deprecated**
- ~~[`apiListAPICheckDeposits`](docs/sdks/api/README.md#listapicheckdeposits)~~ - List check deposits :warning: **Deprecated**
- ~~[`apiListAPIRemitos`](docs/sdks/api/README.md#listapiremitos)~~ - Listar remitos (ruta anterior) :warning: **Deprecated**

</details>
<!-- End Standalone functions [standalone-funcs] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries.  If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API.  However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a retryConfig object to the call:
```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await lapyme.api.getApiBalanceSheet({}, {
    retries: {
      strategy: "backoff",
      backoff: {
        initialInterval: 1,
        maxInterval: 50,
        exponent: 1.1,
        maxElapsedTime: 100,
      },
      retryConnectionErrors: false,
    },
  });

  console.log(result);
}

run();

```

If you'd like to override the default retry strategy for all operations that support retries, you can provide a retryConfig at SDK initialization:
```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  retryConfig: {
    strategy: "backoff",
    backoff: {
      initialInterval: 1,
      maxInterval: 50,
      exponent: 1.1,
      maxElapsedTime: 100,
    },
    retryConnectionErrors: false,
  },
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await lapyme.api.getApiBalanceSheet({});

  console.log(result);
}

run();

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`LapymeError`](./src/models/errors/lapyme-error.ts) is the base class for all HTTP error responses. It has the following properties:

| Property            | Type       | Description                                                                             |
| ------------------- | ---------- | --------------------------------------------------------------------------------------- |
| `error.message`     | `string`   | Error message                                                                           |
| `error.statusCode`  | `number`   | HTTP response status code eg `404`                                                      |
| `error.headers`     | `Headers`  | HTTP response headers                                                                   |
| `error.body`        | `string`   | HTTP body. Can be empty string if no body is returned.                                  |
| `error.rawResponse` | `Response` | Raw HTTP response                                                                       |
| `error.data$`       |            | Optional. Some errors may contain structured data. [See Error Classes](#error-classes). |

### Example
```typescript
import { Lapyme } from "lapyme";
import * as errors from "lapyme/models/errors";

const lapyme = new Lapyme({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  try {
    const result = await lapyme.api.getApiBalanceSheet({});

    console.log(result);
  } catch (error) {
    // The base class for HTTP error responses
    if (error instanceof errors.LapymeError) {
      console.log(error.message);
      console.log(error.statusCode);
      console.log(error.body);
      console.log(error.headers);

      // Depending on the method different errors may be thrown
      if (error instanceof errors.ApiErrorEnvelope) {
        console.log(error.data$.requestId); // string
        console.log(error.data$.error); // models.ErrorT
      }
    }
  }
}

run();

```

### Error Classes
**Primary errors:**
* [`LapymeError`](./src/models/errors/lapyme-error.ts): The base class for HTTP error responses.
  * [`ApiErrorEnvelope`](./src/models/errors/api-error-envelope.ts): Generic error.

<details><summary>Less common errors (6)</summary>

<br />

**Network errors:**
* [`ConnectionError`](./src/models/errors/http-client-errors.ts): HTTP client was unable to make a request to a server.
* [`RequestTimeoutError`](./src/models/errors/http-client-errors.ts): HTTP request timed out due to an AbortSignal signal.
* [`RequestAbortedError`](./src/models/errors/http-client-errors.ts): HTTP request was aborted by the client.
* [`InvalidRequestError`](./src/models/errors/http-client-errors.ts): Any input used to create a request is invalid.
* [`UnexpectedClientError`](./src/models/errors/http-client-errors.ts): Unrecognised or unexpected error.


**Inherit from [`LapymeError`](./src/models/errors/lapyme-error.ts)**:
* [`ResponseValidationError`](./src/models/errors/response-validation-error.ts): Type mismatch between the data returned from the server and the structure expected by the SDK. See `error.rawValue` for the raw value and `error.pretty()` for a nicely formatted multi-line string.

</details>
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Override Server URL Per-Client

The default server can be overridden globally by passing a URL to the `serverURL: string` optional parameter when initializing the SDK client instance. For example:
```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  serverURL: "https://api.lapyme.com.ar",
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await lapyme.api.getApiBalanceSheet({});

  console.log(result);
}

run();

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The TypeScript SDK makes API calls using an `HTTPClient` that wraps the native
[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). This
client is a thin wrapper around `fetch` and provides the ability to attach hooks
around the request lifecycle that can be used to modify the request or handle
errors and response.

The `HTTPClient` constructor takes an optional `fetcher` argument that can be
used to integrate a third-party HTTP client or when writing tests to mock out
the HTTP client and feed in fixtures.

The following example shows how to:
- route requests through a proxy server using [undici](https://www.npmjs.com/package/undici)'s ProxyAgent
- use the `"beforeRequest"` hook to add a custom header and a timeout to requests
- use the `"requestError"` hook to log errors

```typescript
import { Lapyme } from "lapyme";
import { ProxyAgent } from "undici";
import { HTTPClient } from "lapyme/lib/http";

const dispatcher = new ProxyAgent("http://proxy.example.com:8080");

const httpClient = new HTTPClient({
  // 'fetcher' takes a function that has the same signature as native 'fetch'.
  fetcher: (input, init) =>
    // 'dispatcher' is specific to undici and not part of the standard Fetch API.
    fetch(input, { ...init, dispatcher } as RequestInit),
});

httpClient.addHook("beforeRequest", (request) => {
  const nextRequest = new Request(request, {
    signal: request.signal || AbortSignal.timeout(5000)
  });

  nextRequest.headers.set("x-custom-header", "custom value");

  return nextRequest;
});

httpClient.addHook("requestError", (error, request) => {
  console.group("Request Error");
  console.log("Reason:", `${error}`);
  console.log("Endpoint:", `${request.method} ${request.url}`);
  console.groupEnd();
});

const sdk = new Lapyme({ httpClient: httpClient });
```
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass a logger that matches `console`'s interface as an SDK option.

> [!WARNING]
> Beware that debug logging will reveal secrets, like API tokens in headers, in log messages printed to a console or files. It's recommended to use this feature only during local development and not in production.

```typescript
import { Lapyme } from "lapyme";

const sdk = new Lapyme({ debugLogger: console });
```

You can also enable a default debug logger by setting an environment variable `LAPYME_DEBUG` to `true`, `1`, `yes` or `on` (case-insensitive). Any other value leaves it off.
<!-- End Debugging [debug] -->

# Development

## Versioning

Pin the SDK to a specific package version in production applications. This keeps installs reproducible and lets you adopt SDK updates intentionally.

## Contributions

Open an issue or PR with the integration you are building, a minimal repro, and
the expected SDK behavior. We prioritize changes that make common La Pyme API
workflows easier to build and safer to operate.

<!-- Placeholder for Future Speakeasy SDK Sections -->
