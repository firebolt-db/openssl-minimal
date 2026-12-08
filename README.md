# Minimal OpenSSL

This repository contains the OpenSSL sources required for building Firebolt, without history and
without nested submodules, so that cloning it is cheap.

The contents of `openssl/` have been generated automatically by the `clone-minimal.sh` script.
They are the release tree (`git archive`) of `https://github.com/openssl/openssl.git` at tag `openssl-3.5.10`
(commit `938b2b47eb2a7c2d12fd0f23aa14b560249883ca`), minus these paths:

- `test`
- `demos`
- `apps/*.pem`

The original license remains unchanged, see `openssl/LICENSE.txt`.
The clone script is licensed Apache v2.0.
