> apt-get install openvpn easy-rsa

> cd /etc/openvpn/

> nano vars

```
# Increase this to 2048 if you
# are paranoid.  This will slow
# down TLS negotiation performance
# as well as the one-time DH parms
# generation process.
export KEY_SIZE=4096
```

> source vars

> ./clean-all

> ./build-ca

> ./build-key-server nomduserveur

> ./build-key-pass client1

> openvpn --genkey --secret keys/ta.key

> ./build-dh

