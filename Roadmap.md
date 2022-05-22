### Saturday May 21 2022

- [x] @nino Make a scream bot
- [x] @nino Implement "one bridge per number"
- [x] @sonia salmon .go implementation check - [a wiki page](https://github.com/ninofiliu/gettor-bot/wiki/Implementation-of-salmon-(Go))
- [x] @sonia check if there's a way to check number registration date on Signal - [our wiki page on that matter](https://github.com/ninofiliu/gettor-bot/wiki/User-registration-date-and-time-in-Signal)

- [ ] @sonia check out code architecture, repeat everything locally with a newly registered user
- [ ] @? if needed, [use this](https://onlinesim.ru/docs/api/en/_info) 

- [x] @all join tor dev room: #tor-dev:matrix.org, ppl: ggus, meskio, rhatto
> * [x] @sonia 
> * [x] @nino


### Sunday May 22 2022

- [ ] @? i18n
- [ ] @? l10n
- [ ] @sonia [readme](https://github.com/ninofiliu/gettor-bot) update - raw socket installation guide
- [ ] @sonia WA check
- [x] @sonia Commands translation
- [x] @sonia Checkpoint form
- [ ] @? Language support
  - [x] add a "lang" to the users db (not created yet btw)
  - [x] add a "list_langs" and "chose_lang" commands
  - [ ] on subsequent messages, translate the command
  - [x] ?on unknown command, prints help text in all langs
  - [x] on "help" command, prints help text in current lang
- [ ] @? refactor so as to use a data structure that will prevent the reveal of username - bridge mapping, even in the case of DB leak
- [ ] @sonia Presentation

### Nice to have, but won't be able to do it

- [ ] Make all error and success messages the same so that the bot is harder to be reverse-engineered
- [ ] Add a random sleep so that the bot is not subject to timing attacks, which could be used to reverse-engineer the bot algorithm, or localize the bot server
- [ ] Block users based on behavior (eg sends many messages per second, sends long lorem ipsums, etc)
- [ ] Optimize the bot
- [ ] Clean the code
  - Use an ORM
- [ ] Use the bot core lib to make bots on other platforms
  - The lib doesn't depend on signal, only the "adapter", so we only have to code a whatsapp or telegram "adapter"
  - The DB can be shared
- [ ] Log everything
- [ ] Formally prove that the salmon-like anti-enumeration system is resilient against spies