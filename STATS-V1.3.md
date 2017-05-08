[docs](https://developer.riotgames.com/api-methods/#stats-v1.3)

1. **/api/lol/{region}/v1.3/stats/by-summoner/{summonerId}/ranked**
    * Get ranked stats by summoner Id. (REST)
    * getRankedStats({ region, id/summonerId/playerId (int), name (str), options (object) }, cb)
    * Namespaced Functions: *Stats.getRankedStats, Stats.ranked*
    * Example 1: ```k.Stats.ranked({ id: 20026563 }, KindredAPI.print)```
    * Example 2: ```k.Stats.ranked({ id: 20026563, options: { season: 'SEASON2016' } }, KindredAPI.print)```
2. **/api/lol/{region}/v1.3/stats/by-summoner/{summonerId}/summary**
    * Get player stats summaries by summoner Id. (REST)
    * getStatsSummary({ region, id/summonerId/playerId (int), name (str), options (object) }, cb)
    * Namespaced Functions: *Stats.getStatsSummary, Stats.summary*
    * Example 1: ```k.Stats.summary({ id: 20026563 }, KindredAPI.print)```