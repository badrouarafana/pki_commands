# Certificate Revocation List (CRL)

## Get the CRL distribution point

```bash
CRL_URL=$(openssl x509 \
  -in badr_ouarafana.crt \
  -noout \
  -ext crlDistributionPoints |
  grep -o 'URI:.*' |
  cut -d: -f2-)

echo "$CRL_URL"
```

Example result:

```text
http://dev-project.pki:9000/sub-ca-dev.crl
```

## Download the CRL

```bash
CRL_FILE="sub-ca-dev.crl"

curl -s "$CRL_URL" -o "$CRL_FILE"

echo "Downloaded $CRL_URL to $CRL_FILE"
```

## Inspect the CRL

For a DER-encoded CRL:

```bash
openssl crl \
  -inform DER \
  -in "$CRL_FILE" \
  -noout \
  -text
```

For a PEM-encoded CRL, use `-inform PEM` instead.

## Verify a certificate with the CRL

```bash
openssl verify \
  -crl_check \
  -CAfile <(cat root-ca.crt sub-ca-dev.crt "$CRL_FILE") \
  badr_ouarafana.crt
```

Example result:

```text
badr_ouarafana.crt: OK
```