The proxy caches images in different ways, depending on the rate of requests, no more than 31 days, and at least 14 days. Most images refresh every 14 days.  

We utilize [fastcgi-caching](http://wiki.nginx.org/HttpFastcgiModule#fastcgi_cache) in NGINX to accomplish this, on top of that, [CloudFlare](https://www.cloudflare.com) caches the most frequently accessed images globally.  

﻿The server will only initiate a refresh when all caches have expired, and only when the image is still being requested by end users.