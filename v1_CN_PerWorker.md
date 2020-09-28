**[HOME](Home) > [CN](v1_CN_Home) > [PerWorker](#)**

# Nginx PerWorker

Nginx多进程下，每个worker开启监听不同端口，通过notify上报模块获取流所在的进程

Patch：基于Nginx-1.17.5增加补丁[per-worker-listen](https://github.com/chundonglinlin/nginx/wiki/instructions)

## PerWorker配置

* RTMP配置和HTTP配置
```bash
worker_processes 5;

events {
    # required by per_worker
    accept_mutex off;
}
rtmp {
    log_format log_bandwidth '{"app":"$app","name":"$name","bitrate":$bitrate,"args":"$args","timestamp":$ntp,"ts":"$time_local","type":"$command","remote_addr":"$remote_addr","domain":"$domain"}';
    access_log logs/bandwidth.log log_bandwidth trunc=60s;

    server {
        listen 1935;
        listen 9000 per_worker;
        serverid 000;
        out_queue 2048;
        server_name live.pingos.io;

        rtmp_auto_pull off;

        application live {
            live on;

            hls2 on;

            hls2_fragment 2000ms;
            hls2_max_fragment 3000ms;
            hls2_playlist_length 6000ms;

            mpegts_cache_time 20s;

            wait_key on;
            wait_video on;
            cache_time 1s;
            send_all on;
            low_latency off;
            fix_timestamp 2s;
            # h265 codecid, default 12
            hevc_codecid  12;
        }
    }
}
http {
    ...
    server {
        # usual listener
        listen 80;

        # per-worker listener
        # 1st worker will listen 8000
        # 2nd worker will listen 8001
        # 3rd worker will listen 8002
        # 4th worker will listen 8003
        # 5th worker will listen 8005
        listen 8000 per_worker;
        ...
    }
}
```
* 进程状态
```bash
[root@live-test-linux ~]# netstat -anp | grep nginx | grep LI
tcp        0      0 0.0.0.0:9000            0.0.0.0:*               LISTEN      30275/nginx: worker
tcp        0      0 0.0.0.0:9001            0.0.0.0:*               LISTEN      30276/nginx: worker
tcp        0      0 0.0.0.0:9002            0.0.0.0:*               LISTEN      30277/nginx: worker
tcp        0      0 0.0.0.0:9003            0.0.0.0:*               LISTEN      30278/nginx: worker
tcp        0      0 0.0.0.0:1935            0.0.0.0:*               LISTEN      16422/nginx: master
tcp        0      0 0.0.0.0:8080            0.0.0.0:*               LISTEN      30275/nginx: worker
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN      16422/nginx: master
tcp        0      0 0.0.0.0:8081            0.0.0.0:*               LISTEN      30276/nginx: worker
tcp        0      0 0.0.0.0:8082            0.0.0.0:*               LISTEN      30277/nginx: worker
tcp        0      0 0.0.0.0:8083            0.0.0.0:*               LISTEN      30278/nginx: worker
tcp        0      0 192.168.0.4:1935        106.38.115.14:12190     ESTABLISHED 30276/nginx: worker
[root@live-test-linux ~]#
```
