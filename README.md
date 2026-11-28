# Which merchant of record accepts sellers in my country?

An open, dated table showing which merchants of record (MoR) list sellers in 15 countries that Stripe Managed Payments does not list. It is for sellers who need a Lemon Squeezy alternative before Lemon Squeezy stops processing payments on 31 March 2027.

- `seller-countries.csv`: one row per country and provider, with the provider's own source page and the date it was read.
- Each cell is what the provider's own page says. First read on 23 November 2026 and checked a second time the same day; every cell re-read on 28 November 2026, with no change.
- Maintained by AgentaOS, which is one of the providers in the table. Always check the provider's own page before you choose.

| Country | AgentaOS | Stripe Managed Payments | Paddle | Polar | Dodo Payments | Creem |
|---|---|---|---|---|---|---|
| Serbia | Yes | Not listed | Yes | Yes | Yes | Yes |
| N. Macedonia | Yes | Not listed | Yes | Yes | Yes | Yes |
| Bosnia and Herzegovina | Yes, payout by Swift | Not listed | Yes | Yes | Yes | Yes |
| Albania | Yes | Not listed | Yes | Yes | Yes | Yes |
| Montenegro | Yes | Not listed | Yes | Not listed | Yes | Yes |
| Kosovo | Yes, individuals only, payout by Swift | Not listed | Yes | Not listed | Not listed | Yes |
| Turkey | Yes, payout by Swift | Not listed | Yes | Yes | Yes | Yes |
| Ukraine | Yes, payout by Swift; no payments from buyers in excluded regions | Not listed | Yes, except excluded regions | Not listed | Existing accounts only | Yes, except excluded regions; payout restrictions may apply |
| Moldova | Yes | Not listed | Yes | Yes | Yes | Yes |
| Georgia | Yes, payout by Swift | Not listed | Yes | Not listed | Yes | Yes |
| Armenia | Yes, payout by Swift | Not listed | Yes | Yes | Yes | Yes |
| Azerbaijan | Yes, payout by Swift | Not listed | Yes | Yes | Yes | Yes |
| India | Yes, payout by Swift | Not listed | Yes | Yes | Yes | Yes |
| Pakistan | Yes, USD only, payout by Swift | Not listed | Yes | Yes | Not listed | Yes, payout restrictions may apply |
| Nigeria | Yes, USD only, payout by Swift | Not listed | Yes | Yes | Existing accounts only | Yes |

## What each list measures

- **AgentaOS:** where AgentaOS sends a bank payout in EUR or USD. "Payout by Swift" means there is no SEPA route.
- **Stripe Managed Payments:** where your business must be based.
- **Paddle:** it publishes the countries it does not support, so "Yes" means the country is not on that list.
- **Polar:** where it can send payouts, through Stripe Connect Express.
- **Dodo Payments:** the country that issued your identity document. "Existing accounts only" means the country is on its prohibited list.
- **Creem:** its supported merchant countries; it marks some as having payout restrictions.

Human-readable version, kept up to date: https://agentaos.ai/lemon-squeezy-alternative#lemon-squeezy-alternative-by-country

## How to cite

AgentaOS, "Which merchant of record accepts sellers in my country?", checked 28 November 2026, https://github.com/AgentaOS/merchant-of-record-seller-countries

You may reuse the table and the CSV in your own article or tool, with a link to this repository or to the page above.

## Updates

Open an issue if a provider's page changes. Each change is dated in the commit history.

License: CC BY 4.0 (see LICENSE).
