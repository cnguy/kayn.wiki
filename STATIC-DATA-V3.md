[docs](https://developer.riotgames.com/api-methods/#static-data-v3)

* [Retrieves champion list](#retrieves-champion-list)
* [Retrieves champion by ID.](#retrieves-champion-by-id)
* [Retrieves item list.](#retrieves-item-list)
* [Retrieves item by ID.](#retrieves-item-by-id)
* [Retrieve language strings data.](#retrieve-language-strings-data)
* [Retrieve supported languages data.](#retrieve-supported-languages-data)
* [Retrieve map data.](#retrieve-map-data)
* [Retrieves mastery list.](#retrieves-mastery-list)
* []()
* []()
* []()
* []()
* []()
* []()
* []()

# Retrieves champion list.
**/lol/static-data/v3/champions**

### Standard Params
* getStaticChampionList([options], [region], [cb])
* Namespaced Functions: *Static.Champion.list*

```javascript
k.Static.Champion.list({ champListData: 'all' }, KindredAPI.print)
k.Static.Champion.list(KindredAPI.print)
k.Static.Champion.list(REGIONS.KOREA, KindredAPI.print)
k.Static.Champion.list({ champListData: 'all' }, REGIONS.KOREA, KindredAPI.print)
```

### Object Param + Callback
* getChampionList({ region, options (object) }, cb)
* Namespaced Functions: *Static.getChampions, Static.champions*

```javascript
k.Static.champions(KindredAPI.print)

const koreaChampListConfig = {
  options: {
    champListData: 'all'
  },
  region: REGIONS.KOREA
}

k.Static.champions(koreaChampListConfig)
        .then(data => console.log(data))
        .catch(error => console.error(error))
```

# Retrieves champion by ID.
**/lol/static-data/v3/champions/{id}**

### Standard Params
* staticGetChampionById(id, [options], [region], [cb])
* Namespaced Functions: *Static.Champion.by.id*

```javascript
k.Static.Champion.by.id(497, REGIONS.KOREA, KindredAPI.print)
k.Static.Champion.by.id(497, { champData: 'all' }, KindredAPI.print)
```

### Object Param + Callback
* getChampion({ region, id/championId (int), options (object) }, cb)
* Namespaced Functions: *Static.getChampion, Static.champion*

```javascript
k.Static.champion({ id: 131 }, KindredAPI.print)

const config = {
    id: 131,
    options: {
        champData: 'enemytips',
        version: '7.7.1'
    },
    region: REGIONS.KOREA
}

k.Static.champion(config, KindredAPI.print)

const rakanConfig = {
  id: 497,
  options: {
    champData: 'all'
  },
  region: REGIONS.BRAZIL
}

k.Static.champion(rakanConfig)
        .then(data => console.log(data))
        .catch(err => console.error(err))
```

# Retrieves item list.
**/lol/static-data/v3/items**

### Standard Params
* getStaticItemList([options], [region], [cb])
* Namespaced Functions: *Static.Item.list*

```javascript
k.Static.Item.list(REGIONS.KOREA)
             .then(data => console.log(data))
             .catch(error => console.log(error))

k.Static.Item.list(KindredAPI.print)

k.Static.Item.list({ itemListData: 'all' }, KindredAPI.print)
```

### Object Param + Callback
* getItems({ region, options (object) }, cb)
* Namespaced Functions: *Static.getItems, Static.items*

```javascript
const config = {
    options: {
        itemListData: 'gold'
    },
    region: REGIONS.KOREA
}

k.Static.items(config, KindredAPI.print)
```

# Retrieves item by ID.
**/lol/static-data/v3/items/{id}**

### Standard Params
* getStaticItemById(id, [options], [region], [cb])
* Namespaced Functions: *Static.Item.by.id*

```javascript
k.Static.Item.by.id(3903)
             .then(data => console.log(data))
             .catch(error => console.error(error))
```

### Object Param + Callback
* getItem({ region, id/itemId (int), options (object) }, cb)
* Namespaced Functions: *Static.getItem, Static.item*

```javascript
k.Static.items(KindredAPI.print)

const config = {
    id: 3901,
    options: {
        itemData: ['image', 'gold']
    }
}

k.Static.item(config, KindredAPI.print)
```

# Retrieve language strings data.
**/lol/static-data/v3/language-strings**

### Standard Params
* getStaticLanguageString([options], [region], [cb])
* Namespaced Functions: *Static.LanguageString.list*

```javascript
k.Static.LanguageString.list(KindredAPI.print)
```

### Object Param + Callback
* getLanguageStrings({ region, options (object) }, cb)
* Namespaced Functions: *Static.getLanguageStrings, Static.languageStrings*

```javascript
k.Static.languageStrings(KindredAPI.print)
```

# Retrieve supported languages data.
**/lol/static-data/v3/languages**

### Standard Params
* getStaticLanguageList([region], [cb])
* Namespaced Functions: *Static.Language.list*

```javascript
k.Static.Language.list(KindredAPI.print)
```

### Object Param + Callback
* getLanguages({ region }, cb)
* Namespaced Functions: *Static.getLanguages, Static.languages*

```javascript
k.Static.languages()
        .then(data => console.log(data))
        .catch(err => console.error(err))
```

# Retrieve map data.
**/lol/static-data/v3/languages**

### Standard Params
* getStaticMapList([region], [cb])
* Namespaced Functions: *Static.Map.list*

```javascript
k.Static.Map.list(KindredAPI.print)
```

### Object Param + Callback
* getMapData({ region, options (object) }, cb)
* Namespaced Functions: *Static.getMapData, Static.mapData, Static.map, Static.maps*

```javascript
k.Static.mapData()
        .then(data => console.log(data))
        .catch(error => console.error(error))
```

# Retrieves mastery list.
**/lol/static-data/v3/masteries**

### Standard Params
* getStaticMasteryList([options], [region], [cb])
* Namespaced Functions: *Static.Mastery.list*

```javascript
k.Static.Mastery.list(KindredAPI.print)

k.Static.Mastery.list({ masteryListData: 'image' })
                .then(data => console.log(data))
                .catch(error => console.error(error))

k.Static.Mastery.list({ masteryListData: 'image' }, KindredAPI.print)
k.Static.Mastery.list({ masteryListData: 'image' }, REGIONS.KOREA, KindredAPI.print)
```

### Object Param + Callback
* getMasteryList({ region, options (object) }, cb)
* Namespaced Functions: *Static.getMasteries, Static.masteries*

```javascript
k.Static.masteries(KindredAPI.print)

const config = {
    region: REGIONS.BRAZIL,
    options: {
        masteryListData: 'image'
    }
}

k.Static.masteries(config, KindredAPI.print)
```

10. **/lol/static-data/v3/profile-icons**
    * Retrieve profile icons. (REST)
    * getStaticProfileIconList([options], [region], [cb])
        * Namespaced Functions: *Static.ProfileIcon.list*
        * Example 1: ```k.Static.ProfileIcon.list(KindredAPI.print)```
    * getProfileIcons({ region, options (object) }, cb)
        * Namespaced Functions:  *Static.getProfileIcons, Static.profileIcons*
        * Example 1: ```k.Static.profileIcons(KindredAPI.print)```
11. **/lol/static-data/v3/realms**
    * Retrieve realm data. (REST)
    * getStaticRealmList([region], [cb])
        * Namespaced Functions: *Static.Realm.list*
        * Example 1: ```k.Static.Realm.list(KindredAPI.print)```
        * Example 2: ```k.Static.Realm.list(REGIONS.KOREA, KindredAPI.print)```
    * getRealmData({ region }, cb)
        * Namespaced Functions: *Static.getRealmData, Static.realmData, Static.realm, Static.realms*
        * Example 1: ```k.Static.realmData().then(data => console.log(data))```
12. **/lol/static-data/v3/runes**
    * Retrieves rune list. (REST)
    * getStaticRuneList([region], [options], [cb])
        * Namespaced Functions: *Static.Rune.list*
        * Example 1: ```k.Static.Rune.list({ runeListData: 'image' }, KindredAPI.print)```
    * getRuneList({ region, options (object) }, cb)
        * Namespaced Functions: *Static.getRunes, Static.runes*
        * Example 1: ```k.Static.runes().then(data => console.log(data))```
        * Example 2: ```k.Static.runes({ options: { runeListData: 'basic' } }, KindredAPI.print)```
13. **/lol/static-data/v3/runes/{id}**
    * Retrieves rune by its unique id. (REST)
    * getStaticRuneById(id, [region], [options], [cb])
        * Namespaced Functions: *Static.Rune.by.id*
        * Example 1: ```k.Static.Rune.by.id(10002, { runeData: 'image' }, KindredAPI.print)```
    * getRune({ region, id/runeId (int), options (object) }, cb)
        * Namespaced Functions: *Static.getRune, Static.rune*
        * Example 1: ```k.Static.rune({ id: 10002 }, KindredAPI.print)```
        * Example 2: ```k.Static.rune({ id: 10001, options: { runeData: 'image' } }, KindredAPI.print)```
14. **/lol/static-data/v3/summoner-spells**
    * Retrieves summoner spell list. (REST)
    * getStaticSummonerSpellList([options], [region], [cb])
        * Namespaced Functions: *Static.SummonerSpell.list*
        * Example 1: ```k.Static.SummonerSpell.list(KindredAPI.print)```
        * Example 2: ```k.Static.SummonerSpell.list({ dataById: true }, KindredAPI.print)```
    * getSummonerSpells({ region, options (object) }, cb)
        * Namespaced Functions: *Static.getSummonerSpells, Static.summonerSpells, Static.spells*
        * Example 1: ```k.Static.spells(KindredAPI.print)```
        * Example 2: ```k.Static.spells({ options: { spellData: 'cost', dataById: true } }, KindredAPI.print)```
15. **/lol/static-data/v3/summoner-spells/{id}**
    * Retrieves summoner spell by its unique id. (REST)
    * getStaticSummonerSpellById(id, [options], [region], [cb])
        * Namespaced Functions: *Static.SummonerSpell.by.id*
        * Example 1: ```k.Static.SummonerSpell.by.id(3, { spellData: 'cooldown' }, KindredAPI.print)```
    * getSummonerSpell({ region, id/spellId/summonerSpellId (int), options (object) }, cb)
        * Namespaced Functions: *Static.getSummonerSpell, Static.summonerSpell, Static.spell*
        * Example 1: ```k.Static.spell({ id: 31 }, KindredAPI.print)```
        * Example 2: ```k.Static.spell({ id: 31, options: { spellData: 'cooldown' } }, KindredAPI.print)```
16. **/lol/static-data/v3/versions**
    * Retrieve version data. (REST)
    * getStaticVersionList([region], [cb])
        * Namespaced Functions: *Static.Version.list*
        * Example 1: ```k.Static.Version.list(KindredAPI.print)```
    * getVersionData({ region }, cb)
        * Namespaced Functions: *Static.getVersionData, Static.versionData, Static.version, Static.versions*
        * Example 1: ```k.Static.versions(rprint)```