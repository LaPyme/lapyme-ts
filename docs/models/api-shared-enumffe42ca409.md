# ApiSharedEnumffe42ca409

Estado fiscal de la venta. `issued`: facturada. `non_fiscal`: comprobante no fiscal. `issuable`: lista para facturar. `rejected`: ARCA la rechazó; podés reintentar después de corregir. `outcome_unknown` e `in_progress`: hay un intento en ARCA sin resultado final; reintentar retoma el mismo intento y no usa un número nuevo. `needs_correction`: corregí lo que indica `blocking_reasons` antes de facturar. `blocked`: conflicto fiscal confirmado; contactá soporte. `unknown`: no se puede determinar; contactá soporte. Conjunto abierto: ignorá estados que no conozcas.

## Example Usage

```typescript
import { ApiSharedEnumffe42ca409 } from "lapyme/models";

let value: ApiSharedEnumffe42ca409 = "rejected";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"issued" | "non_fiscal" | "blocked" | "outcome_unknown" | "in_progress" | "needs_correction" | "rejected" | "issuable" | "unknown" | Unrecognized<string>
```