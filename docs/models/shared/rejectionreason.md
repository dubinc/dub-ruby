# RejectionReason

Preset reason when the application was rejected.

## Example Usage

```ruby
require "dub"

value = RejectionReason::NEEDS_MORE_DETAIL

# Open enum: use .deserialize() to create instances from custom string values
custom = RejectionReason.deserialize("custom_value")
```


## Values

| Name                         | Value                        |
| ---------------------------- | ---------------------------- |
| `NEEDS_MORE_DETAIL`          | needsMoreDetail              |
| `DOES_NOT_MEET_REQUIREMENTS` | doesNotMeetRequirements      |
| `NOT_THE_RIGHT_FIT`          | notTheRightFit               |
| `OTHER`                      | other                        |