Howto create a Root CA certificate and sign your own (localhost) web certificates

Using OpenSSL:

1. Create the private key for your Root CA:

`jbilander@apollo:~$ sudo -s` <br />
`root@apollo:~#`  <br />
`root@apollo:~# cd /etc/ssl/private/` <br />
`root@apollo:/etc/ssl/private# openssl genrsa -des3 -out myCA.key 2048`

```
Generating RSA private key, 2048 bit long modulus (2 primes)
......+++++
............+++++
e is 65537 (0x010001)
Enter pass phrase for myCA.key:
Verifying - Enter pass phrase for myCA.key:

root@apollo:/etc/ssl/private#
root@apollo:/etc/ssl/private# ls -al
total 10
drwx--x--- 2 root ssl-cert    4 Dec 27 10:10 .
drwxr-xr-x 4 root root        5 Nov  2 20:27 ..
-rw------- 1 root root     1743 Dec 27 10:11 myCA.key
-rw-r----- 1 root ssl-cert 1708 Nov 28  2018 ssl-cert-snakeoil.key
```

2. Generate a root certificate:

`root@apollo:/etc/ssl/private# openssl req -x509 -new -nodes -key myCA.key -sha256 -days 7000 -out ../certs/myCA.pem`

```
Enter pass phrase for myCA.key:
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:SE
State or Province Name (full name) [Some-State]:Stockholm
Locality Name (eg, city) []:Stockholm
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Local Ltd.
Organizational Unit Name (eg, section) []:Local Security Division
Common Name (e.g. server FQDN or YOUR name) []:Local Root CA
Email Address []:noreply@localhost
root@apollo:/etc/ssl/private#
```

3. Verify the newly created root certificate looks ok:

`root@apollo:/etc/ssl/private# openssl x509 -in ../certs/myCA.pem -text`

```
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            3c:2c:c8:d4:c9:78:ac:91:e5:da:28:1f:1a:1b:58:1b:ff:8e:85:ab
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: C = SE, ST = Stockholm, L = Stockholm, O = Local Ltd., OU = Local Security Division, CN = Local Root CA, emailAddress = noreply@localhost
        Validity
            Not Before: Dec 27 09:30:26 2022 GMT
            Not After : Feb 25 09:30:26 2042 GMT
        Subject: C = SE, ST = Stockholm, L = Stockholm, O = Local Ltd., OU = Local Security Division, CN = Local Root CA, emailAddress = noreply@localhost
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                RSA Public-Key: (2048 bit)
                Modulus:
                    00:cc:4e:a7:d8:68:24:7e:66:c2:25:9e:8f:44:a7:
                    2c:03:47:8e:e5:9d:0d:bb:c9:7c:18:bc:09:fb:b6:
                    ...
                    ...
```

Congratulations, you’re now a CA.

4. Now create the certificate to be used in localhost

`root@apollo:/etc/ssl/private# openssl genrsa -out localhost.key 2048`

or

`root@apollo:/etc/ssl/private# openssl genrsa -des3 -out localhost.key 2048`

note:
use `-des3` flag if you want to encrypt the key, it's the recommended way but can make config more challenging to get working since the pass-phrase must be handled by the server using the cert and key.

```
root@apollo:/etc/ssl/private# openssl genrsa -out localhost.key 2048
Generating RSA private key, 2048 bit long modulus (2 primes)
.......+++++
........................+++++
e is 65537 (0x010001)
root@apollo:/etc/ssl/private#
```

5. Create the CSR (Certificate Signing Request) for creating a localhost cert

`root@apollo:/etc/ssl/private# openssl req -key localhost.key -new -out localhost.csr`

```
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:SE
State or Province Name (full name) [Some-State]:Stockholm
Locality Name (eg, city) []:Stockholm
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Local AB
Organizational Unit Name (eg, section) []:Local Section
Common Name (e.g. server FQDN or YOUR name) []:localhost
Email Address []:certs@localhost

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:
root@apollo:/etc/ssl/private#
```
