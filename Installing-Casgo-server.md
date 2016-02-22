```
# Each demon dir is owned by a unprivileged system daemon type user.

/demon/test1/cosgo.log (write access)
/demon/test1/cosgo (executable)
/demon/test1/templates/{index.html, error.html, form.html}
/demon/test1/static/{anything}

/demon/test2/cosgo.log (write access)
/demon/test2/cosgo (executable)
/demon/test2/templates/
/demon/test2/static/

/demon/test3/cosgo.log (write access)
/demon/test3/cosgo (executable)
/demon/test3/templates/
/demon/test3/static/
```

Then install script/upgrade to /usr/local/bin/cosgo-upgrade and same with launch to /usr/local/bin/cosgo-launch.

Run like this:
```
# COSGOPORT=8080 cosgo-upgrade <demonname>
```
