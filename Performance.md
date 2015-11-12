## newrelic  
http://newrelic.com/

## kataribe
```bash
$ sudo cat /var/log/nginx/access.log | ./kataribe -f kataribe.toml
```

## mongo
```bash
# slow query log ON
db.setProfilingLevel(1,20)

db.system.profile.find();

# slow query log OFF
db.setProfilingLevel(0)
```

## log
### node
`/tmp/access.log`  
`/tmp/app.log`