# getssl config

Unless otherwise noted, all the variables can be set at both the "account" level and the "domain" level. Anything set at the domain level will overwrite account level settings. In this way the top level is essentially your defaults, which you can modify for any particular domain.

### ACCOUNT_EMAIL="me@example.com" (default="")
Account email, if you need to be contacted by the CA ( for example as a reminder of certificate expiry ) 

### ACCOUNT_KEY_LENGTH=4096
Account key length.  4096 is the default, and max currently supported by LetsEncrypt.

### ACCOUNT_KEY="$WORKING_DIR/account.key"
The location of the account key

### ACCOUNT_KEY_TYPE="rsa"
GetSSL also supports prime256v1, secp384r1 and secp521r1 EC keys.

### ACL=
The ACME Challenge Location for the domain and each SAN. These are included in quotes, so for a main domain and a single SAN it would look like;

ACL=('/var/www/example.com/web/.well-known/acme-challenge' 
     'ssh:server5:/var/www/example.com/web/.well-known/acme-challenge')

These should be of the form "/path/to/your/website/folder/.well-known/acme-challenge"  where "/path/to/your/website/folder/" is the path, on your web server, to the web root for your domain.

You can use "ssh:servername:" or "ssh:user@servername:" at the start of any remote server location that you have ssh access to. 

If a location for a file starts with ftp: or sftp: then the next variables are userid:password:servername:path

sftp requires sshpass and can be used for copying certificates and keys.

If the tokens need to be copied to more than one location, then separate each location with a semi-colon. 

### ACME_RESPONSE_PENDING_WAIT=5
The number of seconds to wait between polling the ACME server when the response status is `pending`, `processing`, or `ready` (e.g. while waiting for the CA to finalize a certificate). If your CA is slow to issue, increasing this value reduces unnecessary polling. Default=5

### AGREEMENT="https://letsencrypt.org/documents/LE-SA-v1.0.1-July-27-2015.pdf"
The agreement that has to be signed with the CA.  If not defined, then the current agreement will be used.

### ARI_ENABLE="true"
When set to "true", getssl will query the CA's ACME Renewal Information (ARI) endpoint (if supported) before renewing a certificate. ARI provides a suggested renewal window, and getssl will only trigger a renewal once the current time falls within that window. This helps avoid unnecessary renewals and works with the `replaces` field in the ACME order so the CA knows the new certificate replaces an existing one. If the certificate has already expired, the ARI check is skipped and the certificate is renewed immediately. The CA directory must advertise ARI support (via a `renewInfo` resource) for this feature to work; if it does not, the setting is effectively ignored.

### AUTH_DNS_SERVER=""
The authoritative DNS server for the domain, for use where you want to force it to a specific value rather than for nslookup try to determine the authoritative nameserver for the domain.  If more than one, specify them as a space limited list.

