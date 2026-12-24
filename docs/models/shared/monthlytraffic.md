# MonthlyTraffic

The partner's monthly traffic.

## Example Usage

```ruby
require "dub"

value = MonthlyTraffic::ZERO_TO_ONE_THOUSAND

# Open enum: use .deserialize() to create instances from custom string values
custom = MonthlyTraffic.deserialize("custom_value")
```


## Values

| Name                                     | Value                                    |
| ---------------------------------------- | ---------------------------------------- |
| `ZERO_TO_ONE_THOUSAND`                   | ZeroToOneThousand                        |
| `ONE_THOUSAND_TO_TEN_THOUSAND`           | OneThousandToTenThousand                 |
| `TEN_THOUSAND_TO_FIFTY_THOUSAND`         | TenThousandToFiftyThousand               |
| `FIFTY_THOUSAND_TO_ONE_HUNDRED_THOUSAND` | FiftyThousandToOneHundredThousand        |
| `ONE_HUNDRED_THOUSAND_PLUS`              | OneHundredThousandPlus                   |