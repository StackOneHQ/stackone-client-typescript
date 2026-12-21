# ActionsSyncedSyncParams

## Example Usage

```typescript
import { ActionsSyncedSyncParams } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: ActionsSyncedSyncParams = {};
```

## Fields

| Field                                                 | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `body`                                                | Record<string, *shared.Body*>                         | :heavy_minus_sign:                                    | Request-body parameters, keyed by name.               |
| `path`                                                | Record<string, *shared.Path*>                         | :heavy_minus_sign:                                    | Path parameters, keyed by name.                       |
| `query`                                               | Record<string, *shared.ActionsSyncedSyncParamsQuery*> | :heavy_minus_sign:                                    | Query-string parameters, keyed by name.               |