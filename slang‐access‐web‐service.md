The following supposes you have a corpus named "iatis_city" for the "slang" db. If not, you'll need to specify a valid name of a corpus for the db you use.)

# ping

* http://slang.otosense.ai:5000/ping
```
{
  "commit_info": {
    "slang": {
      "date": "2017-04-16 22:02:37", 
      "hash": "b868e009c81afc08613b7510e501d15c4fbdf80d"
    }
  }, 
  "documentation": "http://ec2-54-86-137-49.compute-1.amazonaws.com/thor/slang/wikis/slang-access-web-service", 
  "result": "pong", 
  "utc_date": "Sun, 16 Apr 2017 22:04:05 GMT"
}
```

# mgc_find

POST request. General route to get data from fv_mgc.

Essentially, the route passes on the POST data as arguments of the find() function of SlangControl.dacc's mgcs:
* s_mgc: Where sound segment information (_id, etc.) and tile annotations (snips, dist_to_scent, etc.) are stored.
* a_mgc: Where the sound segments' annotations are stored.
* m_mgc: Where data or reference to f_mgc data is stored

Most of the time, if you're referring to m_mgc, it is to get data (often from f_mgc): For actually getting data from m_mgc and f_mgc, you should access data that is available through SlangControl properties and methods, or through the the m_load API instead.
NOTE: At this time (2017-04-16) there is no m_load API yet.

You can have a look at the pymongo find() function (at the time of this writing, for pymongo version 2.6 only) queries to see what you can do. The only notable exception is that instead of using the "spec" field, use the "filt" field, and know that if you have a "count" field (values should be true or false), this has the effect (when count is true) to only give you a {"count": COUNT} of the number of docs that would be returned. Another notable exception is that to get all fields of the docs, you can specify {"fields": "all_fields"} in the filt.

## Number of docs in a_mgc
`curl -H "Content-Type: application/json" -X POST -d '{"count": true}' "http://slang.otosense.ai:5000/mgc_find/?db=slang&corpus=iatis_city&mgc=s_mgc"`
```
{
  "count": 26818
}
```

## first document (with all the fields)
`curl -H "Content-Type: application/json" -X POST -d '{"limit": 1, "fields": "all_fields"}' "http://slang.otosense.ai:5000/mgc_find/?db=slang&corpus=iatis_city&mgc=s_mgc"`
```
{
  "docs": [
    {
      "_id": "s3://iatis-city/learn_mode/sounds/city@otosense.com/loc_various/2008-11-17/1226911860327_1226911863327",
      "dist_to_scent": [
        0.006794604768834805,
        0.00680086132933397,
        0.006791673658951467,
        0.02229661373572357,
        etc.
      ],
      "snips": [
        168,
        168,
        168,
        168,
        etc.
      ]
    }
  ]
}

```
      
## all srefs of the annotations (a_mgc) that have aclass = iatis_tags and val.tag = 'background,bird':
`curl -H "Content-Type: application/json" -X POST -d '{"filt": {"aclass": "iatis_tags", "val.tag": "background,bird"}, "fields": {"_id": 0, "sref": 1}}' "http://slang.otosense.ai:5000/mgc_find/?db=slang&corpus=iatis_city&mgc=a_mgc"`
```
{
  "docs": [
    {
      "sref": "s3://iatis-city/learn_mode/sounds/city_pa1@otosense.com/96a1ba24a61d97f/2016-10-29/1477773734098_1477756142292"
    },
    {
      "sref": "s3://iatis-city/learn_mode/sounds/city_pa1@otosense.com/96a1ba24a61d97f/2016-11-10/1478807282667_1478789708232"
    },
    {
      "sref": "s3://iatis-city/learn_mode/sounds/city_pa1@otosense.com/96a1ba24a61d97f/2016-11-16/1479344299212_1479326733097"
    },
    {
      "sref": "s3://iatis-city/learn_mode/sounds/city_pa1@otosense.com/96a1ba24a61d97f/2016-12-14/1481750555379_1481732602591"
    },
    {
      "sref": "s3://iatis-city/learn_mode/sounds/city_pa1@otosense.com/96a1ba24a61d97f/2017-01-24/1485309434800_1485291441581"
    },
    {
      "sref": "s3://iatis-city/learn_mode/sounds/city_pa1@otosense.com/96a1ba24a61d97f/2017-01-24/1485309439411_1485291446559"
    },
    {
      "sref": "s3://iatis-city/learn_mode/sounds/city_pa1@otosense.com/96a1ba24a61d97f/2017-01-24/1485309444510_1485291451578"
    },
    {
      "sref": "s3://iatis-city/learn_mode/sounds/city_pa1@otosense.com/96a1ba24a61d97f/2017-02-05/1486337474381_1486319480364"
    }
  ]
}
```

# call_ctrl_method

