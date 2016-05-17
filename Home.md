Welcome to the Squid-Tentacles wiki!

# Installation in brief

### Prerequisites
* Ubuntu 14.04 LTS or other shipped with Squid 3.2 and Python3 (otherwise would have to install them manually)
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