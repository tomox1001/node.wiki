## newrelic  
http://newrelic.com/  
  
ID:tomox1001@gmail.com  
PASS:口頭で伝えます

## kataribe
```bash
$ sudo cat /var/log/nginx/access.log | ./kataribe -f kataribe.toml
```

## mongo
```bash
# profiling on
db.setProfilingLevel(1)

# find slow query
db.system.profile.find();

# profiling off
db.setProfilingLevel(0)
```

## redis
```
redis-cli slowlog get 5
```

## log
### node
`/tmp/access.log`  
`/tmp/app.log`

### mongo
`/data/mongodb/logs`