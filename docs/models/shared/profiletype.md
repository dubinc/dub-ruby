# ProfileType

The partner's profile type on Dub.

## Example Usage

```ruby
require "dub"

value = ProfileType::INDIVIDUAL

# Open enum: use .deserialize() to create instances from custom string values
custom = ProfileType.deserialize("custom_value")
```


## Values

| Name         | Value        |
| ------------ | ------------ |
| `INDIVIDUAL` | individual   |
| `COMPANY`    | company      |