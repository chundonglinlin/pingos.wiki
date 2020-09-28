**[HOME](Home) > [CN](v1_CN_Home) > [Log](#)**

# Nginx Log System


## 日志分析

### HLS+ Log

```bash
2020/09/28 15:12:05 [info] 16424#0: *346 hls-http: master_m3u8_handler| redirect url http://116.196.91.76:8081/hlsm/zjq.m3u8?session=1601277125t-2i-1p-346c, client: 106.38.115.14, server: , request: "GET /hlsm/zjq.m3u8 HTTP/1.1", host: "116.196.91.76:8081"
2020/09/28 15:12:05 [info] 16424#0: *346 client 106.38.115.14 closed keepalive connection
2020/09/28 15:12:24 [error] 16424#0: *347 hls-http: m3u8_handler| hls session 1601277125t-2i-1p-346c not found, client: 106.38.115.14, server: , request: "GET /hlsm/zjq.m3u8?session=1601277125t-2i-1p-346c HTTP/1.1", host: "116.196.91.76:8081"
2020/09/28 15:12:24 [info] 16424#0: *347 rtmp play filter, server: 0.0.0.0:1935, session: 000000000355B350, stream: 000/live/zjq
2020/09/28 15:12:24 [info] 16424#0: *347 mpegts-live: join| join 'zjq', server: 0.0.0.0:1935, session: 000000000355B350, stream: 000/live/zjq
2020/09/28 15:12:24 [info] 16424#0: *347 play: name='zjq' pargs='session=1601277125t-2i-1p-346c' app='live' args='' flashver='' swf_url='' tc_url='http://116.196.91.76/live' page_url='' acodecs=3575 vcodecs=252 scheme='http' domain='116.196.91.76' serverid='000' stream='000/live/zjq' groupid='', server: 0.0.0.0:1935, session: 000000000355B350, stream: 000/live/zjq
2020/09/28 15:12:24 [info] 16424#0: *347 gone 3367170, first 2822850, curr 3851370, server: 0.0.0.0:1935, session: 000000000355B350, stream: 000/live/zjq
2020/09/28 15:12:24 [info] 16424#0: *347 client 106.38.115.14 closed keepalive connection
2020/09/28 15:12:45 [alert] 16424#0: *347 hls-live: timeout| hls live timeout, 1601277165 - 1601277144 > 18., server: 0.0.0.0:1935, session: 000000000355B350, stream: 000/live/zjq
2020/09/28 15:12:45 [info] 16424#0: *347 finalize fake session, server: 0.0.0.0:1935, session: 000000000355B350, stream: 000/live/zjq
2020/09/28 15:12:45 [info] 16424#0: *347 disconnect, server: 0.0.0.0:1935, session: 000000000355B350, stream: 000/live/zjq
2020/09/28 15:12:45 [info] 16424#0: *347 rtmp close stream filter, server: 0.0.0.0:1935, session: 000000000355B350, stream: 000/live/zjq
```
