# Telegram ID to Username API | TG Validator

Look up the current username for a numeric Telegram user ID. Charged only for IDs that return a username. This is the official TG Validator example repository for synchronous single and multi checks (up to 100 IDs per request) and asynchronous bulk file tasks, with runnable clients in seven languages.

- **API documentation:** https://tgvalidator.com/api-docs
- **API base URL:** `https://api.tgvalidator.com`
- **Authentication:** `X-API-Key` header
- **Get an API key:** https://tgvalidator.com/register?utm_source=github&utm_medium=referral&utm_campaign=tgvalidator_telegram-id-to-username-api
- **Pricing:** https://tgvalidator.com/pricing

Use a numeric Telegram user ID. The result is the latest username on file without @. A completed lookup with an empty `username` is unbilled. For a list, `exists: false` means no result was determined.

## Products in this repository

| Product | Code | How it runs | Input | Product page |
|---|---|---|---|---|
| Telegram ID to Username | `tg_id_to_username` | Synchronous (single or multi) | numeric Telegram user ID | https://tgvalidator.com/products/tg_id_to_username |
| Telegram Bulk ID to Username | `tg_id_to_username_batch` | Bulk file task | numeric Telegram user ID | https://tgvalidator.com/products/tg_id_to_username |

## Telegram ID to Username (`tg_id_to_username`)

Look up the current username for a numeric Telegram user ID. Charged only for IDs that return a username.

### Single check — `POST /api/v1/check`

```bash
curl -X POST "https://api.tgvalidator.com/api/v1/check" \
  -H "X-API-Key: sk_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{ "service_type": "tg_id_to_username", "identifier": "123456789" }'
```

**Username found**

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "tg_id_to_username",
    "identifier": "123456789",
    "username": "example_user"
  }
}
```

**No username on file**

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "tg_id_to_username",
    "identifier": "987654321",
    "username": ""
  }
}
```

| Field | Type | Description |
|---|---|---|
| `username` | string | The latest Telegram username on file for the ID, without the @. Empty when not found. |

### Multi check — `POST /api/v1/batch-check`

Send 1–100 IDs with one `service_type`. Results keep the input order and each item is billed on its own.

```bash
curl -X POST "https://api.tgvalidator.com/api/v1/batch-check" \
  -H "X-API-Key: sk_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{ "service_type": "tg_id_to_username", "identifiers": ["123456789", "987654321", "12345"] }'
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "tg_id_to_username",
    "total": 3,
    "succeeded": 2,
    "failed": 1,
    "results": [
      {
        "identifier": "123456789",
        "exists": true,
        "username": "example_user"
      },
      {
        "identifier": "987654321",
        "exists": true,
        "username": ""
      },
      {
        "identifier": "12345",
        "exists": false
      }
    ]
  }
}
```

| Field | Type | Description |
|---|---|---|
| `exists` | boolean | Whether this ID produced a result. false means the format was invalid, the result was undetermined, or the check failed; when false, none of the fields below are present. |
| `username` | string | The latest Telegram username on file for the ID, without the @. Empty when not found. |

`exists: false` means the item has no result (invalid format, undetermined or failed). Never read it as a negative answer.

## Telegram Bulk ID to Username (`tg_id_to_username_batch`)

Upload numeric Telegram user IDs and get the current username for each. Charged only for IDs that return a username.

| Code | Entries per task | Minimum billable |
|---|---|---|
| `tg_id_to_username_batch` | 1–500,000 | 0 |

When a task has billable results, at least the minimum billable count is charged (0 = only the billable results). A task with no billable results is refunded in full.

### Submit a task — `POST /api/v1/bulk-tasks`

```bash
curl -X POST "https://api.tgvalidator.com/api/v1/bulk-tasks" \
  -H "X-API-Key: sk_your_api_key" \
  -F service_type=tg_id_to_username_batch \
  -F file=@user_ids.txt
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "id": "3f9c2a7d8e4b4c1a9f0e6b2d5c8a7e13",
    "product": "tg_id_to_username_batch",
    "status": "processing",
    "submitted_lines": 104,
    "total": 104,
    "invalid_cnt": 0,
    "no_code_cnt": 0,
    "other_country_cnt": 0,
    "duplicate_cnt": 0,
    "preparing": true,
    "created_at": "2026-09-08T09:30:00Z"
  }
}
```

### Check the task — `GET /api/v1/bulk-tasks/{id}`

