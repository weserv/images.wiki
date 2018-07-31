The image proxy is free for use to anyone, and we offer it as-is, it’s just basic image resizing, available to anyone, easy to use. We try to keep everyone as happy as we can.

If you’re however interested in running the source code yourself, and use the service internally, the source code is hosted here:  

[https://github.com/weserv/images](https://github.com/weserv/images)  

The whole system is written in [Lua](https://www.lua.org) since [API 4](https://github.com/weserv/images/issues/141) ([API 3](https://github.com/weserv/images/tree/3.x) was in [PHP](http://php.net)). Images.weserv.nl utilizes [NGINX](http://nginx.org) for caching and [OpenResty](https://openresty.org/en/) to perform well under excessive load.