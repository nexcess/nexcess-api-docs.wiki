Requests to the new API can fall into one of two general types: _synchronous_ and _asynchronous_.

## Synchronous Requests

In a synchronous request, the request is processed in full and a response is returned directly.

For example, all GET requests (such as `GET cloud-account/12345` or `GET api-token`) are synchronous, and the Api response will use http status 200 "OK" and contain the actual information you're asking for.

## Asynchronous Requests

In an asynchronous request, the request causes an _api task_ to be created and processed later, and the response will include information about that api task.

For example, nearly all non-GET requests (such as `POST ssh-key` or `DELETE api-token/6789`) are asynchronous, and the Api response will use the http status 202 "Accepted" to indicate that it's received your instructions and begun working on them.

Note, while "Accepted" means your request seems to be reasonable and correct, it does not guarantee the task will be completed successfully. **You need to check on the result once it's done.** Progress can be monitored in several ways: by [_polling_](#polling) the api-task endpoint, by defining a [_webhook_](#webhooks), or by subscribing to [_websocket notifications_](#websocket-notifications).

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

Note the `Location` header, which indicates you should see another URL for the result. This is the endpoint to poll (note this URL is also found in the payload's `$.metadata.uri`). The response will describe the api task and its current state:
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

The api task's `$.status` will indicate its progress:
  - "pending": work has not yet begun.
  - "processing": work is still ongoing.
  - "rejected": the task has failed due to bad inputs (e.g., choosing a mismatched or disallowed package), or to failed prerequisites (choosing a valid cloud, but the cloud happens to be in maintenance mode).
  - "failure": the task has failed due to an internal error.
  - "success": the task completed successfully.

The api task's `$.resource` describes the resource (if any) that the task is operating on. You can use the `$.resource.metadata.uri` to GET more details about its current state. Note that in some cases (e.g., while processing the creation of a new resource), the `resource` may be `null`.

### Webhooks

Since version 0.5.0, all queued Api Tasks (all endpoints that return 202 Accepted) support user-defined "webhooks," or HTTP POST callbacks. When the api task is completed, a POST request is sent to the webhook URL, providing information about how the task was resolved. To define a webhook, pass the following input(s) along with the initial request:

- string `_webhook[url]` (required): The fully-qualified URL the webhook should POST to. Currently, only https is supported.
- string `_webhook[auth][type]` (optional): One of `basic`|`digest`|`bearer`.
- string `_webhook[auth][username]` (required if webhook.auth.type=basic,digest): Username.
- string `_webhook[auth][password]` (required if webhook.auth.type=basic,digest): Password.
- string `_webhook[auth][token]` (required if webhook.auth.type=bearer): Bearer token.
- string `_webhook[type]` (optional): The desired content-type; one of `json` (application/json (default)), `form_params` (application/x-www-form-urlencoded), or `multipart` (multipart/form-data). Note that the choice of format does have an impact on the data received. For example, using x-www-form-urlencoded, boolean fields will be encoded as `"0"`/`"1"` instead of as `true`/`false`. For best results, **always using `json` is strongly recommended.**
- array `_webhook[user_data]` (optional): Arbitrary, user-defined data to be returned as-is with the webhook. Scalar data will be wrapped in an array, but the api does not care about or process/store this data in any other way.

Clients may also store Webhooks for regular use (@see webhook:add). Stored Webhooks may "listen" for specific resources:actions, or be invoked by name:
- string `_webhook[name]` (optional): Name of the stored Webhook to invoke.

When the task completes, if a webhook URL was provided, the Api will send a payload with three items:
- `api_task`: A summary of the api task. This is the same payload as delivered with the initial 202 "Accepted" response, but the status will be one of `success`|`rejected`|`failure`.
- `resource`: A full description of the resource the task was operating on (if any). This is the same payload used for "show" responses - i.e., if you made a GET request for the resource.
- `user_data`: The data that was provided via `_webhook[user_data]` (if any), unmodified.

If the Api is unable to perform the webhook - for example, if the webhook url was invalid, unreachable, or returned an error response - then the error will be logged on the api task. **The webhook will not be retried.** Note this means you may wish to track your requests and follow up on those that do not POST back to your defined webhooks.

### Websocket Notifications

> Note, websocket notifications are intended for internal use by the customer portal. They're not convenient for general client use, and are NOT guaranteed to remain stable or available.  ; )

The portal website subscribes to all notifications that are applicable to the logged-in user, which includes api-task progress. These notifications will be labeled "api-task:update" and look something like this:
```
[
  "user:12345",
  {
    "event": "api-task:update",
    "data":
    {
      "task_id": 1234,
      "uuid": "abcdef12-3456-0789-0abc-def123456789",
      "action": "cloud-account:set-newrelic-key",
      "request_date": 1573764863,
      "api_version": "0.2.0",
      "entry_point": "",
      "status": "success",
      "resolved_date": 1573764904,
      "agent_id": 0,
      "user_id": 98765,
      "client_id": 23456,
      "errors_json": "",
      "resource_scope": "virt-guest-cloudaccount",
      "resource_id": 5678,
      "id": 1234,
      "identity": "cloud-account:set-newrelic-key (success)",
      "is_real": true,
      "meta": { "scope": "api-task" }
    }
  }
]
```

The specifics of the update are found in the event `$.1.data` object. Some items of interest:

- `action`: this is the action that the task performs.

  it is generally in the form `{resource type}:{action}`, e.g., `cloud-server:reboot`.
- `status`: this indicates the progress of the api task; one of the statuses described above.
- `resource_scope`: the type of resource the task operates on.

  note, this is nocworx's "event scope," not the api's "resource name." these are often the same, but vary in some cases (e.g., the api says "cloud-account" where nocworx says "virt-guest-cloud").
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
