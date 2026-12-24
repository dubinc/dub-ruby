# ResponseBodyPaymentProcessor

The payment processor via which the sale was made.

## Example Usage

```ruby
require "dub"

value = ResponseBodyPaymentProcessor::STRIPE

# Open enum: use .deserialize() to create instances from custom string values
custom = ResponseBodyPaymentProcessor.deserialize("custom_value")
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `STRIPE`       | stripe         |
| `SHOPIFY`      | shopify        |
| `POLAR`        | polar          |
| `PADDLE`       | paddle         |
| `APPLE`        | apple          |
| `REVENUECAT`   | revenuecat     |
| `LEMONSQUEEZY` | lemonsqueezy   |
| `DUB`          | dub            |
| `CUSTOM`       | custom         |