# StackoneRpcActionSyncedActionsResponseBody

Resource not found, or requested folder is not a live folder in the synced copy (`nested_items_folder_not_found` with `folder_ids`).


## Supported Types

### `errors.ActionsSyncedNotFoundError`

```typescript
const value: errors.ActionsSyncedNotFoundError = {
  errorCode: "nested_items_folder_not_found",
  message: "Folder F is not a live folder in the synced copy of this drive.",
  statusCode: 404,
  timestamp: new Date("2023-05-30T00:00:00.000Z"),
};
```

### `errors.NotFoundResponse1`

```typescript
const value: errors.NotFoundResponse1 = {
  message: "Not Found",
  statusCode: 404,
  timestamp: new Date("2023-05-30T00:00:00.000Z"),
};
```

