# IdentityVerificationStatus

The partner's identity verification status. Null means not yet initiated.

## Example Usage

```ruby
require "dub"

value = IdentityVerificationStatus::STARTED

# Open enum: use .deserialize() to create instances from custom string values
custom = IdentityVerificationStatus.deserialize("custom_value")
```


## Values

| Name                     | Value                    |
| ------------------------ | ------------------------ |
| `STARTED`                | started                  |
| `SUBMITTED`              | submitted                |
| `APPROVED`               | approved                 |
| `DECLINED`               | declined                 |
| `RESUBMISSION_REQUESTED` | resubmissionRequested    |
| `EXPIRED`                | expired                  |
| `ABANDONED`              | abandoned                |
| `REVIEW`                 | review                   |