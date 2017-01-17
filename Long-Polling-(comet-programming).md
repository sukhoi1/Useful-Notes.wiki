### Long-polling (comet programming)

[Back to WebSockets](https://github.com/sukhoi1/Exam-70-486-web-app/wiki/Ch-1.6:-WebSocket)

**Relates topics**: async/await, SyncController, AsyncController, Thread.

***

<img src="http://1.bp.blogspot.com/-i79ElUMQ5Kk/UgrSYN8bXEI/AAAAAAAAA_A/u7o6ss2qkNk/s1600/simplexhalfduplexfullduplex.JPG"/>

* An HTTP operation is based on a request-response schema, which is always started by the client.

***

<img src="http://devgirl.org/wp-content/uploads/2009/07/picture-701.png" />

***

Implementing two-way communication:
* polling: request/response;
* long-polling ([comet programming](https://en.wikipedia.org/wiki/Comet_%28programming%29)): request/suspend/response;
     * [Example: HTTP Push from SQL Server — Comet SQL](https://www.codeproject.com/Articles/63568/HTTP-Push-from-SQL-Server-Comet-SQL)
* duplex.