# ListCommissionsStatus

The current status of the commission.

## Example Usage

```ruby
require "dub"

value = ListCommissionsStatus::PENDING

# Open enum: use .deserialize() to create instances from custom string values
custom = ListCommissionsStatus.deserialize("custom_value")
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `PENDING`   | pending     |
| `PROCESSED` | processed   |
| `PAID`      | paid        |
| `REFUNDED`  | refunded    |
| `DUPLICATE` | duplicate   |
| `FRAUD`     | fraud       |
| `CANCELED`  | canceled    |
| `HOLD`      | hold        |