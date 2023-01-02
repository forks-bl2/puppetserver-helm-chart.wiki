```
root@puppet:/etc/puppetlabs/puppet/ssl# openssl rsa -noout -modulus -in private_keys/puppet.pem| openssl md5
(stdin)= dc9fbf1460395d60aa45dfa01b8b05d8
root@puppet:/etc/puppetlabs/puppet/ssl# openssl rsa -pubin -noout -modulus -in public_keys/puppet.pem| openssl md5
(stdin)= dc9fbf1460395d60aa45dfa01b8b05d8
root@puppet:/etc/puppetlabs/puppet/ssl# openssl x509 -noout -modulus -in certs/puppet.pem| openssl md5
(stdin)= dc9fbf1460395d60aa45dfa01b8b05d8
```