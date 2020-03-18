It requires a few changes - have to work pebble's base URL (probably local, may vary?) in to have requests sent there.  But that's rather easy to patch.  The more difficult part is that requests checks the server's certificate against the usual trust roots, and pebble intentionally uses an invalid (in that sense) certificate.  This was the original motivation for wrap-requests (since deleted, as smart-nonces subsumes it), to provide a single point where the requests could be switched to allow a non-validating server certificate.

There may also be some tricks surrounding authorization.  I've been working with an indirect challenge (_acme_challenge.h.d.t is a cname to a subzone) which works fine with LE, either staging or production, but causes pebble to fail.  That needs further investigation...

Oh, and downloading and building and a bit of configuring pebble, but that's not my focus here.
