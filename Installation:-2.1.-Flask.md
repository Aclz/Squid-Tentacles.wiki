We need Flask microframework in order to implement the backend's RESTful interface.

1. Flask is a python packet, so we'd better install it with pep:  
`/usr/local/bin/tentacles/python3/bin/pip install flask`

1. Let's check if it already works with another test script:  
`/usr/local/bin/tentacles/test/test_flask.py`  
If you see a line `* Running on http://0.0.0.0:8080/ (Press CTRL+C to quit)`, it means that flask is running in debug mode under built-in werkzeug web-server. You may check it now by opening your proxy server's http://ip:8080 in web-browser. You shoud get a page with 'Flask works!' text.