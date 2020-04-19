**Current branches ready for testing & comments**

Nothing right now (April 19th) aside from the small additions, fixes, and cleanups that have been landing on [master](https://github.com/komuw/sewer).

**Withdrawn experiments**

smart-nonces was dropped in order to get the more foundational requests wrappers in place.  Then other priorities came along.  It's still a fairly easy win that would save the majority of queries to the newNonce endpoint, but... not right now.

**Proposals and experimental changes**

_Beyond smart-nonces_ - As I understand it, requests always creates a new HTTP connection to LE for every step.  If LE (or other ACME providers) support it (_Q: do they?_), the request wrapper that's part of smart-nonces should make it easy to use a persistent connection.  _The requests documentation seems sketchy about the details of connections - do they have to be manually reconnected if the host drops/times out?_

_RFC8555_ - ACME v.2 including the Post-as-Get changes that have made staging incompatible.  _I've had a couple of exploratory drafts of this that worked-for-me against staging, and it's just a matter of time before I get that's fit to commit._

_Examination_ of [API of sewer as library](https://github.com/komuw/sewer/wiki/sewer-as-lib-API), since some things MUST change to implement Post-as-Get.  I hope those will be below the layer of methods and attributes that people actually use.  But working on getting the latest RFC8555 changes working I've come across a number of other things that seem in need of refactoring.  _This hasn't gone far at all, and I'm looking at so many desirable changes that will break the existing "internal" API in ways both great and small that I doubt I'm going to take this further._

_DNS\\\\\\ AUTH provider interface and organization_

This needs to be revisited (and expanded) after absorbing the http-01 commit and its immediate effects.  In short, I can see no advantage in segregating dns-01 and http-01 providers...
* Add/remove multiple challenges (original motivation in [#91](https://github.com/komuw/sewer/issues/91), may also be more efficient by batching changes to the DNS provider.  _*DONE* Well, the basics are
* Add a _commit_ method to post all accumulated batches?  _cleanup_? _probably not, if they can all be added in one call_
* Get rid of the mess of places where each provider is imported (two __init__.py at least).  Is that actually used by sewer-as-library users other than cli.py?  _yeah, those import farms are dead in the not-so-long run_
* Make it easier to add & use new DNS providers, especially through cli.py.  Includes out-of-tree provider modules, even if no one uses those outside of development. :-)

_[Enable real testing with pebble](https://github.com/komuw/sewer/wiki/Testing-sewer-against-the-pebble-server)_
It's hard to test the protocol implementation without using a working ACME server.  For obvious reasons, LE doesn't want every ACME client's CI system hitting their servers, and strongly suggest using pebble for testing.  The goal is to allow sewer's testing to move to running actual protocol exchanges instead of mocking all the important bits.  _This is half working in a local branch.  It was going along so smoothly, then it crashed hard at the validation stage, apparently because they've disabled the option that let pebble use their challtestsrv for just this sort of testing.  Arrrgh!_