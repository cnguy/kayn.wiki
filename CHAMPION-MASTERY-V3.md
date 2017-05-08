[docs](https://developer.riotgames.com/api-methods/#champion-mastery-v3)

* [Get all champion mastery entries sorted by number of champion points descending.](#get-all-champion-mastery-entries-sorted-by-number-of-champion-points-descending)
* [Get a champion mastery by player ID and champion ID.](#get-a-champion-mastery-by-player-id-and-champion-id)
* [Get a player's total champion mastery score, which is the sum of individual champion mastery levels.](#get-a-player's-total-champion-mastery-score-which-is-the-sum-of-individual-champion-mastery-levels)

# Get all champion mastery entries sorted by number of champion points descending.
**/lol/champion-mastery/v3/champion-masteries/by-summoner/{summonerId}**

### Standard Params
N/A

### Object Param + Callback
* getChampMasteries({ region = this.defaultRegion, accountId/accId (int), id/summonerId/playerId (int), name (string), cb)
* Namespaced Functions: *ChampionMastery.getChampionMasteries, ChampionMastery.getAll, ChampionMastery.all, Summoner.getChampionMasteries, Summoner.championMasteries*

```javascript
k.ChampionMastery.all({ accId: 47776491 }, KindredAPI.print)

k.ChampionMastery.all({ id: 20026563 }, KindredAPI.print)

k.ChampionMastery.all({ name: 'Contractz' })
                 .then(data => console.log(data))
                 .catch(error => console.error(error))
```

2. **/lol/champion-mastery/v3/champion-masteries/by-summoner/{summonerId}/by-champion/{championId}**
    * Get a champion mastery by player id and champion id.(RPC)
    * getChampMastery({ region = this.defaultRegion, playerId (int), championId (int), options (object) }, cb)
    * Namespaced Functions: *ChampionMastery.getChampionMastery, ChampionMastery.get*
    * Example 1: ```k.ChampionMastery.get({ playerId: 20026563, championId: 203 }, KindredAPI.print)```
    * Example 2: ```k.ChampionMastery.get({ playerId: 20026563, championId: 203 }).then(data => console.log(data))```
3. **/lol/champion-mastery/v3/scores/by-summoner/{summonerId}**
    * Get a player's total champion mastery score, which is sum of individual champion mastery levels (RPC)
    * getTotalChampMasteryScore({ region = this.defaultRegion, accountId/accId (int), id/summonerId/playerId (int), name (string), options (object) }, cb)
    * Namespaced Functions: *ChampionMastery.getTotalChampMasteryScore, ChampionMastery.getTotalScore, ChampionMastery.totalScore, ChampionMastery.total, ChampionMastery.score, Summoner.getTotalChampionMasteryScore, Summoner.totalChampionMasteryScore*
    * Example 1: ```k.ChampionMastery.score({ id: 20026563 }, KindredAPI.print)```