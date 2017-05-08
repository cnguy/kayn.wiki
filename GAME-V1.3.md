[docs](https://developer.riotgames.com/api-methods/#game-v1.3)

1. **/api/lol/{region}/v1.3/game/by-summoner/{summonerId}/recent**
    * Get recent games by summoner Id. (REST)
    * getRecentGames({ region, accountId/accId (int), id/summonerId/playerId (int), name (str) }, cb)
    * Namespaced Functions: *Game.getRecentGames, Game.getRecent, Game.recent, Game.get*
    * Example 1: ```k.Game.get({ summonerId: 20026563 }, KindredAPI.print)```
    * Example 2: ```k.Game.recent({ id: 20026563 }, KindredAPI.print)```