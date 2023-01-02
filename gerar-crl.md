```
mkdir demoCA
touch demoCA/index.txt
echo 1000 > demoCA/crlnumber
openssl ca -gencrl -out crl.pem -cert certs/ca.pem -keyfile ca/ca_key.pem
```

Verificar:

```
openssl crl -inform PEM -text -noout -in crl.pem
```