### CA="https://acme-staging-v02.api.letsencrypt.org"
The "certification authority" where you are getting the certificates from.  The above (staging) server is the default, and is good for testing as there are no real rate limits, so you are not likely to get blocked whilst testing.   Change to a valid server ( CA=\"https://acme-v02.api.letsencrypt.org\" ) to obtain a fully signed certificate one you have tested.  I personally leave the default as the staging, so any new domain I want to get certificates for is initially provided only a test cert ( from Happy Hacker) until I know I have all the variables correct, then change to the valid server. 

### CA_CERT_LOCATION="/etc/ssl/chain.crt"
If blank, then no file is copied, the original will be stored in ~/.getssl/example.com/chain.crt by default (where example.com is the main domain for this certificate)

### CHALLENGE_CHECK_TYPE="http"
The protocol used to check whether the challenge token is reachable on your web server. Default is `"http"`. Since ACME only allows challenge delivery on port 80, this is normally fine. However, if your site redirects all HTTP traffic to HTTPS, set this to `"https"` so the internal verification follows the redirect and confirms the token is served correctly.

### CHECK_ALL_AUTH_DNS="false"
By default the script checks one authoritative DNS server, and assumes that all are in sync.   If you want it to check all the DNS servers ( for the DNS challenge, to check the tokens are correct at every server ) then set the value to "true". 

### CHECK_PUBLIC_DNS_SERVER="true"
Used together with `VALIDATE_VIA_DNS="true"`. When set to `"true"`, getssl also queries the public DNS server (as defined by `PUBLIC_DNS_SERVER`) in addition to the authoritative DNS servers when checking that the DNS challenge token has been set. Set to `"false"` to only check the authoritative servers.

### CHECK_REMOTE="true"
If set to "true" then the remote server will be checked for correct installation of the certificate as defined by the SERVER_TYPE

### CHECK_REMOTE_WAIT="0"
The time in seconds after running the RELOAD_CMD before checking the certs.   Normally the pause, or check that the reload / restart of any services would be included in the RELOAD_CMD statement, this wait period is added as an alternative method. 

### CSR_SUBJECT="/"
Most of the CSR_SUBJECT will be stripped out by Let's Encrypt ( as it will only include in anything it can verify). This option allows you to modify the subject line though.

### DEACTIVATE_AUTH="false"
By default, once a domain has been authorised then, for your private account key, ACME remembers this for a period of time so that you don't need to authorise again to obtain a new certificate.  If you wish to remove this authorisation then set to the value to true, and you will need to re-authorise next time you need a certificate for this domain. 

### DEFAULT_REVOKE_CA="https://acme-v02.api.letsencrypt.org"
Defines the default CA server that is used for revoking certificates, if you don't specify the CA on the command line. 

### DNS_ADD_COMMAND=""
The script or command used to add a DNS challenge (it will be passed the domain name and the challenge text as two arguments)

### DNS_CHECK_FUNC=""
Optional override for the automatic DNS utility selection. Set this to `dig`, `drill`, `host`, or `nslookup`; the selected utility must be installed. If empty, getssl selects an available utility.

### DNS_CHECK_OPTIONS=""
Additional command-line options used for DNS lookups, for example to specify a TSIG key or bind to a local IP address. These options are used with `DNS_CHECK_FUNC` and the other DNS lookup commands. Default is empty.

### DNS_DEL_COMMAND=""
The script or command used to remove a DNS challenge (it will be passed the domain name and the challenge text as two arguments)

### DNS_EXTRA_WAIT=60
The time period to wait, after the internal checks of DNS server have returned the correct value, before asking the ACME server to verify the tokens are correct.   Default=60

### DNS_WAIT=5
The time period in seconds the systems waits before rechecking the DNS token.   Default=5

### DNS_WAIT_COUNT=100
The maximum number of times to re-check the DNS for the correct challenge token before giving up. Combined with `DNS_WAIT`, this defines the longest total wait for DNS propagation before getssl errors out. For example, with `DNS_WAIT=5` and `DNS_WAIT_COUNT=100`, the maximum wait is 500 seconds. Default=100

### DNS_WAIT_RETRY_ADD="false"
If set to `"true"` and `VALIDATE_VIA_DNS="true"`, then every 10 failed DNS propagation checks, getssl will re-run `DNS_DEL_COMMAND` followed by `DNS_ADD_COMMAND`. This can be useful with some dynamic DNS providers if the original add command failed silently.

### Domain Certificate Locations
Whilst all the certificates will be stored in a folder ( of the main domain name) within the working directory, copies will be placed in the location that they are required by apache / nginx etc. these can be listed as local or remote (ssh:servername:) locations

If a location for a file starts with sftp: then the next variables are userid:password:servername:path  Note. sftp requires sshpass and can be used for copying certificates and keys.

If you wish to copy to more than one location, separate the locations with a semi-colon.

See also CA_CERT_LOCATION

#### DOMAIN_CERT_LOCATION="ssh:server5:/etc/ssl/domain.key"
* If blank, then no file is copied, the original will be stored in ~/.getssl/example.com/example.com.crt by default (where example.com is the main domain for this certificate)

#### DOMAIN_CHAIN_LOCATION=""
* This is a single file containing both the domain certificate and the CA certificate
* If blank, then no file is created / copied

#### DOMAIN_KEY_LOCATION="ssh:server5:/etc/ssl/domain.key"
* If blank, then no file is copied, the original will be stored in ~/.getssl/example.com/example.com.key by default (where example.com is the main domain for this certificate)

#### DOMAIN_KEY_CERT_LOCATION=""
* This is a single file with both the private key and domain certificate
* If blank, then no file is created / copied

#### DOMAIN_PEM_LOCATION=""  
* This is a single file with all three certificates in it
* If blank, then no file is created / copied

### DOMAIN_KEY_LENGTH=4096
Domain key length.  4096 is the default, and max currently supported by LetsEncrypt.  This is only used for RSA keys.  By default the existing key is used, so delete any existing key if you change this value ( or set REUSE_PRIVATE_KEY="false" )

### DOMAIN_STORAGE=~/.getssl
The directory below which all domain config and certificates etc are stored.  Each certificate will have a folder based on it's primary domain within this directory. 

### DUAL_RSA_ECDSA="false"
If DUAL_RSA_ECDSA is set to "true" then two certificates will be obtained.  One using an RSA key, and the other using whatever key is defined by PRIVATE_KEY_ALG. You can then have a web server which uses both an RSA and Elliptic curve certificate. 

### FTP_ARGS
Options to add to the FTP command, e.g.
`    FTP_ARGS="-p"` 
will call `ftp` with `-p` (passive mode), i.e. `ftp -p <user@host>`

### FTP_OPTIONS
Options to add to the ftp script, e.g.
`    FTP_OPTIONS=passive`
will add `passive` to the list of commands in the ftp script

### FTP_PORT
Options to specify the port for use in ftp, sftp, ftps and ftpes, e.g.
`    FTP_PORT=99`
will use port 99 for all variants of ftp

### FTPS_OPTIONS=""
Options passed to `curl` when uploading challenge tokens or certificates via FTPS (implicit TLS on port 990) or FTPES (explicit TLS on port 21). For example `FTPS_OPTIONS="--insecure"` is useful when the FTP server uses a self-signed certificate.

### FULL_CHAIN_INCLUDE_ROOT="false"
When set to `"true"`, the full chain file (written to `DOMAIN_PEM_LOCATION` or similar) will include the root CA certificate in addition to the intermediate certificate(s). This is sometimes required by software such as Java keystores or Nutanix Prism, which expect the full trust chain to be present.

### GETSSL_IGNORE_CP_PRESERVE="false"
If set to true, then permissions are not preserved whilst copying files with cp.   It is not recommended to set this to true for security, however some file systems do not support preserving permissions. 

### GETSSL_LOG_TO_SYSLOG="false"
Set to `"true"` to redirect getssl output to syslog using `logger`, which must be installed. This setting is read from the environment or the account-level `getssl.cfg` before the per-domain configuration is loaded. Default is `"false"`.

### HTTP_TOKEN_CHECK_WAIT=0
If a period of time is needed between uploading the token, and checking that it is correctly deployed then a wait time ( in seconds) can be defined. 

### IGNORE_DIRECTORY_DOMAIN="false"
If set to true, then the name of the "main domain" which would normally be the directory name, is not used on the certificate.   For example you might want to create folders "group1", "group2" etc for certificates, which can be done using this option. 

### OCSP_MUST_STAPLE="false"
Setting this to "true" will add the flag to the CSR / certificate to set a flag which instructs the browser that the certificate must be served with a valid OCSP response or the browser should hard fail on the connection

### PREFERRED_CHAIN=""
When the CA offers multiple certificate chains (e.g. a short-lived vs. long-lived root), `PREFERRED_CHAIN` selects which root certificate you want. The value is matched as a substring of the issuer's common name. For staging, typical values are `\(STAGING\) Pretend Pear X1` or `\(STAGING\) Doctored Durian Root CA X3`. For production, use `ISRG Root X1` or `ISRG Root X2`. Leave blank (default) to use the CA's default chain. Note: because this is a substring match, shorter values like `X1` work but may be ambiguous.

### PREVENT_NON_INTERACTIVE_RENEWAL="false"
If you have a certificate that should only be renewed interactively, then set PREVENT_NON_INTERACTIVE_RENEWAL="true".  I.e. you have a domain which you don't want to leave the server keys active, or isn't always online, or requires some manual intervention.   This enables the certificate to only be checked when run via cron ( say with the -a option ) but can then be run interactively with the same -a option and it will be renewed.

### PRIVATE_KEY_ALG="secp384r1"
The algorithm used for the domain key. "rsa", "prime256v1", "secp384r1" and "secp521r1" are supported by GetSSL. The default is "secp384r1". When `UPGRADE_PRIME256V1` is `"true"` (the default), setting this to "prime256v1" upgrades the domain key to "secp384r1".

### PROFILE=""
Allows selection of a named certificate profile offered by the CA, if the CA advertises profile support in its ACME directory metadata. When set to the name of a supported profile, the profile value is included in the ACME `newOrder` request. Different profiles may produce certificates with different characteristics (e.g. short-lived vs longer-lived). If the CA does not advertise profile support, the value is ignored and cleared. Leave blank (the default) to let the CA use its default profile.

### PUBLIC_DNS_SERVER=""
The DNS server to be used, if you want anything other than the computers default DNS server to be used.   If your default DNS server is internal to the network, and you need to force usage of an external DNS server ( such as 8.8.8.8) then it can be specified here. 

### RELOAD_CMD=""
The command required to reload or restart services once a certificate has been issued and copied to the correct location.   Typically this would be something like "service apache2 reload" but could also include a remote server such as "ssh:server5:service apache2 reload"  which will connect to server5 via SSH and issue the reload command. You can add a user if required "ssh:user@server5:service apache2 reload"

### REMOTE_EXTRA=""
Used when defining your own SERVER_TYPE for CHECK_REMOTE

### RENEW_ALLOW=""
The number of days before expiry within which renewal is allowed. Leave blank (the default) to allow renewal once one third of the certificate lifetime remains: 30 days for a 90-day certificate, 15 days for a 45-day certificate, or 2 days for a 6-day certificate. A value longer than the certificate lifetime is ignored. If the lifetime cannot be determined, getssl uses 30 days. When `ARI_ENABLE` is `"true"` and the CA provides a usable ARI renewal window, that window takes precedence and `RENEW_ALLOW` has no effect.

### REUSE_PRIVATE_KEY="true"
By default private keys are kept, this can make it easier for those using Key pinning security measures.    You can set REUSE_PRIVATE_KEY="false" to renew the key for every certificate if you prefer though. 

### SANS=""
Subject Alternative Name:  The default is blank, but can be any list of alternate domains you want on the same certificate e.g. SANS="www.example.com, sub.example.com, www.sub.example.com"
You should not include the primary domain in the SANS list ( you would typically just have www.domain.com in the SANS list).  If you have a long list, you can place over multiple lines with either 
```
SANS="domain1.com,\
domain2.com,\
domain3.com"
```
or 
```
SANS="domain1.com,"
SANS+="domain2.com,"
SANS+="domain3.com" 
```

### SCP_OPTS="-i identity_file"
If set this adds additional options to the `scp` command used to upload the response to challenges, e.g. to specify an identify file.

### SERVER_TYPE="https"
The server type that GetSSL will check to determine if the certificate is installed correctly. These can be;

| Server-Type      | Port | Extra        |
|------------------|------|--------------|
| https            | 443  |              |
| ftp              | 21   | FTP Explicit |
| ftpi             | 990  | FTP Implicit |
| imap             | 143  | StartTLS     |
| imaps            | 993  |              |
| pop3             | 110  | StartTLS     |
| pop3s            | 995  |              |
| smtp             | 25   | StartTLS     |
| smtps_deprecated | 465  |              |
| smtps            | 587  | StartTLS     |
| smtp_submission  | 587  | StartTLS     |
| xmpp             | 5222 | StartTLS     |
| xmpps            | 5269 |              |
| ldaps            | 636  |              |
| postgres         | 5432 | StartTLS     |
| port number      |      |              |

If you define it as a port number, you can also define REMOTE_EXTRA

### SFTP_OPTS="-P 1234"
If set this adds additional options to the `sftp` command used to upload the response to challenges, e.g. to specify a non-standard port.

### SKIP_HTTP_TOKEN_CHECK="false"
If set to "true" then the script will not check that the url "http://yourdomain.com/.well-known/acme-challenge/token" can be reached after uploading the token.  If there was an issue with the webroot path then validation will fail.  This was added as a feature request for when a VM couldn't check it's own server). 

