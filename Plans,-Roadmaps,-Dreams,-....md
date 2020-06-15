**Current branches ready for testing & comments**

(updated mid-June 2020)

**Withdrawn experiments**

smart-nonces was dropped in order to get the more foundational requests wrappers in place.
Now that RFC8555 support is merged, this would be another easy step...

**Proposals and experimental changes**

_Beyond smart-nonces_ - As I understand it, requests always creates a new HTTP connection to LE for every step.  If LE (or other ACME providers) support it (_Q: do they?_), the request wrapper that's part of smart-nonces should make it easy to use a persistent connection.  _The requests documentation seems sketchy about the details of connections - do they have to be manually reconnected if the host drops/times out?_

_[Enable real testing with pebble](https://github.com/komuw/sewer/wiki/Testing-sewer-against-the-pebble-server)_
It's hard to test the protocol implementation without using a working ACME server.  For obvious reasons, LE doesn't want every ACME client's CI system hitting their servers, and strongly suggest using pebble for testing.  The goal is to allow sewer's testing to move to running actual protocol exchanges instead of mocking all the important bits.  _This is half working in a local branch.  It was going along so smoothly, then it crashed hard at the validation stage, apparently because they've disabled the option that let pebble use their challtestsrv for just this sort of testing.  Or - suggested in a bug discussion - it can still be made to work in just the right container setup?  Arrrgh!

_Provider catalog_ This will replace the import farms that clutter two __init__ files, replace the ad-hoc copy'n'paste'n'modify stanza in cli for each provider, and maybe a couple other things while we're at it.  This will be a somewhat breaking change, as part of fixing so many DRY violations is forcing a normalize relationship between the naming of parameters in envvars and the drivers' __init__ methods.  But that's a required enabler for getting rid of all that ad-hoc madness.