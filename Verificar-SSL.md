openssl s_client -connect localhost:8140 -CAfile ca/ca_crt.pem 

Acessar com o curl:

curl https://localhost:8140 --cacert ca/ca_crt.pem --connect-to coldchain-vpn-server.sa-east-1.compute.internal:8140 --tls13-ciphers "TLS_AES_128_GCM_SHA256" -v