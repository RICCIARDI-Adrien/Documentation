## Afficher des données

### Requête de signature de certificat (CSR)

```
openssl req -noout -text -in <fichier>.csr
```

### Certificat

```
openssl x509 -noout -text -in <fichier>.pem
```

## Signer une requête de certificat

Based on https://blogg.bekk.no/how-to-sign-a-certificate-request-with-openssl-e046c933d3ae.

```
mkdir test_ca
cd test_ca
```

**Create a CA configuration file named ca.conf :**

```
[ca]
default_ca = ca_default
[ca_default]
dir = ./ca
certs = $dir
new_certs_dir = $dir/ca.db.certs
database = $dir/ca.db.index
serial = $dir/ca.db.serial
RANDFILE = $dir/ca.db.rand
certificate = $dir/ca.crt
private_key = $dir/ca.key
default_days = 365
default_crl_days = 30
default_md = sha256
preserve = no
policy = generic_policy
x509_extensions = extensions
[generic_policy]
countryName = optional
stateOrProvinceName = optional
localityName = optional
organizationName = optional
organizationalUnitName = optional
commonName = optional
emailAddress = optional
[extensions]
extendedKeyUsage = critical, codeSigning
```

**Create the CA database directory and some other necessary directories and files (it will hold information about all the certificates you issue) :**

```
mkdir ca
mkdir ca/ca.db.certs
touch ca/ca.db.index
echo "1234" > ca/ca.db.serial
```

**Generate a RSA private key for the CA :**

```
openssl genrsa -out ca/ca.key 4096
```

**Create a self-signed X509 certificate for the CA (the CSR will be signed with it), press enter to each question to keep the default values :**

```
openssl req -new -x509 -days 10000 -key ca/ca.key -out ca/ca.crt
```

**Remove the previously generated certificate (if any), so we can resign it :**

```
find ca/ca.db.certs
openssl ca -config ca.conf -revoke ca/ca.db.certs/<serial number>.pem
```

**Sign the CSR created with Windows `certmgr` :**

```
openssl ca -config ca.conf -out certificate.pem.cer -infiles <request file>.req
```

Add `-md <algorithm>` to enforce a custom hashing algorithm, for instance `-md sha1` for SHA-1.
