# ClearingMethod

How the bank paid an own check. Defaults to `deposito`, the only value a deposited third-party check accepts.

## Example Usage

```typescript
import { ClearingMethod } from "lapyme/models";

let value: ClearingMethod = "deposito";
```

## Values

```typescript
"deposito" | "ventanilla" | "otro"
```