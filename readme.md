The response cache is now in `c:\Users\ASUS\Downloads\jq\jquery.js`, with all four features working. It passes a syntax check and 104 assertions in a jsdom smoke test with a fake XHR; it has not been run in a real browser or against a real server.

Two assertions failed on the first run. Both were mistakes in my test code (a miscounted call and a promise resolved with a jqXHR), so I fixed the tests and left the library unchanged.

## How to use it

```js
// Default cache: 5 minutes (change with $.ajaxCache.defaultTTL = ms)
$.ajax({ url: "/api/users", dataType: "json", localCache: true });

// Time-based cache: lifetime in milliseconds
$.ajax({ url: "/api/users", dataType: "json", cacheTTL: 30000 });

// Remove cache
$.ajaxCache.remove("/api/users"); // one URL
$.ajaxCache.remove({ url: "/api/users", data: { p: 1 } }); // URL + data
$.ajaxCache.remove(/\/api\//); // every matching URL
$.ajaxCache.clear(); // everything

// Refresh cache: force a network call and overwrite the entry
$.ajax({ url: "/api/users", dataType: "json", refreshCache: true });
$.ajaxCache.refresh("/api/users"); // returns the jqXHR, keeps the original TTL

// Extras
$.ajaxCache.has("/api/users"); // true if a live entry exists
$.ajax({ url, localCache: true, cacheKey: "users" }); // custom key
jqXHR.fromCache; // true when served from cache
$.ajaxSetup({ localCache: true }); // enable for all requests
```

The existing `cache` option is untouched, and requests that use none of the new options behave as before.

## Behaviour to know

- **What gets cached:** only successful (2xx) GET and HEAD responses. POST, script and JSONP requests are never cached, and errors are not stored.
- **Cache hits look like normal requests:** `beforeSend`, `success`, `complete`, promises, `statusCode` and the global ajax events all fire. Async requests still complete asynchronously.
- **Each hit gets its own parsed data:** the raw response is stored and re-converted, so one caller changing its JSON result does not affect another.
- **Failed refresh keeps the old entry.** A successful refresh restarts the expiry clock with the entry's original lifetime, unless you pass a new `cacheTTL`.
- **Keys use the URL as written:** `/api/users` and `http://host/api/users` are separate entries. The hash is ignored and GET data is part of the key.
- **Custom transports are skipped on a hit:** anything registered through `$.ajaxTransport` (mocking libraries, for example) does not see cached requests.

## Limits

- The cache lives in memory only, so it is cleared on page reload, and it has no size limit.
- Two identical requests sent before the first one returns both go to the network.
- A POST to a URL does not invalidate the cached GET for it; call `remove` or `refresh` yourself after writes.

## Differences from the plan

- `refreshCache: true` on its own now also stores the response; you do not need to add `localCache: true`.
- `$.ajaxCache.has` also accepts a regex, like `remove`.

## Housekeeping

- I edited `jquery.js` in place and made no backup; the folder has no git repo. Upgrading jQuery will drop these changes.
- The test files and a jsdom install are in `%TEMP%\jq-cache-test` (outside your project). You can rerun them with `node t1.js`, `node t2.js` and `node t3.js`, or delete the folder.
"# jqueryCache" 
