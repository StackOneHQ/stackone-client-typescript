# JsonRpcMessageDto

## Example Usage

```typescript
import { JsonRpcMessageDto } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: JsonRpcMessageDto = {
  jsonrpc: "2.0",
  method: "initialize",
};
```

## Fields

| Field                                                                                                                 | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           | Example                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                  | *shared.Id*                                                                                                           | :heavy_minus_sign:                                                                                                    | Request id (string or number). Echoed back in the response.                                                           |                                                                                                                       |
| `jsonrpc`                                                                                                             | *string*                                                                                                              | :heavy_check_mark:                                                                                                    | JSON-RPC protocol version                                                                                             | 2.0                                                                                                                   |
| `method`                                                                                                              | *string*                                                                                                              | :heavy_check_mark:                                                                                                    | JSON-RPC method name, such as initialize (before 2026-07-28), server/discover (2026-07-28), tools/list or tools/call. | initialize                                                                                                            |
| `params`                                                                                                              | [shared.Params](../../../sdk/models/shared/params.md)                                                                 | :heavy_minus_sign:                                                                                                    | Method parameters. Shape varies by method — see the request body examples.                                            |                                                                                                                       |