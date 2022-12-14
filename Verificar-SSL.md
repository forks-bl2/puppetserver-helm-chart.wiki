openssl s_client -connect localhost:8140 -CAfile ca/ca_crt.pem 

Acessar com o curl:

curl https://localhost:8140 --cacert ca/ca_crt.pem --tls13-ciphers "TLS_AES_128_GCM_SHA256" -v