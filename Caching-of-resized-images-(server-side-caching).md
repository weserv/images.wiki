The proxy caches images in different ways, depending on the rate of requests, no more than 31 days, most often at least 7 days.

The rules we use for server side caching are different from the ones you see in [the headers we provide for browsers](https://github.com/weserv/images/wiki/Browser-cache-control-headers-(client-side-caching)).  

We utilize [proxy-caching](https://www.nginx.com/blog/nginx-caching-guide/) in NGINX to accomplish this, on top of that, [CloudFlare](https://www.cloudflare.com) caches the most frequently accessed images globally.  

﻿The server will only initiate a refresh when all caches have expired, and only when the image is still being requested by end users.