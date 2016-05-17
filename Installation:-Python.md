## Installation: Python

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