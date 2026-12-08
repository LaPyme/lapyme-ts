# ApiBulkSaveProductsRequestItemUnion


## Supported Types

### `models.ItemCombo`

```typescript
const value: models.ItemCombo = {
  productType: "combo",
  name: "<value>",
  sku: "<value>",
  components: [
    {
      productId: "f058b3f2-68e9-4f14-aa90-bd3f8c3a328d",
      quantity: 9788.99,
    },
  ],
  kind: "create",
};
```

### `models.ItemCreate1`

```typescript
const value: models.ItemCreate1 = {
  name: "<value>",
  sku: "<value>",
  kind: "create",
};
```

### `models.ItemCreate2`

```typescript
const value: models.ItemCreate2 = {
  name: "<value>",
  options: [
    "<value 1>",
    "<value 2>",
    "<value 3>",
  ],
  variants: [],
  kind: "create",
};
```

### `models.ItemUpdate`

```typescript
const value: models.ItemUpdate = {
  kind: "update",
  productId: "5c36c8f6-585d-4499-9d6d-0e391fccc12d",
};
```

### `models.ItemVariants`

```typescript
const value: models.ItemVariants = {
  kind: "variants",
  productId: "10d1cb5c-d676-4d26-be7d-67baa3956a25",
};
```

