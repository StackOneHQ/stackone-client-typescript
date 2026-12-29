# ActionsSyncedResponseResult

Outcome of runtime policy evaluation on this response.

## Example Usage

```typescript
import { ActionsSyncedResponseResult } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: ActionsSyncedResponseResult = ActionsSyncedResponseResult.Skipped;

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

| Name                   | Value                  |
| ---------------------- | ---------------------- |
| `Skipped`              | skipped                |
| `Allowed`              | allowed                |
| `Partial`              | partial                |
| `Monitored`            | monitored              |
| `Denied`               | denied                 |
| `Error`                | error                  |
| -                      | `Unrecognized<string>` |