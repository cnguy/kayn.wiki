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

# Get a champion mastery by player ID and champion ID.
**/lol/champion-mastery/v3/champion-masteries/by-summoner/{summonerId}/by-champion/{championId}**

### Standard Params
N/A

### Object Param + Callback
* getChampMastery({ region = this.defaultRegion, playerId (int), championId (int), options (object) }, cb)
* Namespaced Functions: *ChampionMastery.getChampionMastery, ChampionMastery.get*

```javascript
const config = {
    playerId: 20026563,
    championId: 203
}

k.ChampionMastery.get(config, KindredAPI.print)

k.ChampionMastery
 .get(config)
 .then(data => console.log(data))
 .catch(error => console.error(error))
```

# Get a player's total champion mastery score, which is the sum of individual champion mastery levels.
**/lol/champion-mastery/v3/scores/by-summoner/{summonerId}**

### Standard Params
N/A

### Object Param + Callback
* getTotalChampMasteryScore({ region = this.defaultRegion, accountId/accId (int), id/summonerId/playerId (int), name (string) }, cb)
* Namespaced Functions: Namespaced Functions: *ChampionMastery.getTotalChampMasteryScore, ChampionMastery.getTotalScore, ChampionMastery.totalScore, ChampionMastery.total, ChampionMastery.score, Summoner.getTotalChampionMasteryScore, Summoner.totalChampionMasteryScore*

```javascript
k.ChampionMastery.score({ id: 20026563 }, KindredAPI.print)
k.Summoner.totalChampionMasteryScore({ id: 20026563 }, KindredAPI.print)

const config = {
    region: REGIONS.KOREA,
    name: 'sktt1peanut'
}

k.ChampionMastery
 .totalScore(config)
 .then(data => console.log(data))
 .catch(error => console.error(error))
```