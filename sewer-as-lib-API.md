## API shown in sewer's readme

* `dns_class = sewer.CloudFlareDns` - I really dislike this, as it forces the import of all DNS provider modules at the initial import.  This is both wasteful and requires obfuscating wrapping (or tricky delay) of the import of provider-specific dependencies in order to avoid requiring all dependencies to be installed to use sewer. _Is it practical to move to requiring the import be from sewer.dns_providers (or sewer.auth_providers if that generalization is accepted) instead?_
### API of sewer.Client {client] in readme (and maybe other examples)
* `client = sewer.Client(***)` - the funnel through which all info arrives.
* `certificate = client.cert(self)` - wrapper around get_certificate(self)
* `certificate_key= client.certificate_key`
* `account_key = client.account_key(self)`
* `certificate = client.renew(self)`

And that does seem to be minimally adequate for a lot of uses, with the parameters all being shoveled in through `Client.__init__`'s very fat interface.  _Is this really all that most users of sewer-as-lib need?_
