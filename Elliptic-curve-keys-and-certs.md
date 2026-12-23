# Overview

GetSSL supports elliptic curve keys: prime256v1 (NIST P-256), secp384r1 (NIST P-384), and secp521r1 (NIST P-521). `secp384r1` is the default domain-key algorithm. `secp521r1` is included in the code, but is not currently supported by Let's Encrypt.

## Account keys

You can create your own account key using OpenSSL:

`openssl ecparam -genkey -name secp384r1 > /path/to/account.key`

This creates a `secp384r1` (NIST P-384) account key. GetSSL also accepts `prime256v1` and `secp521r1` account keys; `secp521r1` is not currently supported by Let's Encrypt.

Alternatively, specify `ACCOUNT_KEY="path/to/account.key"` and `ACCOUNT_KEY_TYPE="secp384r1"` in the getssl.cfg file. If the account key does not already exist, it will be created.

## Elliptic Curve signed certificates

Set `PRIVATE_KEY_ALG="secp384r1"` (the default) to use a P-384 domain key. GetSSL also supports `secp521r1`. P-256 domain keys are automatically upgraded to P-384 unless `UPGRADE_PRIME256V1="false"` is set.

## Dual RSA, ECDSA certificates

If you specify `DUAL_RSA_ECDSA="true"` with `PRIVATE_KEY_ALG="secp384r1"`, two keys will be used: an RSA key in yourdomain.key and a P-384 EC key in yourdomain.ec.key.

This generates two CSRs (one with extension .csr and the other .ec.csr) and two certificates (one with extension .crt and the other .ec.crt). Recent versions of Apache and nginx allow you to specify both certificates and use the EC certificate if the user's browser supports it, falling back to the RSA certificate otherwise.
