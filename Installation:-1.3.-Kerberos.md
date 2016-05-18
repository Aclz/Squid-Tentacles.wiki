We need Kerberos for several tasks: for Squid to authenticate proxy users and for stats web-interface also to authenticate plus to get user information from AD via LDAP.

1. First we need to install core packages to work with Kerberos:  
`$ sudo apt-get install krb5-user`

1. Then open the **/etc/krb5.conf** and add DCs to the **[realms]** section:  
`DOMAIN.NAME = {`  
`    kdc = dc1.domain.name`  
`    kdc = dc2.domain.name `  
`    }`

1. Check ticket acquisition:  
`$ kinit <domain-username>`

1. If there are no errors, look for obtained tickets:  
`$ klist`

1. If some tickets listed - all work as expected, can safely destroy them:  
`$ kdestroy`

1. At a domain controller create a proxy-server computer account and name it appropriately.

1. Generate a key file for further authorization:  
`> ktpass.exe /princ HTTP/<squidservername.domain.local@DOMAIN.LOCAL> /mapuser <squidservername$@DOMAIN.LOCAL> /crypto ALL /ptype KRB5_NT_PRINCIPAL /pass +rndpass /out C:\http.<squidservername>.keytab`  
Don't worry about possible warning messages as long as file was created.

1. Upload generated keytab file to **/etc** directory of our proxy server.

1. Check keytab file, with its aid let's try to get a Kerberos ticket:  
`$ kinit -V -k -t /usr/local/bin/tentacles/share/http.<squidservername>.keytab HTTP/<squidservername>.domain.local`  
`$ klist`

1. If some tickets listed - all work as expected, can safely destroy them again:  
`$ kdestroy`

1. Now its time to connect all this with python stuff. Let's first install all the necessary packages:  
`$ /usr/local/bin/tentacles/python2/bin/pip install gssapi ldap3`  
`Ldap3` is an essential package to read Active Directory objects and `gssapi` is the required dependency to use Kerberos LDAP authentication.

1. To test these lets edit the **VARIABLES** block of a test file  
`$ /usr/local/bin/tentacles/test/test_ldap_kerberos.py`  
and execute it. If you get a list of user objects and `klist` shows some tickets - we are on a right way.