```bash
curl "https://api.tgvalidator.com/api/v1/bulk-tasks/TASK_ID" \
  -H "X-API-Key: sk_your_api_key"
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "id": "3f9c2a7d8e4b4c1a9f0e6b2d5c8a7e13",
    "product": "tg_id_to_username_batch",
    "status": "success",
    "submitted_lines": 104,
    "total": 100,
    "invalid_cnt": 3,
    "no_code_cnt": 0,
    "other_country_cnt": 0,
    "duplicate_cnt": 1,
    "preparing": false,
    "success_cnt": 99,
    "failure_cnt": 1,
    "result_url": "https://…/result.csv",
    "created_at": "2026-09-08T09:30:00Z"
  }
}
```

`status` is `processing`, `success` or `failed`. Poll no more often than every 30 seconds; when it is `success`, download `result_url`.

**Result columns**

| Column | Example | Description |
|---|---|---|
| `identifier` | 123456789 | The submitted numeric Telegram user ID, without leading zeros (e.g. 123456789). |
| `username` | example_user | The latest Telegram username on file for the ID, without the @. Empty when not found. |

## Limits, timeouts and errors

- **5 requests in flight per user.** Single and multi checks share this limit; a multi request counts as one request. Only one multi check per account runs at a time.
- **Timeouts:** 60 seconds for a single check, 300 seconds for a multi check. A timed-out multi check fails as a whole and is refunded in full.
- Undetermined results return HTTP `422` with code `42200` and are not charged.
- **Bulk files:** `.txt` or `.csv`, one identifier per line, up to 20 MB. An optional `Idempotency-Key` header (up to 128 characters) returns the original task when a submit is replayed.
- Unused reserved balance is refunded when a task settles.
- `GET /api/v1/balance` returns the balance in USD micros (`data.balance_micros`, 1,000,000 = USD 1).

| Code | Meaning |
|---|---|
| `40000` | Unsupported service type or conflicting request fields |
| `40001` | Invalid JSON body |
| `40002` | Invalid ID |
| `40100` | Missing or invalid API key |
| `40200` | Insufficient balance |
| `42200` | The ID could not be determined at this time; no data, not charged |
| `42900` | A usage quota is exhausted, or there are too many unfinished orders |
| `42901` | All five in-flight slots are busy, or a multi check is already running; not charged, honor `Retry-After` |
| `50303` | At capacity right now; not charged, retry after `Retry-After` seconds |
| `50400` | Did not finish within its timeout; not charged |
| `50300` | Validation service maintenance |

Do not blindly repeat a request after an uncertain client-side timeout; check your balance or task first.

## Runnable examples in seven languages

The default remains `MODE=bulk`. Use `MODE=single` with `IDENTIFIER` or `MODE=batch` with comma-separated `IDENTIFIERS`. Leave `SERVICE_TYPE` unset for automatic mode selection. Use only authorized IDs.

Every client reads the key from `TGVALIDATOR_API_KEY` and supports `MODE` = `single`, `batch`, `bulk`.

| Language | Folder | Run |
|---|---|---|
| Python | [`examples/python`](examples/python) | `python3 client.py` |
| Node.js | [`examples/nodejs`](examples/nodejs) | `node client.js` |
| Go | [`examples/go`](examples/go) | `go run .` |
| Java | [`examples/java`](examples/java) | `java Client.java` |
| C# | [`examples/csharp`](examples/csharp) | `dotnet run` |
| PHP | [`examples/php`](examples/php) | `php client.php` |
| Shell / curl | [`examples/shell`](examples/shell) | `./client.sh` |

`examples/user_ids.txt` contains illustrative IDs that only show the file format. Use your own authorized list.

## Frequently asked questions

### Does `exists: false` mean the account does not exist?

No. In a multi check it means that item produced no result. A completed lookup can also return an empty username.

### What does the minimum billable count mean?

If a task has billable results, at least the product's minimum is charged. A task with no billable results is refunded in full.

### Where is the price?

See the [TG Validator pricing page](https://tgvalidator.com/pricing). This repository does not hard-code prices.

## Official resources and responsible use

- Documentation: https://tgvalidator.com/api-docs
- Registration: https://tgvalidator.com/register?utm_source=github&utm_medium=referral&utm_campaign=tgvalidator_telegram-id-to-username-api
- Pricing: https://tgvalidator.com/pricing
- OpenAPI contract: [`openapi.yaml`](openapi.yaml) · Machine-readable facts: [`product.json`](product.json) · [`llms.txt`](llms.txt)
- License: [MIT](LICENSE) for the sample code

Process only identifiers you are authorized to check and follow applicable privacy laws and platform terms. Telegram and related marks belong to their owners; no affiliation or endorsement is implied.

---

*Last reviewed: 2026-12-14 · Maintained by TG Validator.*
