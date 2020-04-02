Welcome to the sewer wiki!

This is currently discussion about sewer internals - the existing user documentation for cli.py is still just the notes on the [sewer home page](https://github.com/komuw/sewer) and cli.py's internal help.

I (mmaney, clone plus proposed and experimental changes [over here](https://github.com/mmaney/sewer) have been working on some additions and changes to sewer since the last cert renewal when I found LE's staging was no longer working with sewer.  As often happens when you're diving deep into code you've only skimmed before, I've found a lot of little things, as well as some existing bugs that might be helped by some of the changes.  I expect this page will end up being refactored topically, but one step at a time.

**Current branches ready for testing & comments**

[smart-nonces](https://github.com/mmaney/sewer/tree/smart-nonces) should be solid and has some performance gain due to harvesting the fresh nonces that LE (and probably other ACME servers) return in most responses.  That includes the earlier wrap-requests code, which has another goal that's still ripening, but made it very easy to add the nonce harvesting when I "discovered" that in the RFC.  This is also [PR 144](https://github.com/komuw/sewer/pull/144), and that might be the best place for discussion of the whole series of 4 commits.

**Proposals and experimental changes**

_Beyond smart-nonces_ - As I understand it, requests always creates a new HTTP connection to LE for every step.  If LE (or other ACME providers) support it (_Q: do they?_), the request wrapper that's part of smart-nonces should make it easy to use a persistent connection.  _The requests documentation seems sketchy about the details of connections - do they have to be manually reconnected if the host drops/times out?_

_RFC8555_ - ACME v.2 including the Post-as-Get changes that have made staging incompatible

_Examination_ of [API of sewer as library](https://github.com/komuw/sewer/wiki/sewer-as-lib-API), since some things MUST change to implement Post-as-Get.  I hope those will be below the layer of methods and attributes that people actually use.  But working on getting the latest RFC8555 changes working I've come across a number of other things that seem in need of refactoring.

_DNS\\\\\\ AUTH provider interface and organization_

This needs to be revisited (and expanded) after absorbing the http-01 commit and its immediate effects.  In short, I can see no advantage in segregating dns-01 and http-01 providers...
* Add/remove multiple challenges (original motivation in [#91](https://github.com/komuw/sewer/issues/91), may also be more efficient by batching changes to the DNS provider.  
* Add a _commit_ method to post all accumulated batches?  _cleanup_? _probably not, if they can all be added in one call_
* Get rid of the mess of places where each provider is imported (two __init__.py at least).  Is that actually used by sewer-as-library users other than cli.py?  _yeah, those import farms are dead in the not-so-long run_
* Make it easier to add & use new DNS providers, especially through cli.py.  Includes out-of-tree provider modules, even if no one uses those outside of development. :-)

_[Enable real testing with pebble](https://github.com/komuw/sewer/wiki/Testing-sewer-against-the-pebble-server)_
It's hard to test the protocol implementation without using a working ACME server.  For obvious reasons, LE doesn't want every ACME client's CI system hitting their servers, and strongly suggest using pebble for testing.  The goal is to allow sewer's testing to move to running actual protocol exchanges instead of mocking all that.




