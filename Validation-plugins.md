A validation plugin is responsible for providing the ACME server with proof that you own the identifiers (host names) that you want to create a certificate for. The [ACME v2 protocol](https://tools.ietf.org/html/draft-ietf-acme-acme-18) has different challenge types, two whom are supported by Let's Encrypt and WACS, namely [[HTTP-01|HTTP-Validation-Plugins]] and [[DNS-01|DNS-Validation-Plugins]]. 

For wildcard identifiers, only DNS validation is possible at the moment.

Other challenge types are not supported for various reasons:
- TLS-ALPN-01: under investigation (see [#990](https://github.com/PKISharp/win-acme/issues/990))
- TLS-SNI-01/-02 validation: deprecated and all but removed
- PROOFOFPOSSESSION-01 validation: unknown