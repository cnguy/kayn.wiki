[docs](https://developer.riotgames.com/api-methods/#tournament-v3)

Note that this section has two different namespaces (Match and Matchlist).
`id` parameter still refers to summonerId (not accountId).

* [Returns the tournament code DTO associated with a tournament code string.](#returns-the-tournament-code-dto-associated-with-a-tournament-code-string)
* [Gets a list of lobby events by tournament code.](#gets-a-list-of-lobby-events-by-tournament-code)

# Returns the tournament code DTO associated with a tournament code string.
**/lol/tournament/v3/codes/{tournamentCode}**

### Standard Params

* getDTOByCode(code (string), [cb])
* Namespaced Functions: *Tournament.getDTOByCode, Tournament.DTO.by.code*

```javascript
k.Tournament.DTO.by.code('123123')
```

### Object Param + Callback

N/A

# Gets a list of lobby events by tournament code.
**/lol/tournament/v3/lobby-events/by-code/{tournamentCode}**

### Standard Params

* getLobbyListEventsByCode(code (string), cb)
* Namespaced Functions: *Tournament.getLobbyListEventsByCode, Tournament.LobbyListEvents.by.code*

```javascript
k.Tournament.LobbyListEvents.by.code('123123')
```