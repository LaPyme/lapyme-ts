# ApiSharedEnum159e81a8e3

Estado fiscal con el que se guarda la venta. Un comprobante fiscal se guarda pending antes de pedir el CAE. El estado actual está en sale.invoice_status, que sigue pending hasta que ARCA emite el CAE, también mientras se pide en segundo plano o si ARCA lo rechaza.

## Example Usage

```typescript
import { ApiSharedEnum159e81a8e3 } from "lapyme/models";

let value: ApiSharedEnum159e81a8e3 = "not_required";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"not_required" | "pending" | Unrecognized<string>
```