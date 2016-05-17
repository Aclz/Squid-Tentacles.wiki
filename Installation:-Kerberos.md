### Kerberos
We need Kerberos for several tasks: for Squid to authenticate proxy users and for stats web-interface also to authenticate plus to get user information from AD via LDAP.

1. First we need to install core packages to work with Kerberos  
`sudo apt-get install krb5-user`

1. Then open the **/etc/krb5.conf** and add DCs to the **[realms]** section  
`DOMAIN.NAME = {`  
`    kdc = dc1.domain.name`  
`    kdc = dc2.domain.name `  
`    }`