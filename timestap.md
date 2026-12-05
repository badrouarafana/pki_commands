# Create and Verify a Timestamp

## Create a test file

```bash
echo "coucou" > coucou.txt
```

## Create a timestamp request

```bash
openssl ts \
  -query \
  -data coucou.txt \
  -sha512 \
  -cert \
  -out file.tsq
```

Inspect the request:

```bash
openssl ts -query -in file.tsq -text
```

Calculate the file's SHA-512 digest for reference:

```bash
sha512sum coucou.txt
```

## Submit the request to the timestamp authority

```bash
curl -s \
  -H "Content-Type: application/timestamp-query" \
  --data-binary @file.tsq \
  https://freetsa.org/tsr \
  -o file.tsr
```

Inspect the timestamp response:

```bash
openssl ts -reply -in file.tsr -text
```

Extract the timestamp token and inspect its certificates:

```bash
openssl ts -reply -in file.tsr -token_out -out file.token
openssl pkcs7 -inform DER -in file.token -print_certs -text
```

## Download the TSA certificates

```bash
curl -O https://freetsa.org/files/cacert.pem
curl -O https://freetsa.org/files/tsa.crt
```

## Verify the timestamp

Verify it against the original request:

```bash
openssl ts \
  -verify \
  -queryfile file.tsq \
  -in file.tsr \
  -CAfile cacert.pem
```

Verify it against the original file. The file must be byte-identical to the one used to create the request:

```bash
openssl ts \
  -verify \
  -data coucou.txt \
  -in file.tsr \
  -CAfile cacert.pem
```

## Test tamper detection

Modify the file and verify the timestamp again:

```bash
echo "modified" >> coucou.txt
openssl ts \
  -verify \
  -data coucou.txt \
  -in file.tsr \
  -CAfile cacert.pem
```

The verification should fail with a message imprint mismatch because the file no longer matches the timestamp.
