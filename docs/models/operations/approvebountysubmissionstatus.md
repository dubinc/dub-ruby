# ApproveBountySubmissionStatus

The status of the submission

## Example Usage

```ruby
require "dub"

value = ApproveBountySubmissionStatus::DRAFT

# Open enum: use .deserialize() to create instances from custom string values
custom = ApproveBountySubmissionStatus.deserialize("custom_value")
```


## Values

| Name                 | Value                |
| -------------------- | -------------------- |
| `DRAFT`              | draft                |
| `SUBMITTED`          | submitted            |
| `APPROVED`           | approved             |
| `REJECTED`           | rejected             |
| `PARTIALLY_APPROVED` | partiallyApproved    |