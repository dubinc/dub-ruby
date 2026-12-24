# Provider

## Example Usage

```ruby
require "dub"

value = Provider::STRIPE

# Open enum: use .deserialize() to create instances from custom string values
custom = Provider.deserialize("custom_value")
```


## Values

| Name      | Value     |
| --------- | --------- |
| `STRIPE`  | stripe    |
| `SHOPIFY` | shopify   |
| `CUSTOM`  | custom    |