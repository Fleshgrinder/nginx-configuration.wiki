This page contains information on [nginx](http://nginx.org/)’s log formatting as well as some pointers on how to transform [Apache HTTP Server](https://httpd.apache.org/) (httpd) [custom log formats](http://httpd.apache.org/docs/current/mod/mod_log_config.html) to nginx log formats.

## Error Log
The [**error log**](http://nginx.org/en/docs/ngx_core_module.html#error_log) of nginx is built-in and its format cannot be customized int the user’s configuration. This differs from httpd where users are able to customize the format via the [`ErrorLogFormat` directive](https://httpd.apache.org/docs/current/de/mod/core.html#errorlogformat). The reason for this is not documented, however, all log entries have a few things in common:

```
YYYY/MM/DD HH:MM:SS [LEVEL] PID#TID: *CID MESSAGE
```

Each log entry starts with a date and time followed by one of the [error log severity levels](http://nginx.org/en/docs/ngx_core_module.html#error_log) in square brackets:

1. `emerg`
2. `alert`
3. `crit`
4. `error`
5. `warn`
6. `notice`
7. `info`
8. `debug`

The lowest level (`debug`) is only available if nginx was built with the `--debug` option enabled. More information is available at the [debugging log documentation page](http://nginx.org/en/docs/debugging_log.html).

The `PID` is the process identifier and the `TID` the thread identifier of the instance that logged the message. It is followed by the `*CID` which is the [global connection counter](https://github.com/nginx/nginx/blob/master/src/event/ngx_event.c#L47-L48) value.

The `MESSAGE` is free text that the nginx developer enter in the call to [`ngx_log_error`](https://github.com/nginx/nginx/blob/master/src/core/ngx_log.c#L215-L226).

## Access Log
The [**access log**](http://nginx.org/en/docs/http/ngx_http_log_module.html#access_log) can be altered

## Rewrite Log
The [**rewrite log**](http://nginx.org/en/docs/http/ngx_http_rewrite_module.html#rewrite_log) is a special log