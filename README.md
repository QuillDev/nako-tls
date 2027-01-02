# Nako TLS

`nako_tls` is a Blood 0.0.30 client for HTTPS and secure WebSockets. It also verifies minisign signatures and their trusted comments with `signed_note`.

Add this repository as a workspace member, copy the grants from `workspace.blood` and use the dependencies in `tls_check/package.blood` as a guide. Provide `tls.Unaudited` once at the root, before `http.tls.Live`. Keep both layers alive for the lifetime of the connections. `Link` callers need both `http.Tls` and `tls.Tls`. Blood's TLS supports TLS 1.3 only and checks certificates against system roots. Blood's TLS and crypto are unaudited.

```sh
blood pkg fetch
blood check
blood test
python3 tls_check/check.py
```

The Linux loopback check uses bubblewrap, Python, the `openssl` command for disposable certificates and a C compiler. The library itself does not link OpenSSL.