### SSH_OPTS="-p 1234 -i identity_file"
If set this adds additional options to the `ssh` command used to upload the response to challenges, e.g. to specify a non-standard port or an identify file.  (alternative ports/identify files can be specified in the `~/.ssh/config` file - see #455 for details)

### SSLCONF=/etc/ssl/openssl.cnf
used by openssl when generating keys etc.   The default should generally be fine. 

### TOKEN_USER_ID=""
When adding a token to your webroot/.well-known/acme-challenge and your web-server requires that to be a specific user ( different to the user running getssl) then it can be specified here. if you require a specific user and group then just specify them both in the same command, separated by a period ( TOKEN_USER_ID="user.group" )

### UPGRADE_PRIME256V1="true"
When set to `"true"` (the default), a domain key configured with `PRIVATE_KEY_ALG="prime256v1"` is upgraded to `"secp384r1"`. Set this to `"false"` to retain P-256 domain keys. This does not change `ACCOUNT_KEY_TYPE`.

### USE_SINGLE_ACL="false"
If USE_SINGLE_ACL is set to true (the default is false), then only the first ACL is used for all domains

### VALIDATE_VIA_DNS="false"
The default is to use HTTP / HTTPS to challenge / validate ownership. setting this variable to "true" will use the DNS-01 challenge