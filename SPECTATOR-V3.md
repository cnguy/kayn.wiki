[docs](https://developer.riotgames.com/api-methods/#spectator-v3)

* [Get current game information for the given summoner ID.](#get-current-game-information-for-the-given-summoner-id)
* [Get list of featured games.](#get-list-of-featured-games)

# Get current game information for the given summoner ID.
**/lol/spectator/v3/active-games/by-summoner/{summonerId}**

### Standard Params

* 
* 

```javascript

```

### Object Param + Callback
* getCurrentGame({ region = this.defaultRegion, accountId/accId (int), id/summonerId/playerId (int), name (str) }, cb)
* Namespaced Functions: *CurrentGame.getCurrentGame, CurrentGame.get*

```javascript
k.CurrentGame.get({ name: 'Contractz' }, KindredAPI.print)
k.CurrentGame.get({ id: 32932398 }, KindredAPI.print)
```

# Get list of featured games.
**/lol/spectator/v3/featured-games**

### Standard Params

* listFeaturedGames([region], [cb])
* Namespaced Functions: *FeaturedGames.list*

```javascript
k.FeaturedGames.list(REGIONS.KOREA, KindredAPI.print)

k.FeaturedGames.list()
               .then(data => console.log(data))
               .catch(error => console.error(error))
```

### Object Param + Callback
* getFeaturedGames({ region }, cb)
* Namespaced Functions: *FeaturedGames.getFeaturedGames, FeaturedGames.get*

```javascript
k.FeaturedGames.get()
               .then(data => console.log(data))
               .catch(error => console.error(error))

k.FeaturedGames.get({ region: 'na' }, KindredAPI.print)
```
