# PolicyLogReason

Why it may not have been enforced. `no-engine`: nothing was available to redact with. `streamed`: the response was streamed, which cannot be rewritten. `engine-skipped`: redaction was skipped, for example over a size limit. `engine-failed`: redaction failed, so the response went back unredacted.

## Example Usage

```typescript
import { PolicyLogReason } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: PolicyLogReason = PolicyLogReason.EngineFailed;

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

| Name                   | Value                  |
| ---------------------- | ---------------------- |
| `NoEngine`             | no-engine              |
| `Streamed`             | streamed               |
| `EngineSkipped`        | engine-skipped         |
| `EngineFailed`         | engine-failed          |
| -                      | `Unrecognized<string>` |