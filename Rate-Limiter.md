So basically, I'm using [psuedonym117's Python wrapper](https://github.com/pseudonym117/Riot-Watcher)'s rate limiter class and modified it a bunch to make it work. I'm simply doing a primitive rate-limiting-by-timestamps approach, nothing fancy.

It's primitive and simply just bursts the requests all at once whenever possible.

# Note, a spaced-out rate limiter is in the works.

# Burst

So for example, with a rate limit of 10r/10s, say you want to send 35 requests almost all at the same time:
1. Request #1 is accepted, and your rate limit starts.
2. Requests #2-10 are accepted in almost the same second.
3. You are now rate limited until 10 seconds from Request #1.
4. Rate limit is now lifted.

5. Same as above (#+10).

6. Same as above (#+10).

7. Rate limit now lifted, and the Requests #31-35 are processed here and we're done.


Which should net us an execution time of around 30000ms + code execution in ms.

You can test out the rate limiter (and see that it supports simultaneous requests to multiple regions) with the following code:

```javascript
var num = 45 // # of requests

function count(err, data) {
  if (data) --num
  if (err) console.error(err)
  if (num == 0) console.timeEnd('api')
}

console.time('api')
for (var i = 0; i < 15; ++i) {
  k.Champion.list('na', count)
  k.Champion.list('kr', count)
  k.Champion.list('euw', count)
}
```
This should output something like ```api: 11820.972ms```.

```javascript
var num = 300 // # of requests

function count(err, data) {
  if (data) --num
  if (err) console.error(err)
  if (num == 0) console.timeEnd('api')
}

console.time('api')
for (var i = 0; i < 100; ++i) {
  k.Champion.list('na', count)
  k.Champion.list('kr', count)
  k.Champion.list('euw', count)
}
```
This should output something like ```api: 100186.515ms```.

To test that it works with retry headers, just run the program
while sending a few requests from your browser to intentionally
rate limit yourself.

Because of these lines, ```if (data) --num``` and ```if (num == 0) console.timeEnd('api')```, you can tell if all your requests went through.