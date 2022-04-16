## Storage route
Store files in the api's server

## Configuration
You can find the config file at [`api/config/storageConf.py`](https://github.com/Itz-fork/Nexa-APIs/tree/master/api/config/storageConf.py). It'll be something like this,

```python

# Config file of: "routes/storage.py"

# Path where the files should be stored
path_to = "Downloads"

# ID length, which will be passed secrets.token_urlsafe function
length = 16

# Size limit in bytes (Default to 500mb)
limit = 524288000
```

> **Tips** :bulb:
>
> - _You can also use nested dirs like `Somewhere/Downloads` in `path_to` variable_
> - _Use [convertlive](https://convertlive.com/u/convert/megabytes/to/bytes) when changing the `limit` varaible_


## Warning :warning: 
If you are deploying this on [Heroku](https://www.heroku.com/), your files will be deleted after a restart ([Read why?](https://devcenter.heroku.com/articles/active-storage-on-heroku))