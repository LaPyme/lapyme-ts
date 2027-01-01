# Result


## Supported Types

### `models.ResultSaved`

```typescript
const value: models.ResultSaved = {
  status: "saved",
  id: "17818e32-156a-42e0-a2c7-a5815c24ee2e",
};
```

### `models.ResultFailed`

```typescript
const value: models.ResultFailed = {
  status: "failed",
  error: {
    code: "<value>",
    message: "<value>",
  },
};
```

### `models.ResultNotAttempted`

```typescript
const value: models.ResultNotAttempted = {
  status: "not_attempted",
};
```

