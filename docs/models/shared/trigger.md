# Trigger

The type of trigger method: link click, QR scan, page view, deep link or direct attribution

## Example Usage

```ruby
require "dub"

value = Trigger::QR

# Open enum: use .deserialize() to create instances from custom string values
custom = Trigger.deserialize("custom_value")
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `QR`       | qr         |
| `LINK`     | link       |
| `PAGEVIEW` | pageview   |
| `DEEPLINK` | deeplink   |
| `DIRECT`   | direct     |