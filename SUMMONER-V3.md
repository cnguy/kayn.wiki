[docs](https://developer.riotgames.com/api-methods/#summoner-v3)

* [Get a summoner by account ID.](#get-a-summoner-by-account-id)
* [Get a summoner by summoner name.](#get-a-summoner-by-summoner-name)
* [Get a summoner by summoner ID.](#get-a-summoner-by-summoner-id)

# Get a summoner by account ID.
**/lol/summoner/v3/summoners/by-account/{accountId}**

### Object Param + Callback
* getSummoner({ region, accountId/accId (int), name (str) }, cb)
* Namespaced Functions: *Summoner.getSummoner, Summoner.get*

```javascript
k.Summoner.get({ accountId: 123123 }, KindredAPI.print)
```

### Standard Params
* getSummonerByAccountId(accId, [region], [cb])
* Namespaced Functions: *Summoner.by.account*

```javascript
k.Summoner.by.account(47776491, KindredAPI.print)
k.Summoner.by.account(47776491, REGIONS.NORTH_AMERICA, KindredAPI.print)

k.Summoner.by.account(47776491)
          .then(data => console.log(data))
          .catch(error => console.error(error))
```

# Get a summoner by summoner name.
**/lol/summoner/v3/summoners/by-name/{summonerName}**

### Object Param + Callback
* getSummoner({ region, id/summonerId/playerId (int) }, cb)
* Namespaced Functions: *Summoner.getSummoner, Summoner.get*

```javascript
k.Summoner.get({ name: 'Contractz' }, KindredAPI.print)
```

### Standard Params
* getSummonerByName(name, [region], [cb])
* Namespaced Functions: *Summoner.by.name*

```javascript
k.Summoner.by.name('Contractz', KindredAPI.print)
k.Summoner.by.name('Contractz', REGIONS.NORTH_AMERICA, KindredAPI.print)

k.Summoner.by.name('Contractz')
          .then(data => console.log(data))
          .catch(error => console.error(error))
```

# Get a summoner by summoner ID.
**/lol/summoner/v3/summoners/{summonerId}**

### Object Param + Callback
* getSummoner({ region, id/summonerId/playerId (int) }, cb)
* Namespaced Functions: *Summoner.getSummoner, Summoner.get*

```javascript
k.Summoner.get({ id: 20026563 }, KindredAPI.print)
```

### Standard Params
* getSummonerById(id, [region], [cb])
* Namespaced Functions: *Summoner.by.id*

```javascript
k.Summoner.by.id(32932398, REGIONS.NORTH_AMERICA, KindredAPI.print)
```