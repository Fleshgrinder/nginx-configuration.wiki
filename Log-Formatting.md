This page contains information on [nginx](http://nginx.org/)’s log formatting as well as some pointers on how to transform [Apache HTTP Server](https://httpd.apache.org/) (httpd) [custom log formats](http://httpd.apache.org/docs/current/mod/mod_log_config.html) to nginx log formats.

## Error Log
The [**error log**](http://nginx.org/en/docs/ngx_core_module.html#error_log) of nginx is built-in and its format cannot be customized int the user’s configuration. This differs from httpd where users are able to customize the format via the [`ErrorLogFormat` directive](https://httpd.apache.org/docs/current/de/mod/core.html#errorlogformat). The reason for this is not documented, however, all log entries have a few things in common:

```
YYYY/MM/DD HH:MM:SS [LEVEL] PID#TID: *CID MESSAGE
```

Each log entry starts with a date and time followed by one of the [error log severity levels](http://nginx.org/en/docs/ngx_core_module.html#error_log) in square brackets which follow the [_syslog_ standard](https://en.wikipedia.org/wiki/Syslog#Severity_level) ([RFC 5424](https://tools.ietf.org/html/rfc5424)). The lowest level (`debug`) is only available if nginx was built with the `--debug` option enabled. More information is available at the [debugging log documentation page](http://nginx.org/en/docs/debugging_log.html).

The `PID` is the process identifier and the `TID` the thread identifier of the instance that logged the message. It is followed by the `*CID` which is the [global connection counter](https://github.com/nginx/nginx/blob/master/src/event/ngx_event.c#L47-L48) value.

The `MESSAGE` is free text that the nginx developer enter in the call to [`ngx_log_error`](https://github.com/nginx/nginx/blob/master/src/core/ngx_log.c#L215-L226). These messages are usually not parsed and should be simply logged as is.

## Access Log
The [**access log**](http://nginx.org/en/docs/http/ngx_http_log_module.html#access_log), in contrast to the error log, can be customized. The very common _combined_ log format is already predefined an built-in and it is the default format for all of nginx’s access log entries.

```
$remote_addr - $remote_user [$time_local] "$request" $status $body_bytes_sent "$http_referer" "$http_user_agent"
```

Note that nginx has no support for [IDENT](https://en.wikipedia.org/wiki/Ident_protocol) ([RFC 1413](https://www.ietf.org/rfc/rfc1413.txt)) and always uses `-` directly. IDENT is considered legacy and httpd defaults to [not using it by default](http://httpd.apache.org/docs/current/mod/mod_ident.html) as well.

## Rewrite Log
The [**rewrite log**](http://nginx.org/en/docs/http/ngx_http_rewrite_module.html#rewrite_log) is a special log