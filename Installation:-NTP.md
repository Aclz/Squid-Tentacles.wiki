## Installation: NTP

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