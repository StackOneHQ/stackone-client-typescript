# UnifiedLogsPaginated

## Example Usage

```typescript
import { UnifiedLogLogType, UnifiedLogsPaginated } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: UnifiedLogsPaginated = {
  data: [
    {
      accountId: "45355976281015164504",
      accountName: "Acme UK payroll",
      actingUser: {
        email: "jane.doe@example.com",
        id: "user_2bc4d6e8",
        name: "Jane Doe",
      },
      actingUserId: "user_2bc4d6e8",
      action: "list",
      agentId: "agent-123",
      authId: "auth-123",
      authType: "API_KEY",
      childResource: "time-off",
      connector: {
        categories: [
          "hris",
        ],
        key: "workday",
        logoUrl: "https://app.stackone.com/logos/workday.png",
        name: "Workday",
        owner: "stackone",
        version: "1.0.0",
      },
      connectorKey: "workday",
      connectorOwner: "stackone",
      connectorProfileId: "profile-123",
      connectorVersion: "1.0.0",
      duration: 356,
      durationMs: 356,
      endTime: new Date("2021-01-01T00:00:00Z"),
      eventTime: new Date("2021-01-01T00:00:00Z"),
      httpMethod: "GET",
      ipAddress: "192.168.1.1",
      isBackground: false,
      isWorker: false,
      logId: "adbf752f-6457-4ddd-89b3-98ae2252b83b",
      logType: UnifiedLogLogType.Unified,
      mode: "production",
      originOwnerId: "owner-123",
      originOwnerName: "Test Owner",
      path: "/unified/hris/employees",
      projectId: "dev-project-68574",
      provider: "workday",
      requestId: "adbf752f-6457-4ddd-89b3-98ae2252b83b",
      resource: "employees",
      service: "hris",
      sessionId: "session-123",
      sourceId: "1234567890",
      sourceType: "DASHBOARD",
      sourceValue: "ACCOUNT_TESTER",
      startTime: new Date("2021-01-01T00:00:00Z"),
      status: 200,
      statusCode: 200,
      streamType: "HTTP",
      subResource: "documents",
      success: true,
      transportType: "HTTP",
      url: "https://api.stackone.com/unified/hris/employees",
      userAgent: "Mozilla/5.0",
    },
  ],
  page: 1,
  pageSize: 25,
  total: 100,
};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     | Example                                                         |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `data`                                                          | [shared.UnifiedLog](../../../sdk/models/shared/unifiedlog.md)[] | :heavy_check_mark:                                              | The list of unified logs                                        |                                                                 |
| `page`                                                          | *number*                                                        | :heavy_check_mark:                                              | The page number returned                                        | 1                                                               |
| `pageSize`                                                      | *number*                                                        | :heavy_check_mark:                                              | The number of results per page                                  | 25                                                              |
| `total`                                                         | *number*                                                        | :heavy_check_mark:                                              | Total number of logs matching the filters                       | 100                                                             |