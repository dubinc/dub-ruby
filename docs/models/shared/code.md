# Code

The error code.

## Example Usage

```ruby
require "dub"

value = Code::BAD_REQUEST

# Open enum: use .deserialize() to create instances from custom string values
custom = Code.deserialize("custom_value")
```


## Values

| Name                    | Value                   |
| ----------------------- | ----------------------- |
| `BAD_REQUEST`           | bad_request             |
| `UNAUTHORIZED`          | unauthorized            |
| `FORBIDDEN`             | forbidden               |
| `EXCEEDED_LIMIT`        | exceeded_limit          |
| `NOT_FOUND`             | not_found               |
| `CONFLICT`              | conflict                |
| `INVITE_PENDING`        | invite_pending          |
| `INVITE_EXPIRED`        | invite_expired          |
| `UNPROCESSABLE_ENTITY`  | unprocessable_entity    |
| `RATE_LIMIT_EXCEEDED`   | rate_limit_exceeded     |
| `INTERNAL_SERVER_ERROR` | internal_server_error   |
| `SERVICE_UNAVAILABLE`   | service_unavailable     |