## API shown in sewer's readme

* `dns_class = sewer.CloudFlareDns` - I really dislike this, as it forces the import of all DNS provider modules at the initial import.  This is both wasteful and requires obfuscating wrapping (or tricky delay) of the import of provider-specific dependencies in order to avoid requiring all dependencies to be installed to use sewer. _Is it practical to move to requiring the import be from sewer.dns_providers (or sewer.auth_providers if that generalization is accepted) instead?_

### API of sewer.Client in readme (examples of use):
* `client = sewer.Client(**kwargs)` - the funnel through which all info arrives.
* `certificate = client.cert()` - wrapper around get_certificate(self)
* `certificate_key= client.certificate_key`
* `account_key = client.account_key`
* `certificate = client.renew()`

And that does seem to be minimally adequate for a lot of uses, with the parameters all being shoveled in through `Client.__init__`'s very fat interface.  _Is this really all that most users of sewer-as-lib need?_

### API of Client used by the cli program:
* certificate_key
* account_key
* renew()
* cert()

Okay, if that's all that cli.py needs, maybe that is all other API users need.  That would be good news for any refactoring going forward.  And renew() and cert() are just wrappers that do everything in get_certificate().
