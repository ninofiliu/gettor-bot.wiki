## What is the threat model and goal?

Entities are:

- A censoring agency (like the Russian government) made up of adversarial users
  - Users might be bots
  - We can assume a large number of them, sending a lot of messages all day
- Users (like Russian citizens)

## What are the goals?

By order of importance:

1. Prevent bridge enumeration
2. Detect bot abuse
3. Mitigate db attack

   - log everything but not for more than one week
   - find data structures that can't reveal anything even when discovered, for example using hashes

4. Report and respond to bridges not working

## What can we base trust upon?

- :heavy_check_mark: Account age
- :heavy_check_mark: Recommendation by trusted users
- :x: Social media: they're blocked in Russia and monitored by the govt

## Can we use whatsapp?

Yes using [this workaround](https://gitlab.com/digiresilience/link/metamigo)