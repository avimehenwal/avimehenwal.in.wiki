#### PasteDeploy
PasteDeploy is a library used by Pyramid which makes it possible to configure WSGI components together declaratively within an .ini file. It was developed by Ian Bicking.

#### Waitress
Waitress (WSGI server) is meant to be a production-quality pure-Python WSGI server with very acceptable performance. Used py pserve on default in [server:main] config.
For production systems, Apache can serve python application `mod_wsgi` and `Green Unicorn`

|Pyramid P* Scripts | description |
|-------------------|-------------|
|pcreate  ||
|pserve   | calls PasteDeploy to read ini file and start waitress |
|proutes  ||
| pviews  ||
|ptweens  ||
|$VENV/bin/pdistreport||

1. Virtual Hosting
2. Sub Requests
3. 