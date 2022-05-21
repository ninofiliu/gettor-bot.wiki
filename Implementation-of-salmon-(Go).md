### Link to repo and paper

https://gitlab.torproject.org/tpo/anti-censorship/rdsys/-/blob/main/pkg/usecases/distributors/salmon/salmon.go

https://censorbib.nymity.ch/pdf/Douglas2016a.pdf

### Useful code insights

* Dealing with proxies pool

```
// processDiff takes as input a resource diff and feeds it into Salmon's existing set of resources.

func (s *SalmonDistributor) processDiff(diff *core.ResourceDiff) {

	convertToProxies(diff)
	for rType, rQueue := range diff.Changed {
		for _, r1 := range rQueue {
			// Is the given resource blocked in a new place?
			q, exists := s.AssignedProxies[rType]
			if !exists {
				continue
			}
			r2, err := q.Search(r1.Uid())
			if err == nil {
				if r1.BlockedIn().HasLocationsNotIn(r2.BlockedIn()) {
					r2.(*Proxy).SetBlocked(s.Assignments)
				}
			}
		}
	}
	// Remove proxies that are now gone.
	for _, rQueue := range diff.Gone {
		for _, r := range rQueue {
			s.Assignments.RemoveProxy(r.(*Proxy))
		}
	}

	s.UnassignedProxies.ApplyDiff(diff)
	// New proxies only belong in UnassignedProxies.
	diff.New = nil
	s.AssignedProxies.ApplyDiff(diff)
	log.Printf("Unassigned proxies: %s; assigned proxies: %s",
		s.UnassignedProxies, s.AssignedProxies)
}
```

* Using invitation tokens for users - however the amount of given tokens per trusted user should be monitored;
* 

### Questions and suggestions

1. How should we handle new proxies that are blocked already? _We have to find out, how can we know them beforehand and if possible, make a DB_; another suggestion [is here](https://gitlab.torproject.org/tpo/anti-censorship/rdsys/-/issues/112)
2. We should set a time limit for invitation tokens - trusted user gets a unique token which can be used as an invitation for ONE PHONE NUMBER. Trusted user can get up to 3 tokens per (?) week. Token CANNOT be used if user has been registered earlier than 3 (?) days before.



