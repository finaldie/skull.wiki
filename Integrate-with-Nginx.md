## Background
In some cases, users have to handle the http request/response, _Skull_ is not a full feature set of `http` service, since the HTTP standard is complex and with multi-versions exist, a better idea is to let the professional http service (like `Nginx`) to handle the complex stuff, and convert it a http/1.0 request to _Skull_.

### Quick Demo
[![skull with nginx](http://g.recordit.co/5iVgjLARQM.gif)]()

## How to
### Setup Nginx
For example, in _Ubuntu14.04_, after installing the `Nginx`, open its config file at `/etc/nginx/sites-available/default`, then put the following into global section:
```
upstream backend {
        server 127.0.0.1:7758;
}
```

And the following into `server` section:
```
        location /test {
                proxy_set_header X-Forwarded-For $remote_addr;
                proxy_pass http://backend;
        }
```

Then start the `Nginx`
```console
sudo service nginx start
```

### Create a _Python_ Module
OK, since `Nginx` is ready, now let's create a `Python` module to handle the http request from Nginx.

```console
final@ubuntu1404: ~/skull_tests/test>skull workflow -add
Allow concurrent? (y/n) y
Input the IDL name: example
Input Data Source: stdin? (y/n) n
Input Data Source: Network? (y/n) y
Input the port you want (1025-65535): 7758
Workflow added successfully

Note: All the workflow idls are in 'idls' folder
Note: Run 'skull module --add' to create a new module for it
final@ubuntu1404: ~/skull_tests/test>skull module -add
workflow [0]:
 - concurrent: 1
 - idl: example
 - port: 7758
 - modules:
   -

total 1 workflows

module name? test
which workflow you want add it to? 0
which language the module belongs to? (cpp|py) py
add module done
module [test] added successfully
final@ubuntu1404: ~/skull_tests/test>
```

Then replace `src/modules/test/module.py` with [example http module][1], then build and start skull:
```console
skull build
skull deploy
skull start
```

Now, use `curl -v "http://localhost/test?a=1"` to test it :) 

[1]: https://github.com/finaldie/skull/blob/master/src/user-py/share/module_http.py