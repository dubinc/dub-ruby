# CreatePartnerBannedReason

If the partner was banned from the program, this is the reason for the ban.

## Example Usage

```ruby
require "dub"

value = CreatePartnerBannedReason::TOS_VIOLATION

# Open enum: use .deserialize() to create instances from custom string values
custom = CreatePartnerBannedReason.deserialize("custom_value")
```


## Values

| Name                    | Value                   |
| ----------------------- | ----------------------- |
| `TOS_VIOLATION`         | tos_violation           |
| `INAPPROPRIATE_CONTENT` | inappropriate_content   |
| `FAKE_TRAFFIC`          | fake_traffic            |
| `FRAUD`                 | fraud                   |
| `SPAM`                  | spam                    |
| `BRAND_ABUSE`           | brand_abuse             |