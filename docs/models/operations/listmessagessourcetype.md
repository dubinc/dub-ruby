# ListMessagesSourceType

Whether your program or the partner sent the message.

## Example Usage

```ruby
require "dub"

value = ListMessagesSourceType::PROGRAM

# Open enum: use .deserialize() to create instances from custom string values
custom = ListMessagesSourceType.deserialize("custom_value")
```


## Values

| Name      | Value     |
| --------- | --------- |
| `PROGRAM` | program   |
| `PARTNER` | partner   |