# StackoneRpcActionSyncedResponseBody

Synced action data (grouped when `sync_ids` is set on flat reads), or a refusal payload explaining why none was returned.


## Supported Types

### `shared.ActionsSyncedResponse`

```typescript
const value: shared.ActionsSyncedResponse = {
  datasync: {
    lastFullRunId: "<id>",
    lastRunId: "<id>",
    paramsHash: "<value>",
    requestId: "<id>",
    syncExpiresAt: "<value>",
    syncId: "<id>",
    syncName: "<value>",
    syncedAt: "<value>",
  },
};
```

### `shared.ActionsSyncedGroupedResponse`

```typescript
const value: shared.ActionsSyncedGroupedResponse = {
  datasync: {
    syncs: [],
  },
};
```

### `shared.ActionsSyncedRefusal`

```typescript
const value: shared.ActionsSyncedRefusal = {
  actionId: "<id>",
  message: "<value>",
  synced: false,
};
```

