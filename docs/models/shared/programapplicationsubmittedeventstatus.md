# ProgramApplicationSubmittedEventStatus

The status of the partner's enrollment in the program.

## Example Usage

```ruby
require "dub"

value = ProgramApplicationSubmittedEventStatus::PENDING

# Open enum: use .deserialize() to create instances from custom string values
custom = ProgramApplicationSubmittedEventStatus.deserialize("custom_value")
```


## Values

| Name          | Value         |
| ------------- | ------------- |
| `PENDING`     | pending       |
| `APPROVED`    | approved      |
| `REJECTED`    | rejected      |
| `INVITED`     | invited       |
| `DECLINED`    | declined      |
| `DEACTIVATED` | deactivated   |
| `BANNED`      | banned        |
| `ARCHIVED`    | archived      |