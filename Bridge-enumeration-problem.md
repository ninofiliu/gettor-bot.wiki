### Link to salmon repo and paper

https://gitlab.torproject.org/tpo/anti-censorship/rdsys/-/blob/main/pkg/usecases/distributors/salmon/salmon.go

https://censorbib.nymity.ch/pdf/Douglas2016a.pdf

### Useful code insights

* Dealing with proxies pool;

* Using invitation tokens for users - however the amount of given tokens per trusted user should be monitored;

### Questions and suggestions

1. How should we handle new proxies that are blocked already? _We have to find out, how can we know them beforehand and if possible, make a DB_; **another** suggestion [is here](https://gitlab.torproject.org/tpo/anti-censorship/rdsys/-/issues/112);
2. How can user become a trusted user? Salmon algorithm has a Trust Score - when the Trust Score is high enough (an empirically set value), user becomes a trusted user and can invite other users. The paper suggests that there are "friends" of an admin who can instantly get high level Trust Score and invite other users, let's not implement it. 
3. We should set a time limit for invitation tokens - trusted user gets a unique token which can be used as an invitation for ONE PHONE NUMBER. Trusted user can get up to 3 tokens per (?) week. Apparently, we can't really check WHEN the user was registered, that's why I'm suggesting a simple limitation of given tokens.



