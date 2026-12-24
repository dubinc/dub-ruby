# AccessLevel

The workspace-level access level settings for the folder. Default is `write` which allows full access to the folder for all team members. The other options are `read` (view-only access) and `null` (no access) and are only available on Business plans and above.

## Example Usage

```ruby
require "dub"

value = AccessLevel::WRITE

# Open enum: use .deserialize() to create instances from custom string values
custom = AccessLevel.deserialize("custom_value")
```


## Values

| Name    | Value   |
| ------- | ------- |
| `WRITE` | write   |
| `READ`  | read    |