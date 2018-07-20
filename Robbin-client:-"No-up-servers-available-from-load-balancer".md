Ribbon got the following out, when client1 try to call client2's /greeting

```
2018-07-19 18:01:32.230 DEBUG [em-client1,31c4d0806b2bfe22,36e819429ff09522,true] 11800 --- [o-auto-1-exec-1] o.s.web.client.RestTemplate              : Created GET request for "http://em-client2/greeting"
2018-07-19 18:01:32.231 DEBUG [em-client1,31c4d0806b2bfe22,36e819429ff09522,true] 11800 --- [o-auto-1-exec-1] o.s.web.client.RestTemplate              : Setting request Accept header to [text/plain, application/json, application/*+json, */*]
2018-07-19 18:01:32.360 DEBUG [em-client1,31c4d0806b2bfe22,36e819429ff09522,true] 11800 --- [o-auto-1-exec-1] o.s.web.client.RestTemplate              : GET request for "http://em-client2/greeting" resulted in 302 (Found)
```
and the root cause is from RobbinRule