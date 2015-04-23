reference: https://github.com/brandicted/nefertari-example/blob/master/README.md

## start the server

```bash
$pserve local.ini
2015-04-23 17:00:51,541 INFO  [nefertari_mongodb.signals][MainThread] signals.setup_es_signals_for: setup_es_signals_for: <class 'nefertari_mongodb.documents.ESBaseDocument'>
2015-04-23 17:00:51,644 INFO  [nefertari_mongodb.signals][MainThread] signals.setup_es_signals_for: setup_es_signals_for: <class 'example_api.model.base.ESBaseDocument'>
2015-04-23 17:00:51,645 INFO  [nefertari_mongodb.signals][MainThread] signals.setup_es_signals_for: setup_es_signals_for: <class 'example_api.model.story.Story'>
2015-04-23 17:00:51,673 INFO  [example_api][MainThread] __init__.includeme: example_api 0.1
2015-04-23 17:00:51,674 INFO  [nefertari][MainThread] __init__.includeme: nefertari 0.2.1
2015-04-23 17:00:51,702 INFO  [nefertari.elasticsearch][MainThread] elasticsearch.setup: Including ElasticSearch. {'hosts': 'localhost:9200', 'index_name': 'example_api', 'sniff': 'false', 'index.disable': 'false'}
2015-04-23 17:00:51,703 WARNI [example_api][MainThread] __init__.bootstrap: *** DEBUG DEBUG DEBUG mode ***
2015-04-23 17:00:52,102 INFO  [example_api][MainThread] __init__.initialize: Initializing
2015-04-23 17:00:52,102 INFO  [example_api][MainThread] __init__.initialize: Creating system user
2015-04-23 17:00:52,818 INFO  [nefertari.tweens][MainThread] tweens.post_tunneling: post_tunneling enabled
2015-04-23 17:00:52,818 INFO  [nefertari.tweens][MainThread] tweens.cache_control: cache_control enabled
2015-04-23 17:00:52,818 INFO  [nefertari.tweens][MainThread] tweens.get_tunneling: get_tunneling enabled
2015-04-23 17:00:52,819 INFO  [nefertari.tweens][MainThread] tweens.request_timing: request_timing enabled: slow_request_threshold = 2.0
Starting server in PID 2169.
serving on http://127.0.0.1:6543
```

## Check system user created

The user entry below is added to the **user** collection of the **example-api** DB of mongo.

```json
{ 
    "_id" : "system", 
    "_version" : NumberInt(0), 
    "stories" : [

    ], 
    "timestamp" : ISODate("2015-04-23T14:00:52.697+0000"), 
    "email" : "user@domain.com", 
    "password" : "$2a$10$3hhDZuweFBshHShQsmwWiucitKIGX7jFkhReIKTcSRqr12..eC8n2", 
    "first_name" : "", 
    "last_name" : "", 
    "groups" : [
        "admin"
    ], 
    "status" : "active", 
    "settings" : {

    }
}
```

## use the SQLA engine instead

### edit **local.ini** and change the default value of **nefertari.engine**

```python 
# Nefertari settings
#nefertari.engine = nefertari_mongodb
nefertari.engine = nefertari_sqla
```
### install postgresql-contrib that includes the hstore extension

sudo apt-get install postgresql postgresql-contrib

After creating postgres db **example_api** and a server restart, a user is inserted.

```
$ psql -d example_api                                                                                                                         
psql (9.3.6)
Type "help" for help.

example_api=# SELECT username, email, groups FROM users;
 username |      email      | groups  
----------+-----------------+---------
 system   | user@domain.com | {admin}
(1 row)

example_api=# 
```

