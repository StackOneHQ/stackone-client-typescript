# PolicyLogMaskedFieldReason

Why it was withheld. `rule`: a rule refused it, and `policy_ids` names it. `no-permit`: no rule refused it, but nothing at its level permitted it either, so `policy_ids` is empty. `fault`: the policy could not be evaluated for it, so it was withheld to fail safe. `unchecked`: it was never decided, so it was withheld to fail safe. Absent on decisions stored before the reason was recorded, which are kept for a year, so treat absent as unknown.

## Example Usage

```typescript
import { PolicyLogMaskedFieldReason } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: PolicyLogMaskedFieldReason = PolicyLogMaskedFieldReason.Rule;

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

| Name                   | Value                  |
| ---------------------- | ---------------------- |
| `Rule`                 | rule                   |
| `NoPermit`             | no-permit              |
| `Fault`                | fault                  |
| `Unchecked`            | unchecked              |
| `UnmappedValue`        | unmapped_value         |
| -                      | `Unrecognized<string>` |