# ListProgramApplicationsDefaultPayoutMethod

The partner's default payout method. Connect: Bank account payouts via Stripe Connect; Stablecoin: USDC payouts directly to a crypto wallet; PayPal: Payouts via PayPal

## Example Usage

```ruby
require "dub"

value = ListProgramApplicationsDefaultPayoutMethod::CONNECT

# Open enum: use .deserialize() to create instances from custom string values
custom = ListProgramApplicationsDefaultPayoutMethod.deserialize("custom_value")
```


## Values

| Name         | Value        |
| ------------ | ------------ |
| `CONNECT`    | connect      |
| `STABLECOIN` | stablecoin   |
| `PAYPAL`     | paypal       |
| `TREMENDOUS` | tremendous   |
| `WIRE`       | wire         |