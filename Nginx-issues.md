# Issues

1. Upstream sent too big

 ```
[error] 13664#0: *190586 upstream sent too big header while reading response header from upstream, client:
```

 **SOLUTION:**
 Turn on nginx proxy buffering and increase buffer size in _nginx.conf_
```
 proxy_buffering            on;
 proxy_buffer_size          128k;
 proxy_buffers              4 256k;
 proxy_busy_buffers_size    256k;
```

