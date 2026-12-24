# CommissionCreatedEventType

The type of commission. Can be `click`, `lead`, `sale`, `referral`, or `custom`.

## Example Usage

```ruby
require "dub"

value = CommissionCreatedEventType::CLICK

# Open enum: use .deserialize() to create instances from custom string values
custom = CommissionCreatedEventType.deserialize("custom_value")
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `CLICK`    | click      |
| `LEAD`     | lead       |
| `SALE`     | sale       |
| `REFERRAL` | referral   |
| `CUSTOM`   | custom     |