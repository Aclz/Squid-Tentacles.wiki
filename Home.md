Welcome to the Squid-Tentacles wiki!

# Installation in brief

### Prerequisites
* Ubuntu 14.04 LTS or other shipped with Python3 and Squid 3.2 in repo (otherwise would have to install them manually)
* SSH access

### [[Python|Installation:-Python]]

### NTP
NTP is crucial for Kerberos authentication.  

1. Install an NTP-client for time sync with AD DC  
`sudo apt-get install ntp`

1. Put DC FQDNs to **/etc/ntp.conf**  
`server dc1.domain.local`  
`server dc2.domain.local`

1. Restart ntp service  
`sudo service ntp restart`

1. Check syncronization  
`ntpq –p`

At this point the DCs listed above would be displayed with a slight time difference between them.

### Kerberos
We need Kerberos for several tasks: for Squid to authenticate proxy users and for stats web-interface also to authenticate plus to get user information from AD via LDAP.

1. First we need to install core packages to work with Kerberos  
`sudo apt-get install krb5-user`

1. Then open the **/etc/krb5.conf** and add DCs to the **[realms]** section  
`DOMAIN.NAME = {`  
`    kdc = dc1.domain.name`  
`    kdc = dc2.domain.name `  
`    }`
