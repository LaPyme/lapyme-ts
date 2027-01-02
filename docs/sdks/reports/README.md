# Reports

## Overview

### Available Operations

* [query](#query) - Consultar reporte

## query

Ejecuta una consulta analítica agrupada sobre ventas, compras, pagos, inventario, tesorería, publicaciones de Mercado Libre o envíos. marketplace_listings y shipments requieren visibilidad de reportes de toda la empresa. marketplace_listings usa una instantánea sin período, en ARS, con permisos de costo vigentes. El campo `source` determina qué dimensiones y métricas están disponibles. Para los filtros de miembros `salesperson`, `cashier`, `created_by` y `assigned_salesperson`, enviá los IDs de usuario devueltos por GET /api/v1/members. El filtro `commissions.salesperson` también acepta IDs de membresía anteriores. La dimensión de respuesta de comisiones conserva los IDs de membresía. Las consultas de tesorería requieren además el scope `treasury:read`. Usá `response_mode=assistant` para resolución de nombres, períodos predefinidos, comparaciones y paginación compatibles con run_report. Con `response_mode=assistant` y una conexión de usuario, `organizations` lee las ventas de varias empresas de la misma cuenta en un solo reporte, sin las ventas entre ellas.

### Example Usage: default

<!-- UsageSnippet language="typescript" operationID="queryApiReport" method="post" path="/api/v1/reports/query" example="default" -->
```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await lapyme.reports.query({
    source: "payments",
    period: {
      startDate: new Date("2026-01-01"),
      endDate: new Date("2026-03-31"),
    },
    measures: [
      "payment_balance",
    ],
    reportingCurrency: "ARS",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { LapymeCore } from "lapyme/core.js";
import { reportsQuery } from "lapyme/funcs/reports-query.js";

// Use `LapymeCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const lapyme = new LapymeCore({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await reportsQuery(lapyme, {
    source: "payments",
    period: {
      startDate: new Date("2026-01-01"),
      endDate: new Date("2026-03-31"),
    },
    measures: [
      "payment_balance",
    ],
    reportingCurrency: "ARS",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("reportsQuery failed:", res.error);
  }
}

run();
```
### Example Usage: inventory_snapshot

<!-- UsageSnippet language="typescript" operationID="queryApiReport" method="post" path="/api/v1/reports/query" example="inventory_snapshot" -->
```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await lapyme.reports.query({
    source: "inventory",
    period: {
      startDate: new Date("2026-03-01"),
      endDate: new Date("2026-03-31"),
    },
    dimensions: [
      "product",
      "warehouse",
    ],
    measures: [
      "ending_inventory_units",
      "ending_inventory_value",
    ],
    reportingCurrency: "ARS",
    dateBasis: "commercial",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { LapymeCore } from "lapyme/core.js";
import { reportsQuery } from "lapyme/funcs/reports-query.js";

// Use `LapymeCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const lapyme = new LapymeCore({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await reportsQuery(lapyme, {
    source: "inventory",
    period: {
      startDate: new Date("2026-03-01"),
      endDate: new Date("2026-03-31"),
    },
    dimensions: [
      "product",
      "warehouse",
    ],
    measures: [
      "ending_inventory_units",
      "ending_inventory_value",
    ],
    reportingCurrency: "ARS",
    dateBasis: "commercial",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("reportsQuery failed:", res.error);
  }
}

run();
```
### Example Usage: marketplace_listing_estimate

<!-- UsageSnippet language="typescript" operationID="queryApiReport" method="post" path="/api/v1/reports/query" example="marketplace_listing_estimate" -->
```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await lapyme.reports.query({
    source: "marketplace_listings",
    dimensions: [
      "marketplace_item_id",
      "marketplace_listing",
    ],
    measures: [
      "listing_price",
      "estimated_contribution",
      "estimated_contribution_percent",
      "recent_units",
    ],
    reportingCurrency: "ARS",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { LapymeCore } from "lapyme/core.js";
import { reportsQuery } from "lapyme/funcs/reports-query.js";

// Use `LapymeCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const lapyme = new LapymeCore({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await reportsQuery(lapyme, {
    source: "marketplace_listings",
    dimensions: [
      "marketplace_item_id",
      "marketplace_listing",
    ],
    measures: [
      "listing_price",
      "estimated_contribution",
      "estimated_contribution_percent",
      "recent_units",
    ],
    reportingCurrency: "ARS",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("reportsQuery failed:", res.error);
  }
}

run();
```
### Example Usage: payments_by_method

<!-- UsageSnippet language="typescript" operationID="queryApiReport" method="post" path="/api/v1/reports/query" example="payments_by_method" -->
```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await lapyme.reports.query({
    source: "payments",
    period: {
      startDate: new Date("2026-03-01"),
      endDate: new Date("2026-03-31"),
    },
    dimensions: [
      "payment_method",
    ],
    measures: [
      "payment_net_cashflow",
      "payment_collected_total",
      "payment_paid_total",
    ],
    reportingCurrency: "ARS",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { LapymeCore } from "lapyme/core.js";
import { reportsQuery } from "lapyme/funcs/reports-query.js";

// Use `LapymeCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const lapyme = new LapymeCore({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await reportsQuery(lapyme, {
    source: "payments",
    period: {
      startDate: new Date("2026-03-01"),
      endDate: new Date("2026-03-31"),
    },
    dimensions: [
      "payment_method",
    ],
    measures: [
      "payment_net_cashflow",
      "payment_collected_total",
      "payment_paid_total",
    ],
    reportingCurrency: "ARS",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("reportsQuery failed:", res.error);
  }
}

run();
```
### Example Usage: purchases_by_supplier

<!-- UsageSnippet language="typescript" operationID="queryApiReport" method="post" path="/api/v1/reports/query" example="purchases_by_supplier" -->
```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await lapyme.reports.query({
    source: "purchases",
    period: {
      startDate: new Date("2026-03-01"),
      endDate: new Date("2026-03-31"),
    },
    dimensions: [
      "supplier",
    ],
    measures: [
      "purchase_total",
      "purchase_count",
    ],
    reportingCurrency: "ARS",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { LapymeCore } from "lapyme/core.js";
import { reportsQuery } from "lapyme/funcs/reports-query.js";

// Use `LapymeCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const lapyme = new LapymeCore({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await reportsQuery(lapyme, {
    source: "purchases",
    period: {
      startDate: new Date("2026-03-01"),
      endDate: new Date("2026-03-31"),
    },
    dimensions: [
      "supplier",
    ],
    measures: [
      "purchase_total",
      "purchase_count",
    ],
    reportingCurrency: "ARS",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("reportsQuery failed:", res.error);
  }
}

run();
```
### Example Usage: sales_all_companies

<!-- UsageSnippet language="typescript" operationID="queryApiReport" method="post" path="/api/v1/reports/query" example="sales_all_companies" -->
```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await lapyme.reports.query({
    source: "sales",
    period: {
      startDate: new Date("2026-11-01"),
      endDate: new Date("2026-11-30"),
    },
    measures: [
      "total",
      "count",
    ],
    reportingCurrency: "ARS",
    dateBasis: "commercial",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { LapymeCore } from "lapyme/core.js";
import { reportsQuery } from "lapyme/funcs/reports-query.js";

// Use `LapymeCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const lapyme = new LapymeCore({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await reportsQuery(lapyme, {
    source: "sales",
    period: {
      startDate: new Date("2026-11-01"),
      endDate: new Date("2026-11-30"),
    },
    measures: [
      "total",
      "count",
    ],
    reportingCurrency: "ARS",
    dateBasis: "commercial",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("reportsQuery failed:", res.error);
  }
}

run();
```
### Example Usage: sales_by_product

<!-- UsageSnippet language="typescript" operationID="queryApiReport" method="post" path="/api/v1/reports/query" example="sales_by_product" -->
```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await lapyme.reports.query({
    source: "sales",
    period: {
      startDate: new Date("2026-01-01"),
      endDate: new Date("2026-03-31"),
    },
    dimensions: [
      "product",
    ],
    measures: [
      "total",
      "units",
      "count",
    ],
    includeTotals: true,
    reportingCurrency: "ARS",
    dateBasis: "commercial",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { LapymeCore } from "lapyme/core.js";
import { reportsQuery } from "lapyme/funcs/reports-query.js";

// Use `LapymeCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const lapyme = new LapymeCore({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await reportsQuery(lapyme, {
    source: "sales",
    period: {
      startDate: new Date("2026-01-01"),
      endDate: new Date("2026-03-31"),
    },
    dimensions: [
      "product",
    ],
    measures: [
      "total",
      "units",
      "count",
    ],
    includeTotals: true,
    reportingCurrency: "ARS",
    dateBasis: "commercial",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("reportsQuery failed:", res.error);
  }
}

run();
```
### Example Usage: sales_example

<!-- UsageSnippet language="typescript" operationID="queryApiReport" method="post" path="/api/v1/reports/query" example="sales_example" -->
```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await lapyme.reports.query({
    source: "purchases",
    period: {
      startDate: new Date("2026-01-01"),
      endDate: new Date("2026-03-31"),
    },
    measures: [],
    reportingCurrency: "ARS",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { LapymeCore } from "lapyme/core.js";
import { reportsQuery } from "lapyme/funcs/reports-query.js";

// Use `LapymeCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const lapyme = new LapymeCore({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await reportsQuery(lapyme, {
    source: "purchases",
    period: {
      startDate: new Date("2026-01-01"),
      endDate: new Date("2026-03-31"),
    },
    measures: [],
    reportingCurrency: "ARS",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("reportsQuery failed:", res.error);
  }
}

run();
```
### Example Usage: treasury_ending_balance_by_account

<!-- UsageSnippet language="typescript" operationID="queryApiReport" method="post" path="/api/v1/reports/query" example="treasury_ending_balance_by_account" -->
```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await lapyme.reports.query({
    source: "treasury",
    period: {
      startDate: new Date("2026-03-01"),
      endDate: new Date("2026-03-31"),
    },
    dimensions: [
      "treasury_account",
    ],
    measures: [
      "treasury_ending_balance",
    ],
    includeTotals: true,
    reportingCurrency: "ARS",
    treasuryCurrencyBasis: "functional_ars",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { LapymeCore } from "lapyme/core.js";
import { reportsQuery } from "lapyme/funcs/reports-query.js";

// Use `LapymeCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const lapyme = new LapymeCore({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await reportsQuery(lapyme, {
    source: "treasury",
    period: {
      startDate: new Date("2026-03-01"),
      endDate: new Date("2026-03-31"),
    },
    dimensions: [
      "treasury_account",
    ],
    measures: [
      "treasury_ending_balance",
    ],
    includeTotals: true,
    reportingCurrency: "ARS",
    treasuryCurrencyBasis: "functional_ars",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("reportsQuery failed:", res.error);
  }
}

run();
```
### Example Usage: treasury_original_currency_example

<!-- UsageSnippet language="typescript" operationID="queryApiReport" method="post" path="/api/v1/reports/query" example="treasury_original_currency_example" -->
```typescript
import { Lapyme } from "lapyme";

const lapyme = new Lapyme({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const result = await lapyme.reports.query({
    source: "payments",
    period: {
      startDate: new Date("2026-01-01"),
      endDate: new Date("2026-03-31"),
    },
    measures: [

    ],
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { LapymeCore } from "lapyme/core.js";
import { reportsQuery } from "lapyme/funcs/reports-query.js";

// Use `LapymeCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const lapyme = new LapymeCore({
  bearerAuth: process.env["LAPYME_BEARER_AUTH"] ?? "",
});

async function run() {
  const res = await reportsQuery(lapyme, {
    source: "payments",
    period: {
      startDate: new Date("2026-01-01"),
      endDate: new Date("2026-03-31"),
    },
    measures: [
  
    ],
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("reportsQuery failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.QueryApiReportRequest](../../models/operations/query-api-report-request.md)                                                                                        | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.QueryApiReportResponse](../../models/operations/query-api-report-response.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ApiErrorEnvelope   | 400, 401, 403             | application/json          |
| errors.ApiErrorEnvelope   | 429                       | application/json          |
| errors.ApiErrorEnvelope   | 503                       | application/json          |
| errors.ApiErrorEnvelope   | 500, 504                  | application/json          |
| errors.LapymeDefaultError | 4XX, 5XX                  | \*/\*                     |