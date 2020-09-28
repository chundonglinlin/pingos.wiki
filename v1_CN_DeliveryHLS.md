**[HOME](Home) > [CN](v1_CN_Home) > [HLS](#)**

## HLS Introduction

有几个关键的参数，这些参数在Nginx的配置文件中都有配置项：
* EXT-X-TARGETDURATION：所有切片的最大时长。有些Apple设备这个参数不正确会无法播放。其会自动计算出ts文件的最大时长，然后更新m3u8时会自动更新这个值。用户不必自己配置。
* EXTINF：ts切片的实际时长，提供配置项hls_fragment，但实际上的ts时长还受gop影响，详见下面配置HLS的说明。
* ts文件的数目：可配置hls_window，指定m3u8中保存多少个切片，SRS会自动清理旧的切片。
* livestream-67.ts：Nginx会自动维护ts切片的文件名，在编码器重推之后，这个编号会继续增长，保证流的连续性。直到Nginx重启，这个编号才重置为0。

## HLS Config

* Syntax: hls on|off
* Context: rtmp, server, application

```bash
  hls on;
  hls_path /tmp/hls;
  hls_fragment 15s;
```

* http{}中添加配置供客户端播放使用

```bash
  http {
      ...
      server {
          ...
          location /hls {
              types {
                  application/vnd.apple.mpegurl m3u8;
              }
              root /tmp;
              add_header Cache-Control no-cache;

              # To avoid issues with cross-domain HTTP requests (e.g. during development)
              add_header Access-Control-Allow-Origin *;
          }
      }
  }
```

## hls_path

Syntax: hls_path path

Context: rtmp, server, application

* 设置hls playlist（m3u8）和fragment(ts)的路径。如果路径不存在，服务器会自动创建该路径。

## hls_playlist_length

Syntax: hls_playlist_length time

Context: rtmp, server, application

### Desc

* 设置HLS playlist 长度，也就是m3u8文件记录的播放时长。
* 默认值：30s






