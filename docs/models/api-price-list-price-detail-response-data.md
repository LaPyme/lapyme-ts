# ApiPriceListPriceDetailResponseData


## Supported Types

### `models.ApiSharedObject354f83d1a3`

```typescript
const value: models.ApiSharedObject354f83d1a3 = {
  object: "price_list_price",
  priceListId: "cb66ffbb-23f2-4622-b769-f9cad5fb5daf",
  productId: "8b573f97-acaa-48c3-a167-936227ccd4f4",
  currency: "ARS",
  taxInclusive: true,
  taxRate: {
    id: 961021,
    value: 5831.27,
  },
  isExempt: true,
  calculation: {
    origin: "base_fallback",
    type: "base_price",
    sourcePriceListId: "51b5d6c6-9044-46a1-a495-3db07d353b46",
  },
  status: "priced",
  unitPrice: 531347,
};
```

### `models.ApiSharedObjectcb3626cd37`

```typescript
const value: models.ApiSharedObjectcb3626cd37 = {
  object: "price_list_price",
  priceListId: "b4fb7b2c-2e7c-4c51-8a7e-391df81eeece",
  productId: "c49ca3b3-d8e2-4928-b442-d18926ab3292",
  currency: "ARS",
  taxInclusive: true,
  taxRate: {
    id: 961021,
    value: 5831.27,
  },
  isExempt: false,
  calculation: {
    origin: "base_fallback",
    type: "base_price",
    sourcePriceListId: "51b5d6c6-9044-46a1-a495-3db07d353b46",
  },
  status: "unavailable",
  unitPrice: "<value>",
  unavailableReason: "pricing_input_unavailable",
};
```

