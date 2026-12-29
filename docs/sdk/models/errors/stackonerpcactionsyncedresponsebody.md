# StackoneRpcActionSyncedResponseBody

Invalid request (`nested_items_invalid_request`, `nested_items_invalid_cursor`, or `unknown_sync` with `synced: false` and `syncs` choices).


## Supported Types

### `errors.ActionsSyncedBadRequestError`

```typescript
const value: errors.ActionsSyncedBadRequestError = {
  errorCode: "nested_items_invalid_cursor",
  message: "The cursor was not returned by a nested_items read of this sync.",
  statusCode: 400,
  synced: false,
  timestamp: new Date("2023-05-30T00:00:00.000Z"),
};
```

### `errors.BadRequestResponse1`

```typescript
const value: errors.BadRequestResponse1 = {
  data: {
    headers: {},
    message: "Bad Request",
    statusCode: 400,
  },
  message: "Bad Request",
  providerErrors: [
    {
      headers: {},
      raw: {},
      status: 400,
      url: "https://api.provider.com/v1/resource",
    },
  ],
  statusCode: 400,
  timestamp: new Date("2023-05-30T00:00:00.000Z"),
};
```

