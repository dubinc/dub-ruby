# ProgramApplicationCreatedEventNetworkStatus

The partner's network status on Dub.

## Example Usage

```ruby
require "dub"

value = ProgramApplicationCreatedEventNetworkStatus::DRAFT

# Open enum: use .deserialize() to create instances from custom string values
custom = ProgramApplicationCreatedEventNetworkStatus.deserialize("custom_value")
```


## Values

| Name        | Value       |
| ----------- | ----------- |
| `DRAFT`     | draft       |
| `SUBMITTED` | submitted   |
| `APPROVED`  | approved    |
| `REJECTED`  | rejected    |
| `TRUSTED`   | trusted     |
| `BANNED`    | banned      |