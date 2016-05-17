Welcome to the Squid-Tentacles wiki!

# Installation in brief

### Prerequisites
* Ubuntu 14.04 LTS or other shipped with Python3 and Squid 3.2 in repo (otherwise would have to install them manually)
* SSH access

### Python
1. Install virtualenv  
`sudo apt-get install python-virtualenv`

1. Create directory structure  
`mkdir /usr/local/bin/tentacles`  
`mkdir /usr/local/bin/tentacles/share`  
`mkdir /usr/local/bin/tentacles/test`  
`mkdir /usr/local/bin/tentacles/test-python`  
`mkdir /usr/local/bin/tentacles/www`  
`mkdir /usr/local/bin/tentacles/www/extjs`  
`mkdir /usr/local/bin/tentacles/www/redir`  
`cd /usr/local/bin/tentacles`

1. Create virtual environment  
`virtualenv --python=python3 python3`

1. Install python dev packages needed for future package compilation  
`sudo apt-get install python3-dev`

### NTP
NTP is crucial for Kerberos authentication.  

1. Install an NTP-client for time sync with AD DC  
`sudo apt-get install ntp`

1. Put DC FQDNs to **/etc/ntp.conf**  
`_server dc1.domain.local_`  
`_server dc2.domain.local_`

1. Restart ntp service  
`sudo service ntp restart`

1. Check syncronization  
`ntpq –p`

At this point the DCs listed above would be displayed with a slight time difference between them. 