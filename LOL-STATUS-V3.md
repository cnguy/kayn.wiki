[docs](https://developer.riotgames.com/api-methods/#lol-status-v3)

* [Get League of Legends status for the given shard.](#get-league-of-legends-status-for-the-given-shard)

Because Status only has 1 endpoint, I decided to make `get` work if you just pass in a REGION as well.

# Get League of Legends status for the given shard.
**/lol/status/v3/shard-data**

### Standard Params

* getShardStatus([region], [cb])
* Namespaced Functions: *Status.getShardStatus, Status.getStatus, Status.get*

```javascript
k.Status.get()
        .then(data => console.log(data))
        .catch(error => console.error(error))

k.Status
 .get(REGIONS.KOREA)
 .then(data => console.log(data))
 .catch(error => console.error(error))

k.Status.get(REGIONS.EUROPE_WEST, KindredAPI.print)
k.Status.get(KindredAPI.print)
```

### Object Param + Callback
* getShardStatus({ region }, cb)
* Namespaced Functions: *Status.getShardStatus, Status.getStatus, Status.get*

```javascript
const config = {
    region: REGIONS.KOREA
}

k.Status
 .get(config)
 .then(data => console.log(data))
 .catch(error => console.error(error))

k.Status.get(KindredAPI.print)
```