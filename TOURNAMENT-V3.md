[docs](https://developer.riotgames.com/api-methods/#tournament-v3)

1. **/lol/tournament/v3/codes/{tournamentCode}**
    * Returns the tournament code DTO associated with a tournament code string.
    * getDTOByCode(code (string), cb)
    * Namespaced Functions: *Tournament.getDTOByCode, Tournament.DTO.by.code*
    * Example 1: ```k.Tournament.DTO.by.code('123123')```
2. **/lol/tournament/v3/lobby-events/by-code/{tournamentCode}**
    * Gets a list of lobby events by tournament code.
    * getLobbyListEventsByCode(code (string), cb)
    * Namespaced Functions: *Tournament.getLobbyListEventsByCode, Tournament.LobbyListEvents.by.code*
    * Example 1: ```k.Tournament.LobbyListEvents.by.code('123123')```