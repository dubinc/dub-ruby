# Method

## Example Usage

```ruby
require "dub"

value = Method::CONNECT

# Open enum: use .deserialize() to create instances from custom string values
custom = Method.deserialize("custom_value")
```


## Values

| Name         | Value        |
| ------------ | ------------ |
| `CONNECT`    | connect      |
| `STABLECOIN` | stablecoin   |
| `PAYPAL`     | paypal       |
| `TREMENDOUS` | tremendous   |
| `WIRE`       | wire         |