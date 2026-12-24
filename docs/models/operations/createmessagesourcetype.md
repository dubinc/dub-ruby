# CreateMessageSourceType

Whether your program or the partner sent the message.

## Example Usage

```ruby
require "dub"

value = CreateMessageSourceType::PROGRAM

# Open enum: use .deserialize() to create instances from custom string values
custom = CreateMessageSourceType.deserialize("custom_value")
```


## Values

| Name      | Value     |
| --------- | --------- |
| `PROGRAM` | program   |
| `PARTNER` | partner   |