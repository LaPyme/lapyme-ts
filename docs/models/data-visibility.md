# DataVisibility

Qué registros ve: los propios, los de sus puntos de venta asignados, los de sus clientes asignados o todos.

## Example Usage

```typescript
import { DataVisibility } from "lapyme/models";

let value: DataVisibility = "assigned_locations";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"own" | "assigned_locations" | "assigned_customers" | "all" | Unrecognized<string>
```