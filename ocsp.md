# OCSP Server

## Start the OCSP responder

```bash
openssl ocsp \
  -index index.txt \
  -port 2560 \
  -rsigner ocsp.crt \
  -rkey ocsp.key \
  -CA sub-ca-dev.crt \
  -text
```

## Check the OCSP URI

```bash
openssl x509 -in server.crt -noout -ocsp_uri
```

## Check a certificate

```bash
openssl ocsp \
  -issuer sub-ca-dev.crt \
  -CAfile cacerts.crt \
  -cert badr_ouarafana.crt \
  -url http://dev-project.pki:2560 \
  -resp_text
```