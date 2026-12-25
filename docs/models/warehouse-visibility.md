# WarehouseVisibility

all: ve todos los depósitos. assigned: solo los de assigned_warehouses.

## Example Usage

```typescript
import { WarehouseVisibility } from "lapyme/models";

let value: WarehouseVisibility = "assigned";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"all" | "assigned" | Unrecognized<string>
```