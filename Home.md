Welcome to the sewer wiki!

I (mmaney, clone plus proposed and experimental changes [over here](https://github.com/mmaney/sewer) have been working on some additions and changes to sewer since the last cert renewal when I found LE's staging was no longer working with sewer.  As often happens when you're diving deep into code you've only skimmed before, I've found a lot of little things, as well as some existing bugs that might be helped by some of the changes.  I expect this page will end up being refactored topically, but one step at a time.

**Current branches ready for testing & comments**

[smart-nonces](https://github.com/mmaney/sewer/tree/smart-nonces) should be solid and has some performance gain due to harvesting the fresh nonces that LE (and probably other ACME servers) return in most responses.  That includes the earlier wrap-requests code, which has another goal that's still ripening, but made it very easy to add the nonce harvesting when I "discovered" that in the RFC.  This is also [PR 144](https://github.com/komuw/sewer/pull/144), and that might be the best place for discussion of the whole series of 4 commits.

**Proposals and experimental changes**

_RFC8555_ - ACME v.2 including the Post-as-Get changes that have made staging incompatible

_Discussion of API_ of sewer-as-library, since some things MUST change to implement Post-as-Get.  I hope those will be below the layer of methods and attributes that people actually use.

_DNS provider interface and organization_
* Add/remove multiple challenges (original motivation in [#91](https://github.com/komuw/sewer/issues/91), may also be more efficient by batching changes to the DNS provider.  
* Add a _commit_ method to post all accumulated batches?  _cleanup_?
* Get rid of the mess of places where each provider is imported (two __init__.py at least).  Is that actually used by sewer-as-library users other than cli.py?
* Make it easier to add & use new DNS providers, especially through cli.py.  Includes out-of-tree provider modules, even if no one uses those outside of development. :-)