Call "any" method of SlangControl. 
"Any" in quotes: It will only work for methods that can be called with jsonfiable arguments and return jsonfiable results (number, string, (python) dict naturally, plus other objects whose "jsonification" has been defined (in slang.ws.util.slang_access.to_jdict).

See available methods in the code of SlangControl: http://ec2-54-86-137-49.compute-1.amazonaws.com/thor/slang/blob/master/dacc/control.py

The parameters of the API can be placed in REST arguments (GET) and/or in POST json. If there are duplicate arguments, the one in the GET request will take priority.

All requests are relative to a particular db (default is "slang") and corpus (default is "test"). 

Can also call any method of object properties of a SlangControl object too, simply by specifying obj=NAME_OF_OBJECT in the request. Two notable object properties:

*  sdacc: A SlangDacc object that talks to the mongo data. See methods in the code, here: http://ec2-54-86-137-49.compute-1.amazonaws.com/thor/slang/blob/master/dacc/mg.py
* sound_dacc: A SoundDacc (at the time of writing this, there are two types: LocalSoundDacc, and IatisSoundDacc) object that take's care of sound access. See methods in the code, here: http://ec2-54-86-137-49.compute-1.amazonaws.com/thor/slang/blob/master/dacc/sound.py

## get_snips of an sref (sound):

* http://slang.otosense.ai:5000/call_ctrl_method/?db=slang&corpus=iatis_city&method=get_snips&sound=s3://iatis-city/learn_mode/sounds/city@otosense.com/loc_various/2008-11-17/1226911860327_1226911863327

```
{
  "data": [
    168, 
    168, 
    168, 
    168, 
    168, 
    1597, 
    1597, 
    etc.
```
Note that you can get the same result with a POST request, by doing:

Basically, the API request can be done through a GET or a POST, at your convenience. Obviously, sometimes (as in with complex data) it is more convenient to construct a JSON that will be used in a POST request.

`curl -H "Content-Type: application/json" -X POST -d '{"sound": "s3://iatis-city/learn_mode/sounds/city@otosense.com/loc_various/2008-11-17/1226911860327_1226911863327"}' "http://slang.otosense.ai:5000/call_ctrl_method/?db=slang&corpus=iatis_city&method=get_snips"`
```
{
  "data": [
    168, 
    168, 
    168, 
    168, 
    168, 
    1597, 
    1597, 
    etc.
```

## sound_dacc.sound_of_sref
But to call the "sound_of_sref" method of sound_dacc, you need to specify that it's a method of sound_dacc that you're looking for. 

* http://slang.otosense.ai:5000/call_ctrl_method/?db=slang&corpus=iatis_city&obj=sound_dacc&method=sound_of_sref&sref=s3://iatis-city/learn_mode/sounds/city@otosense.com/loc_various/2008-11-17/1226912160327_1226912163327
```
{
  "sr": 44100, 
  "wf": [
    0.36285400390625, 
    0.299346923828125, 
    0.223052978515625, 
    0.18707275390625, 
    0.19732666015625, 
    etc.
```

## sdacc.corpora_in_db
Similarly, to call "corpora_in_db" method of sdacc, you need to specify it's a method of sdacc you're referring to:
* http://slang.otosense.ai:5000/call_ctrl_method/?db=slang&corpus=test&obj=sdacc&method=corpora_in_db
```
{
  "data": [
    "c-airbus", 
    "city_pa1_b", 
    "test", 
    "city_pa1", 
    "iatis_devs_02", 
    "airbus_local", 
    "sound_corpus_01", 
    "iatis_city", 
    "CVR samples", 
    "iatis_devs"
  ]
}
```

By the way, the following shows how you can ask the "data" field to be called something else. This is applicable to any call_ctrl_method call (and other calls too).
* http://slang.otosense.ai:5000/call_ctrl_method/?db=slang&corpus=test&obj=sdacc&method=corpora_in_db&data_field=x
```
{
  "x": [
    "c-airbus", 
    "city_pa1_b", 
    "test", 
    "city_pa1", 
    "iatis_devs_02", 
    "airbus_local", 
    "sound_corpus_01", 
    "iatis_city", 
    "CVR samples", 
    "iatis_devs"
  ]
}
```

# get_ctrl_prop

Get a property of a SlangController.

## snip_count

snip_count returns a raw count {snip: count} of of the snips in the db/corpus/s_mgc collection.

* http://slang.otosense.ai:5000/get_ctrl_prop/?db=slang&corpus=iatis_city&prop=snip_count
```
{
  "\u0000": 3399, 
  "\u0001": 6109, 
  "\u0002": 1782, 
  "\u0003": 3760, 
  "\u0004": 115, 
  "\u0005": 69, 
  "\u0006": 1211, 
  "\u0007": 783, 
  "\b": 24, 
  "\t": 7799, 
   etc.
```

## snip_prob

snip_prob gives you probabilities {snip: probability_of_snip} of the snips in the db/corpus/s_mgc collection.
It should be approximately to what you'd get by asking for the raw snip counts, and dividing each count by the sum of the counts. The difference is that (1) it will give you probabilities for ALL possible snips of the system (determined by the n_snips of the snipper) and (2) before normalizing, all snip counts are incremented by 1 (this is too smooth the probabilities).

* http://slang.otosense.ai:5000/get_ctrl_prop/?db=slang&corpus=iatis_city&prop=snip_prob
```
{
  "\u0000": 0.0004631424432725427, 
  "\u0001": 0.0008322942142338929, 
  "\u0002": 0.00024287734598674813, 
  "\u0003": 0.0005123172732788332, 
  "\u0004": 1.580133041753381e-05, 
  "\u0005": 9.535285596787645e-06, 
  "\u0006": 0.00016509665919009465, 
  "\u0007": 0.00010679519868402161, 
  "\b": 3.405459141709873e-06, 
  "\t": 0.0010625032522134804,
   etc.
```

## snipper.n_snips

Just as with call_ctrl_method, we can get the property of properties of a SlangControl object as well. For example, the n_snips (the size of the "alphabet" of a slang system) is a property of SlangControl.snipper, and can be accessed as follows.

* http://slang.otosense.ai:5000/get_ctrl_prop/?db=slang&corpus=iatis_city&obj=snipper&prop=n_snips
```
2500
```