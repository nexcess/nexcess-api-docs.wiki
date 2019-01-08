-----
### **ATTENTION: The demo has changed servers.**
Please use `https://portal.ux1.nxswd.net/api` as the base URL for API requests. 

Requests made to `https://portal.aavila.nxswd.net/api` will soon stop working.

-----

These are the endpoints documented for the NocWorx `/api`. Each Endpoint documents the VERBS it will accept, the parameters (if any) that it will accept, and the payloads it will return for both success and failure.

- [Log In](#log-in)
- [Show Invoice](#show-invoice)
- [List Invoices](#list-invoices)

Currently, the API returns a number of headers that will not be included in the released version. This is due to server environment where the demo is currently hosted. The final list of response headers has not yet been finalized, but will be added to this document as decisions are made.

For the time being, the following response headers should be expected to be reliable:

- Date
- Content-Type
- Content-Length
- NocWorx-Api-Version

and the following response headers should be expected to go away (ignore them):

- Strict-Transport-Security
- X-Frame-Options
- Content-Security-Policy
- X-XSS-Protection
- X-Content-Type-Options
- Referrer-Policy

## Log In

### `POST /v1/login`
This is the endpoint for logging into the system. The parameters are a user name and password and the payload includes a limited time bearer token that can be used to access other endpoints in the system.

#### Example

```
curl -i -X POST https://portal.ux1.nxswd.net/api/v1/login \
  -H "Content-type: application/json" \
  -H "Accept: application/json" \
  -d "{"username":"sandra@box.example.com","password":"KlaatuBaradaNikto"}"
```

#### Parameters

|Name|Type|Description|
|----|----|-----------|
|`username`|String|user's registered email address|
|`password`|string|user's password|

#### Payloads

**Success - 200**
```
{
  "authorization": <string>,
  "client": { "id": <int>, "identity": <string> },
  "user": { "id": <int>, "identity": <string> }
}
```

**Failure - 401**
```
{ "message": "Not Authorized" }
```

## Show Invoice

### `GET /v1/invoice/{id}`
This endpoint will return a specific invoice.  Currently, invoices 200-327 exist; all other `id`s will return a 404 Not Found.

#### Example

```
curl -i https://portal.ux1.nxswd.net/api/v1/invoice/203 \
  -H "Content-type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer asdf123ghjk.qwer456tyui789opl00zxcvbnm.qazwsxc449vs8sdgv"
```

#### Parameters

|Name|Type|Description|
|----|----|-----------|
|`id`|Integer|The ID of the invoice to retrieve|


#### Payloads

**Success - 200**

```
{
  "id": <int>,
  "identity": <string>,
  "purchase_order_number": <string> client's po#,
  "status": <string> paid|unpaid|cancelled,
  "bill_from": {
    "name": <string>,
    "email": <string>,
    "address1": <string>,
    "address2": <string>,
    "city": <string>,
    "state": <string>,
    "zip": <string>,
    "country": <string>
  },
  "bill_to": {
    "name": <string>,
    "email": <string>,
    "address1": <string>,
    "address2": <string>,
    "city": <string>,
    "state": <string>,
    "zip": <string>,
    "country": <string>
  },
  "invoice_date": <int> unixtime,
  "total": <decimal> invoice total in USD,
  "due_date": <int> unixtime,
  "due": <decimal> total due in USD (i.e., less payments),
  "is_payable": <bool>,
  "paid_date": <int|null> unixtime,
  "line_items": [
    {
      "id": <int>,
      "type": <string> item|comment,
      "description": <string>,
      "price": <decimal|null> cost in USD to thousandths of a cent (null for type=comment),
      "quantity": <int|null> qty (null for type=comment),
      "total": <decimal|null> total in USD to thousandths of a cent (null for type=comment)
    },
    ... more ...
  ],
  "client": { "id": <int>, "identity": <string> },
  "order": { "id": <int>, "identity": <string> } (or null if no related order),
  "note": <string>
}
```

**Failure - 401**

This will be returned if the invoice requested does not belong to the account that holds the bearer token.
```
{ "message": "Not Authorized" }
```

**Failure - 404**

```
{ "message": "Not Found" }
```


## List Invoices

### `GET /v1/invoice`

This endpoint will return a paginated list of invoices belonging to the account that holds the bearer token.  The demo client has 127 invoices which may be sorted ascending/descending by field name.

### Example

```
curl -i "https://portal.ux1.nxswd.net/api/v1/invoice?pageSize=25&page=1" \
  -H "Content-type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer asdf123ghjk.qwer456tyui789opl00zxcvbnm.qazwsxc449vs8sdgv"
```
```
curl -i "https://portal.ux1.nxswd.net/api/v1/invoice?pageSize=25&page=1&sort=DESC" \
  -H "Content-type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer asdf123ghjk.qwer456tyui789opl00zxcvbnm.qazwsxc449vs8sdgv"
```
```
curl -i "https://portal.ux1.nxswd.net/api/v1/invoice?pageSize=25&page=1&sort=DESC&sortBy=due" \
  -H "Content-type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer asdf123ghjk.qwer456tyui789opl00zxcvbnm.qazwsxc449vs8sdgv"
```

#### Parameters

|Name|Type|Description|
|----|----|-----------|
|`sort`|String|Sort direction: one of `ASC`(default)\|`DESC`|
|`sortBy`|String|Name of field to sort by: one of `id`(default)\|`identity`\|`status`\|`invoice_date`\|`total`\|`due_date`\|`due`.|
|`page`|Integer|Pagination offset (defaults to `1`)|
|`pageSize`|Integer|Number of results to include per page (defaults to `25`)|

### Payloads

**Success - 200**
```
Content-range: items <int first>-<int last>/<int total>
```
```
[
  {
    "id": <int>,
    "identity": <string>,
    "status": <string>,
    "invoice_date": <int> unixtime,
    "total": <decimal> invoice total in USD,
    "due_date": <int> unixtime,
    "due": <decimal> total due in USD
  },
  ... more ...
]
```

**Failure - 401** 
```
{ "message": "Not Authorized" }
```