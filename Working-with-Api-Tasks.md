# Working with Api Tasks

Requests to the new API can fall into one of two general types: _synchronous_ and _asynchronous_.

## Synchronous Requests

In a synchronous request, the request is processed in full and a response is returned directly.

For example, all GET requests (such as `GET cloud-account/12345` or `GET api-token`) are synchronous, and the Api response will use http status 200 "OK" and contain the actual information you're asking for.

## Asynchronous Requests

In an asynchronous request, the request causes an _api task_ to be created and processed later, and the response will include information about that api task.

For example, nearly all non-GET requests (such as `POST ssh-key` or `DELETE api-token/6789`) are asynchronous, and the Api response will use the http status 202 "Accepted" to indicate that it's recieved your instructions and begun working on them.

Note, while "Accepted" means your request seems to be correct, it does not guarantee the task will be completed successfuly. You need to check on the result once it's done. Progress can be monitored in two ways: by _polling_ the api-task endpoint, or by subscribing to _websocket notifications_.

### Polling

A 202 "Accepted" response looks something like this:
```
HTTP/1.1 202 Accepted
Server: nginx
Date: Tue, 16 Jul 2019 12:51:27 GMT
Content-Type: application/json;charset=utf-8
Content-Length: 168
X-Powered-By: PHP/7.2.15
Location: /v1/task/abcdef12-3456-0789-0abc-def123456789
NocWorx-Api-Version: 0.2.0
Served-By: nwdev-web01-int

{
  "id": 1234,
  "identity": "cloud-account:set-newrelic-key (pending)",
  "metadata": {
    "scope": "api-task",
    "uri": "/v1/task/abcdef12-3456-0789-0abc-def123456789/"
  }
}
```

Note the `Location` header, which indicates you should see another URL for the result. This is the endpoint to poll (note this URL is also found in the task's `metadata.uri`). The response will describe the api task and its current state:
```
{
  "id": 1234,
  "identity": "cloud-account:set-newrelic-key (success)",
  "status": "success",
  "action": "cloud-account:set-newrelic-key",
  "api_version": "0.2.0",
  "errors": [],
  "input": {
    "id": 5678,
    "key": "abcdef1234567890abcdef1234567890abcdef12"
  },
  "metadata": {
    "scope": "api-task",
    "uri": "/v1/task/abcdef12-3456-0789-0abc-def123456789/"
  },
  "request_date": 1573060692,
  "resolved_date": 1573060731,
  "resource": {
    "id": 5678,
    "identity": "example.com",
    "metadata": {
      "scope": "virt-guest-cloudaccount",
      "uri": "/v1/cloud-account/5678/"
    }
  },
  "staff_user": null,
  "user": {
    "id": 98765,
    "identity": "Example User - user@nocworx.com",
    "metadata": {
      "scope": "user",
      "uri": "/v1/user/98765/"
    }
  },
  "uuid": "abcdef12-3456-0789-0abc-def123456789"
}
```

The api task's `status` will indicate its progress:
  - "pending": work has not yet begun.
  - "processing": work is still ongoing.
  - "rejected": the task has failed due to bad inputs (e.g., choosing a mismatched or disallowed package), or to failed prerequisites (choosing a valid cloud, but the cloud happens to be in maintenance mode).
  - "failure": the task has failed due to an internal error.
  - "success": the task completed successfully.

The api task's `resource` describes the resource (if any) that the task is operating on. You can use the `resource.metadata.uri` to GET more details about its current state. Note that in some cases (e.g., while processing the creation of a new resource), the `resource` may be `null`.

### Websocket Notifications

The portal website subscribes to all notifications that are applicable to the logged-in user, which includes api-task progress. These notifications will be labeled "api-task:update" and look something like this:
```
[
  "user:12345",
  {
    "event": "api-task:update",
    "data":
    {
      "task_id": 678,
      "uuid": "f5e7a4cb-b749-0814-850c-2704ff71cd98",
      "action": "cloud-account:set-newrelic-key",
      "request_date": 1573764863,
      "api_version": "0.2.0",
      "entry_point": "",
      "status": "success",
      "resolved_date": 1573764904,
      "agent_id": 0,
      "user_id": 12345,
      "client_id": 98765,
      "errors_json": "",
      "resource_scope": "virt-guest-cloudaccount",
      "resource_id": 1234,
      "id": 678,
      "identity": "cloud-account:set-newrelic-key (success)",
      "is_real": true,
      "meta": { "scope": "api-task" }
    }
  }
]
```

The specifics of the update are found in the event `data` object. Some items of interest:

- `action`: this is the action that the task performs. it is generally in the form `{resource type}:{action}`, e.g., `cloud-server:reboot`.
- `status`: this indicates the progress of the api task; one of the statuses described above.
- `resource_scope`: the type of resource the task operates on. note, this is nocworx's "event scope," not the api's "resource name." these are often the same, but vary in some cases (e.g., the api says "cloud-account" where nocworx says "virt-guest-cloud").
- `resource_id`: the system id of the resource the task operates on.

How you find the right notification depends on what you're interested in. If you want:

- a specific api task (e.g., you're waiting for a task you triggered to complete):

  match against the task's `uuid`.

- a certain type of api task (e.g., you want to know when letsencrypt has been enabled):

  match against the task's `action`.

- api tasks with a certain status (e.g., you want to know about any task that fails):

  match against the task's `status`.

- api tasks with a certain type of resource (e.g., you want to know if any tasks are performed on any cloud-account):

  match against the task's `resource_scope`.
