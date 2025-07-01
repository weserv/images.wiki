wsrv.nl disables 2 (default) settings regarding to cache-control. These are the ETag header, and the Last-Modified header.

We do set the Cache-Control header, which can be controlled via the [`&max-age=`](https://wsrv.nl/docs/format.html#cache-control) parameter. Allow me to explain this decision, using nginx and Apache configuration.

Consider the following nginx and Apache settings, these are identical to the settings we use:
```nginx
http {
    etag off; # Disable ETag header
    expires 1y; # Far-future expiration
}
```

```apache
Header unset ETag
FileETag None
Header set Cache-Control "max-age=31536000"
```

These directives completely disables ETags, so the browser is somewhat forced to listen to the Cache-Control header. It also tells the browser to cache the file 31536000 seconds, or 1 year.

Optional, we use multiple servers to serve static content, and we are not sure about the last-modified times those servers report, because each has his own version of the cache, so we also use:

```nginx
http {
    add_header Last-Modified "" always; # Always remove the Last-Modified header
}
```

```apache
Header unset Last-Modified
```

Which tells the webservers to not serve any Last-Modified headers, so browsers can only listen to the Cache-Control max-age header.

These settings are used by us on lots of high-traffic websites, and disabling the ETag and Last-Modified headers have certainly helped to reduce traffic to a fifth of what it used to be. Especially Internet Explorer is very sensitive to those settings.

The Yahoo Developer Network recommends turning off ETags because of this misbehavior:  
[Best practices for speeding up your web site - Disable ETags](https://developer.yahoo.com/performance/rules.html#etags).

Disabling Last-Modified will stop browsers from asking 304 Content Not Modified requests. In my
experience this is positive, because the webserver has fewer requests to process, and browsers rely more
on the Cache-Control settings you serve. But it may or may not suit you. Some browsers will try to
validate assets every few minutes if you serve them a "Last-Modified" header, and that's why I would
advise to disable the use of it completely.

If you want more information about the headers we serve, consider using [REDbot.org](https://redbot.org/) this will explain every header we serve, and why this is used. We also serve Cache-Control: public, this allows browsers to cache things even when accessing wsrv.nl over https://.

Let us know if you need more info. We are open for comments about the caching policies we use. We do run complete tests on server load, bandwidth, and CPU-cycles, for each header we place. Enabling 304 will generate 5 times more requests from browsers in our case, this could be different for your site, but I expect it to be the same.