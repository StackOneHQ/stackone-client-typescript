# Operator

eq matches any of the values and ne none of them; gt, gte, lt and lte compare one number

## Example Usage

```typescript
import { Operator } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: Operator = Operator.Gte;

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

| Name                   | Value                  |
| ---------------------- | ---------------------- |
| `Eq`                   | eq                     |
| `Ne`                   | ne                     |
| `Gt`                   | gt                     |
| `Gte`                  | gte                    |
| `Lt`                   | lt                     |
| `Lte`                  | lte                    |
| -                      | `Unrecognized<string>` |