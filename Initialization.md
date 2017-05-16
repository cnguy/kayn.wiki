There are two ways of initializing Kindred.

The fast way is through the [QuickStart](https://github.com/ChauTNguyen/kindred-api/wiki) method.

The standard way is customizable, although it needs a bit of work still.

```javascript
var KindredAPI = require('kindred-api')

var RIOT_API_KEY = 'whatever'
var REGIONS = KindredAPI.REGIONS
var LIMITS = KindredAPI.LIMITS
var CACHE_TYPES = KindredAPI.CACHE_TYPES

/*
  Default region for every method call is NA,
  but is settable during initialization or through
  `setRegion(region)`.

  To NOT use the built-in rate limiter, do NOT pass in anything
  into `limits`. Same if you don't want to use the cache (`cacheOptions`).
*/
var k = new KindredAPI.Kindred({
  key: RIOT_API_KEY,
  defaultRegion: REGIONS.NORTH_AMERICA,
  debug: true, // shows status code, urls, and relevant headers
  limits: [ [10, 10], [500, 600] ], // dev key
  // 10 requests per 10 seconds, 500 requests per 10 minutes
  // You can just pass in LIMITS.DEV, LIMITS.PROD, 'dev', or 'prod' instead though.
  cacheOptions: CACHE_TYPES[0], // in memory,
  spread: true // put this if you want spread. Refer to `Rate Limiter` to kinda get a general overview of it.
  // refer to `Caching` section to see how to pass in your own timers
})

console.log(CACHE_TYPES)

// ['in-memory-cache', 'redis']
```