# PolicyLogRedactedClassReason

Why it was redacted. `rule`: a rule blocked the class. `fault`: the policy could not be evaluated for it, so it was redacted to fail safe. Absent on decisions stored before the reason was recorded.

## Example Usage

```typescript
import { PolicyLogRedactedClassReason } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: PolicyLogRedactedClassReason = PolicyLogRedactedClassReason.Rule;

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

| Name                   | Value                  |
| ---------------------- | ---------------------- |
| `Rule`                 | rule                   |
| `Fault`                | fault                  |
| `UnmappedValue`        | unmapped_value         |
| -                      | `Unrecognized<string>` |