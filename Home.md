Welcome to the localizator wiki!


## Known Issues ##

### invalid_grant ###

#### Log ####

``` 
Traceback (most recent call last):
 File "localizator/localizator.py", line 135, in <module>
   main()
 File "localizator/localizator.py", line 86, in main
   service , files = getFiles(service)
 File "localizator/localizator.py", line 70, in getFiles
   results = service.files().list(maxResults=10).execute()
 File "/usr/lib/python3.4/site-packages/oauth2client/util.py", line 137, in positional_wrapper
   return wrapped(*args, **kwargs)
 File "/usr/lib/python3.4/site-packages/googleapiclient/http.py", line 755, in execute
   method=str(self.method), body=self.body, headers=self.headers)
 File "/usr/lib/python3.4/site-packages/googleapiclient/http.py", line 93, in _retry_request
   resp, content = http.request(uri, method, *args, **kwargs)
 File "/usr/lib/python3.4/site-packages/oauth2client/client.py", line 633, in new_request
   self._refresh(request_orig)
 File "/usr/lib/python3.4/site-packages/oauth2client/client.py", line 876, in _refresh
   self._do_refresh_request(http_request)
 File "/usr/lib/python3.4/site-packages/oauth2client/client.py", line 933, in _do_refresh_request
   raise HttpAccessTokenRefreshError(error_msg, status=resp.status)
oauth2client.client.HttpAccessTokenRefreshError: invalid_grant
```

#### Solve ####

`$rm secret.json`