A number of people use GetSSL in as part of a web hosting environment.   The notes here may be of value to them. 

### Grouping domains on a certificate

Rather than having a single domain on a certificate, there can be a need to group many different domains on a single certificate. This can be done by using a "fake" directory name for the groups (i.e. group1 and group2) and then setting IGNORE_DIRECTORY_DOMAIN="true".

I use this for testing where I have the groups test.dns_config_errs and test.http_config_errs for example, so I can still run "getssl -a" and it will include these folders, but will ignore the domain "test.dns_config_errs" and just use the domains listed in the SANS

The directory name can be arbitrary. With IGNORE_DIRECTORY_DOMAIN="true", it is not included in the certificate and only the domains listed in SANS are used. Each group directory still needs a getssl.cfg file so that getssl -a will process it.

### Forcing renewal

If you need to force the renewal of a specific certificate, add the file FORCE_RENEWAL to the domain's directory within DOMAIN_STORAGE (by default, ~/.getssl/xxx). The file is removed when renewal is forced, so this is a one-off override.

