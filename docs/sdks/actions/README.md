# Actions

## Overview

Retrieve Actions metadata and definitions.

### Available Operations

* [buildActionEmbeddings](#buildactionembeddings) - Rebuild action embeddings for semantic search
* [checkPermissions](#checkpermissions) - Check user permissions on a resource
* [listActionsMeta](#listactionsmeta) - List all connectors & actions metadata
* [rpcAction](#rpcaction) - Make an RPC call to an action
* [rpcActionSynced](#rpcactionsynced) - Read synced action data from the datasync index
* [rpcActionSyncedQueryableFields](#rpcactionsyncedqueryablefields) - List the fields a synced action's data can be queried by
* [searchActions](#searchactions) - Search connector actions by semantic similarity

## buildActionEmbeddings

Rebuild action embeddings for semantic search

### Example Usage

<!-- UsageSnippet language="typescript" operationID="stackone_build_action_embeddings" method="post" path="/actions/build" -->
```typescript
import { StackOne } from "@stackone/stackone-client-ts";

const stackOne = new StackOne({
  security: {
    password: "",
    username: "",
  },
});

async function run() {
  const result = await stackOne.actions.buildActionEmbeddings({
    connectorKey: "slack",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { StackOneCore } from "@stackone/stackone-client-ts/core.js";
import { actionsBuildActionEmbeddings } from "@stackone/stackone-client-ts/funcs/actionsBuildActionEmbeddings.js";

// Use `StackOneCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const stackOne = new StackOneCore({
  security: {
    password: "",
    username: "",
  },
});

async function run() {
  const res = await actionsBuildActionEmbeddings(stackOne, {
    connectorKey: "slack",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("actionsBuildActionEmbeddings failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [shared.ActionBuildDto](../../sdk/models/shared/actionbuilddto.md)                                                                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.StackoneBuildActionEmbeddingsResponse](../../sdk/models/operations/stackonebuildactionembeddingsresponse.md)\>**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.BadRequestResponse          | 400                                | application/json                   |
| errors.UnauthorizedResponse        | 401                                | application/json                   |
| errors.ForbiddenResponse           | 403                                | application/json                   |
| errors.NotFoundResponse            | 404                                | application/json                   |
| errors.RequestTimedOutResponse     | 408                                | application/json                   |
| errors.ConflictResponse            | 409                                | application/json                   |
| errors.UnprocessableEntityResponse | 422                                | application/json                   |
| errors.TooManyRequestsResponse     | 429                                | application/json                   |
| errors.InternalServerErrorResponse | 500                                | application/json                   |
| errors.NotImplementedResponse      | 501                                | application/json                   |
| errors.BadGatewayResponse          | 502                                | application/json                   |
| errors.SDKError                    | 4XX, 5XX                           | \*/\*                              |

## checkPermissions

Checks what permissions a user has on a given resource. Delegates to the connected provider's `unified_check_permissions` action.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="stackone_check_permissions" method="post" path="/unified/check_permissions" -->
```typescript
import { StackOne } from "@stackone/stackone-client-ts";
import { Action } from "@stackone/stackone-client-ts/sdk/models/shared";

const stackOne = new StackOne({
  security: {
    password: "",
    username: "",
  },
});

async function run() {
  const result = await stackOne.actions.checkPermissions({
    checkPermissionsRequestDto: {
      action: Action.Read,
      email: "user@company.com",
      resourceId: "C08G6QB90LU",
      resourceType: "channel",
      userId: "U08FW4R4N6S",
    },
    prefer: "heartbeat",
    xAccountId: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { StackOneCore } from "@stackone/stackone-client-ts/core.js";
import { actionsCheckPermissions } from "@stackone/stackone-client-ts/funcs/actionsCheckPermissions.js";
import { Action } from "@stackone/stackone-client-ts/sdk/models/shared";

// Use `StackOneCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const stackOne = new StackOneCore({
  security: {
    password: "",
    username: "",
  },
});

async function run() {
  const res = await actionsCheckPermissions(stackOne, {
    checkPermissionsRequestDto: {
      action: Action.Read,
      email: "user@company.com",
      resourceId: "C08G6QB90LU",
      resourceType: "channel",
      userId: "U08FW4R4N6S",
    },
    prefer: "heartbeat",
    xAccountId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("actionsCheckPermissions failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.StackoneCheckPermissionsRequest](../../sdk/models/operations/stackonecheckpermissionsrequest.md)                                                                   | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.StackoneCheckPermissionsResponse](../../sdk/models/operations/stackonecheckpermissionsresponse.md)\>**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.BadRequestResponse          | 400                                | application/json                   |
| errors.UnauthorizedResponse        | 401                                | application/json                   |
| errors.ForbiddenResponse           | 403                                | application/json                   |
| errors.NotFoundResponse            | 404                                | application/json                   |
| errors.RequestTimedOutResponse     | 408                                | application/json                   |
| errors.ConflictResponse            | 409                                | application/json                   |
| errors.UnprocessableEntityResponse | 422                                | application/json                   |
| errors.TooManyRequestsResponse     | 429                                | application/json                   |
| errors.InternalServerErrorResponse | 500                                | application/json                   |
| errors.NotImplementedResponse      | 501                                | application/json                   |
| errors.BadGatewayResponse          | 502                                | application/json                   |
| errors.SDKError                    | 4XX, 5XX                           | \*/\*                              |

## listActionsMeta

Retrieves metadata for all connectors and their actions available on the platform. Use this endpoint to discover which connectors and actions are available, including those that have not yet been configured, for example to display the full catalog of integrations and actions.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="stackone_list_actions_meta" method="get" path="/actions" -->
```typescript
import { StackOne } from "@stackone/stackone-client-ts";
import { ExcludeT, Include } from "@stackone/stackone-client-ts/sdk/models/operations";

const stackOne = new StackOne({
  security: {
    password: "",
    username: "",
  },
});

async function run() {
  const result = await stackOne.actions.listActionsMeta({
    exclude: [
      ExcludeT.Actions,
    ],
    filter: {
      accountIds: "account1,account2",
      actionKey: "action1",
      connectors: "connector1,connector2",
    },
    groupBy: "[\"connector\"]",
    include: [
      Include.ActionDetails,
    ],
    search: "employee",
  });

  for await (const page of result) {
    console.log(page);
  }
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { StackOneCore } from "@stackone/stackone-client-ts/core.js";
import { actionsListActionsMeta } from "@stackone/stackone-client-ts/funcs/actionsListActionsMeta.js";
import { ExcludeT, Include } from "@stackone/stackone-client-ts/sdk/models/operations";

// Use `StackOneCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const stackOne = new StackOneCore({
  security: {
    password: "",
    username: "",
  },
});

async function run() {
  const res = await actionsListActionsMeta(stackOne, {
    exclude: [
      ExcludeT.Actions,
    ],
    filter: {
      accountIds: "account1,account2",
      actionKey: "action1",
      connectors: "connector1,connector2",
    },
    groupBy: "[\"connector\"]",
    include: [
      Include.ActionDetails,
    ],
    search: "employee",
  });
  if (res.ok) {
    const { value: result } = res;
    for await (const page of result) {
    console.log(page);
  }
  } else {
    console.log("actionsListActionsMeta failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.StackoneListActionsMetaRequest](../../sdk/models/operations/stackonelistactionsmetarequest.md)                                                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.StackoneListActionsMetaResponse](../../sdk/models/operations/stackonelistactionsmetaresponse.md)\>**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.BadRequestResponse          | 400                                | application/json                   |
| errors.UnauthorizedResponse        | 401                                | application/json                   |
| errors.ForbiddenResponse           | 403                                | application/json                   |
| errors.NotFoundResponse            | 404                                | application/json                   |
| errors.RequestTimedOutResponse     | 408                                | application/json                   |
| errors.ConflictResponse            | 409                                | application/json                   |
| errors.UnprocessableEntityResponse | 422                                | application/json                   |
| errors.TooManyRequestsResponse     | 429                                | application/json                   |
| errors.InternalServerErrorResponse | 500                                | application/json                   |
| errors.NotImplementedResponse      | 501                                | application/json                   |
| errors.BadGatewayResponse          | 502                                | application/json                   |
| errors.SDKError                    | 4XX, 5XX                           | \*/\*                              |

## rpcAction

Makes a remote procedure call to the specified action

### Example Usage

<!-- UsageSnippet language="typescript" operationID="stackone_rpc_action" method="post" path="/actions/rpc" -->
```typescript
import { StackOne } from "@stackone/stackone-client-ts";

const stackOne = new StackOne({
  security: {
    password: "",
    username: "",
  },
});

async function run() {
  const result = await stackOne.actions.rpcAction({
    actionsRpcRequestDto: {
      action: "create_employee",
      body: {
        "data": "example",
      },
      defenderConfig: {
        blockHighRisk: false,
        enabled: true,
        useTier1Classification: true,
        useTier2Classification: true,
      },
      headers: {
        "Content-Type": "application/json",
      },
      path: {
        "id": "123",
      },
      query: {
        debug: false,
      },
    },
    debug: false,
    xAccountId: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { StackOneCore } from "@stackone/stackone-client-ts/core.js";
import { actionsRpcAction } from "@stackone/stackone-client-ts/funcs/actionsRpcAction.js";

// Use `StackOneCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const stackOne = new StackOneCore({
  security: {
    password: "",
    username: "",
  },
});

async function run() {
  const res = await actionsRpcAction(stackOne, {
    actionsRpcRequestDto: {
      action: "create_employee",
      body: {
        "data": "example",
      },
      defenderConfig: {
        blockHighRisk: false,
        enabled: true,
        useTier1Classification: true,
        useTier2Classification: true,
      },
      headers: {
        "Content-Type": "application/json",
      },
      path: {
        "id": "123",
      },
      query: {
        debug: false,
      },
    },
    debug: false,
    xAccountId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("actionsRpcAction failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.StackoneRpcActionRequest](../../sdk/models/operations/stackonerpcactionrequest.md)                                                                                 | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.StackoneRpcActionResponse](../../sdk/models/operations/stackonerpcactionresponse.md)\>**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.BadRequestResponse          | 400                                | application/json                   |
| errors.UnauthorizedResponse        | 401                                | application/json                   |
| errors.ForbiddenResponse           | 403                                | application/json                   |
| errors.NotFoundResponse            | 404                                | application/json                   |
| errors.RequestTimedOutResponse     | 408                                | application/json                   |
| errors.ConflictResponse            | 409                                | application/json                   |
| errors.PreconditionFailedResponse  | 412                                | application/json                   |
| errors.UnprocessableEntityResponse | 422                                | application/json                   |
| errors.TooManyRequestsResponse     | 429                                | application/json                   |
| errors.InternalServerErrorResponse | 500                                | application/json                   |
| errors.NotImplementedResponse      | 501                                | application/json                   |
| errors.BadGatewayResponse          | 502                                | application/json                   |
| errors.SDKError                    | 4XX, 5XX                           | \*/\*                              |

## rpcActionSynced

Returns previously synced data for an action, read from the Data Sync index rather than the provider. Name several syncs in `sync_ids` to read them as one page on flat reads. Responds with a 200 refusal payload when no sync can be selected (except an unknown `sync_id`, which returns `400`). On `nested_items` reads, nested runtime errors return standard HTTP errors (`400`, `404`, `410`, `413`, `503`) with a machine-readable `errorCode`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="stackone_rpc_action_synced" method="post" path="/actions/rpc/synced" -->
```typescript
import { StackOne } from "@stackone/stackone-client-ts";

const stackOne = new StackOne({
  security: {
    password: "",
    username: "",
  },
});

async function run() {
  const result = await stackOne.actions.rpcActionSynced({
    actionsRpcSyncedRequestDto: {
      action: "create_employee",
      aggs: {
        "by_status": {
          "terms": {
            "field": "employment_status",
          },
        },
      },
      driveId: "b!-RIj2DuyvEyV1T4NlOaMHk8XkS_I8MdFlUCq1BlcjgmhRfAj3-Z8RY2VpuvV_tpd",
      filter: {
        "match": {
          "description": "onboarding",
        },
      },
      folderId: "01BYE5RZ6QN3ZWBTUFOFD3GSPGOHDJD36K",
      nestedItems: true,
      search: "onboarding safety",
      sort: [
        {
          "last_name": "desc",
        },
      ],
      source: [
        "first_name",
        "email",
      ],
      syncId: "sch_01J8Z3Q4",
      syncIds: [
        "sch_01J8Z3Q4",
        "sch_01J8Z3Q5",
      ],
    },
    pageSize: 25,
    skip: 0,
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { StackOneCore } from "@stackone/stackone-client-ts/core.js";
import { actionsRpcActionSynced } from "@stackone/stackone-client-ts/funcs/actionsRpcActionSynced.js";

// Use `StackOneCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const stackOne = new StackOneCore({
  security: {
    password: "",
    username: "",
  },
});

async function run() {
  const res = await actionsRpcActionSynced(stackOne, {
    actionsRpcSyncedRequestDto: {
      action: "create_employee",
      aggs: {
        "by_status": {
          "terms": {
            "field": "employment_status",
          },
        },
      },
      driveId: "b!-RIj2DuyvEyV1T4NlOaMHk8XkS_I8MdFlUCq1BlcjgmhRfAj3-Z8RY2VpuvV_tpd",
      filter: {
        "match": {
          "description": "onboarding",
        },
      },
      folderId: "01BYE5RZ6QN3ZWBTUFOFD3GSPGOHDJD36K",
      nestedItems: true,
      search: "onboarding safety",
      sort: [
        {
          "last_name": "desc",
        },
      ],
      source: [
        "first_name",
        "email",
      ],
      syncId: "sch_01J8Z3Q4",
      syncIds: [
        "sch_01J8Z3Q4",
        "sch_01J8Z3Q5",
      ],
    },
    pageSize: 25,
    skip: 0,
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("actionsRpcActionSynced failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.StackoneRpcActionSyncedRequest](../../sdk/models/operations/stackonerpcactionsyncedrequest.md)                                                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.StackoneRpcActionSyncedResponse](../../sdk/models/operations/stackonerpcactionsyncedresponse.md)\>**

### Errors

| Error Type                                  | Status Code                                 | Content Type                                |
| ------------------------------------------- | ------------------------------------------- | ------------------------------------------- |
| errors.ActionsSyncedBadRequestError         | 400                                         | application/json                            |
| errors.BadRequestResponse1                  | 400                                         | application/json                            |
| errors.UnauthorizedResponse                 | 401                                         | application/json                            |
| errors.ForbiddenResponse                    | 403                                         | application/json                            |
| errors.ActionsSyncedNotFoundError           | 404                                         | application/json                            |
| errors.NotFoundResponse1                    | 404                                         | application/json                            |
| errors.RequestTimedOutResponse              | 408                                         | application/json                            |
| errors.ConflictResponse                     | 409                                         | application/json                            |
| errors.ActionsSyncedCursorExpiredError      | 410                                         | application/json                            |
| errors.PreconditionFailedResponse           | 412                                         | application/json                            |
| errors.ActionsSyncedDriveTooLargeError      | 413                                         | application/json                            |
| errors.ActionsSyncedRecordTooLargeError     | 413                                         | application/json                            |
| errors.UnprocessableEntityResponse          | 422                                         | application/json                            |
| errors.TooManyRequestsResponse              | 429                                         | application/json                            |
| errors.InternalServerErrorResponse          | 500                                         | application/json                            |
| errors.NotImplementedResponse               | 501                                         | application/json                            |
| errors.BadGatewayResponse                   | 502                                         | application/json                            |
| errors.ActionsSyncedServiceUnavailableError | 503                                         | application/json                            |
| errors.SDKError                             | 4XX, 5XX                                    | \*/\*                                       |

## rpcActionSyncedQueryableFields

Returns the field names and types accepted by `filter`, `sort`, `source` and `aggs` on `POST /actions/rpc/synced`, discovered from this account's synced records. Returns an empty `fields` list when the action is not sync-enabled for the account or has no readable sync yet.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="stackone_rpc_action_synced_queryable_fields" method="post" path="/actions/rpc/synced/queryable_fields" -->
```typescript
import { StackOne } from "@stackone/stackone-client-ts";

const stackOne = new StackOne({
  security: {
    password: "",
    username: "",
  },
});

async function run() {
  const result = await stackOne.actions.rpcActionSyncedQueryableFields({
    actionsRpcSyncedQueryableFieldsRequestDto: {
      action: "hris_list_employees",
    },
    xAccountId: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { StackOneCore } from "@stackone/stackone-client-ts/core.js";
import { actionsRpcActionSyncedQueryableFields } from "@stackone/stackone-client-ts/funcs/actionsRpcActionSyncedQueryableFields.js";

// Use `StackOneCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const stackOne = new StackOneCore({
  security: {
    password: "",
    username: "",
  },
});

async function run() {
  const res = await actionsRpcActionSyncedQueryableFields(stackOne, {
    actionsRpcSyncedQueryableFieldsRequestDto: {
      action: "hris_list_employees",
    },
    xAccountId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("actionsRpcActionSyncedQueryableFields failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.StackoneRpcActionSyncedQueryableFieldsRequest](../../sdk/models/operations/stackonerpcactionsyncedqueryablefieldsrequest.md)                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.StackoneRpcActionSyncedQueryableFieldsResponse](../../sdk/models/operations/stackonerpcactionsyncedqueryablefieldsresponse.md)\>**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.BadRequestResponse          | 400                                | application/json                   |
| errors.UnauthorizedResponse        | 401                                | application/json                   |
| errors.ForbiddenResponse           | 403                                | application/json                   |
| errors.NotFoundResponse            | 404                                | application/json                   |
| errors.RequestTimedOutResponse     | 408                                | application/json                   |
| errors.ConflictResponse            | 409                                | application/json                   |
| errors.PreconditionFailedResponse  | 412                                | application/json                   |
| errors.UnprocessableEntityResponse | 422                                | application/json                   |
| errors.TooManyRequestsResponse     | 429                                | application/json                   |
| errors.InternalServerErrorResponse | 500                                | application/json                   |
| errors.NotImplementedResponse      | 501                                | application/json                   |
| errors.BadGatewayResponse          | 502                                | application/json                   |
| errors.SDKError                    | 4XX, 5XX                           | \*/\*                              |

## searchActions

Ranks the project's connector actions by how closely they match a natural-language query, so an agent can find the right action without reading the whole catalog.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="stackone_search_actions" method="post" path="/actions/search" -->
```typescript
import { StackOne } from "@stackone/stackone-client-ts";

const stackOne = new StackOne({
  security: {
    password: "",
    username: "",
  },
});

async function run() {
  const result = await stackOne.actions.searchActions({
    connector: "slack",
    connectorVersions: {
      "slack": [
        "1.2.0",
        "1.3.1",
      ],
      "hubspot": [
        "*",
      ],
    },
    query: "send a message",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { StackOneCore } from "@stackone/stackone-client-ts/core.js";
import { actionsSearchActions } from "@stackone/stackone-client-ts/funcs/actionsSearchActions.js";

// Use `StackOneCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const stackOne = new StackOneCore({
  security: {
    password: "",
    username: "",
  },
});

async function run() {
  const res = await actionsSearchActions(stackOne, {
    connector: "slack",
    connectorVersions: {
      "slack": [
        "1.2.0",
        "1.3.1",
      ],
      "hubspot": [
        "*",
      ],
    },
    query: "send a message",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("actionsSearchActions failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [shared.ActionSearchDto](../../sdk/models/shared/actionsearchdto.md)                                                                                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.StackoneSearchActionsResponse](../../sdk/models/operations/stackonesearchactionsresponse.md)\>**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| errors.BadRequestResponse          | 400                                | application/json                   |
| errors.UnauthorizedResponse        | 401                                | application/json                   |
| errors.ForbiddenResponse           | 403                                | application/json                   |
| errors.NotFoundResponse            | 404                                | application/json                   |
| errors.RequestTimedOutResponse     | 408                                | application/json                   |
| errors.ConflictResponse            | 409                                | application/json                   |
| errors.UnprocessableEntityResponse | 422                                | application/json                   |
| errors.TooManyRequestsResponse     | 429                                | application/json                   |
| errors.InternalServerErrorResponse | 500                                | application/json                   |
| errors.NotImplementedResponse      | 501                                | application/json                   |
| errors.BadGatewayResponse          | 502                                | application/json                   |
| errors.SDKError                    | 4XX, 5XX                           | \*/\*                              |