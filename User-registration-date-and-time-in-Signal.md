# Can we actually check it?

So far I've been able to find [this service](https://github.com/signalapp/ContactDiscoveryService/) (Beta) from Signal to check if a person has a Signal account.

[An article](https://signal.org/blog/private-contact-discovery/) about it.

But even without this complex service, Signal assigns a [PreKey](https://github.com/signalapp/libsignal-protocol-java) (ECPublicKey) to every user. According to Java docs, these keys have a timestamp parameter.
