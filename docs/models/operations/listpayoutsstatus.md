# ListPayoutsStatus

## Example Usage

```ruby
require "dub"

value = ListPayoutsStatus::PENDING

# Open enum: use .deserialize() to create instances from custom string values
custom = ListPayoutsStatus.deserialize("custom_value")
```


## Values

| Name         | Value        |
| ------------ | ------------ |
| `PENDING`    | pending      |
| `PROCESSING` | processing   |
| `PROCESSED`  | processed    |
| `SENT`       | sent         |
| `COMPLETED`  | completed    |
| `FAILED`     | failed       |
| `CANCELED`   | canceled     |