WIP

```
apt-get -y -qq install \
  apache2 \
  apache2-bin \
  apache2-data \
  apache2-utils
a2enmod proxy
a2enmod proxy_http
a2enmod proxy_balancer
a2enmod lbmethod_byrequests
```

This can be used to validate configs etc, Apache is not running as a service in Docker!
```
apachectl restart
```

Apache runs as `www-data` in Ubuntu. To check access to dirs: `sudo -u www-data ls /src`.

### Resources

OGo WebServerResources should be served by a web server :-)

The default Ubuntu Apache config is in `/etc/apache2`, a vhost in `/etc/apache2/sites-available/000-default.conf`.
The port the server is running on is set in `/etc/apache2/ports.conf` (defaults to 80, might be better to set to sth else for Docker, e.g. 12000).

The virtual host needs:
```
<Directory "/src/OpenGroupware.org/Themes/WebServerResources/">
  Require all granted
</Directory>

Alias /OpenGroupware55.woa/WebServerResources/ \
      /src/OpenGroupware.org/Themes/WebServerResources/
```

Test: http://localhost:12000/OpenGroupware55.woa/WebServerResources/English.lproj/OGo.css



## Links

- old Apache 1.3 OGo docs w/ mod_ngobjweb: http://www.opengroupware.org/en/install/apache13.html
