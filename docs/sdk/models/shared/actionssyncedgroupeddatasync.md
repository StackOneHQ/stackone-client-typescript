# ActionsSyncedGroupedDatasync

## Example Usage

```typescript
import { ActionsSyncedGroupedDatasync } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: ActionsSyncedGroupedDatasync = {
  syncs: [
    {
      lastFullRunId: "<id>",
      lastRunId: "<id>",
      paramsHash: "<value>",
      requestId: "<id>",
      syncExpiresAt: "<value>",
      syncId: "<id>",
      syncName: "<value>",
      syncedAt: "<value>",
    },
  ],
};
```

## Fields

| Field                                                                                 | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `syncs`                                                                               | [shared.ActionsSyncedDatasync](../../../sdk/models/shared/actionssynceddatasync.md)[] | :heavy_check_mark:                                                                    | Each sync read, in the order `sync_ids` named them.                                   |