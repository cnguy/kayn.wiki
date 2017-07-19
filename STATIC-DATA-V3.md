[docs](https://developer.riotgames.com/api-methods/#static-data-v3)

[2.0.67](https://github.com/ChauTNguyen/kindred-api/commit/9cc9bf6123f0622126391901be48366d2ff64c1f) - All `champListData/runeList`-like options has been renamed to `tags`.

`tags` can take in an array or a single string.

* [Retrieves champion list](#retrieves-champion-list)
* [Retrieves champion by ID.](#retrieves-champion-by-id)
* [Retrieves item list.](#retrieves-item-list)
* [Retrieves item by ID.](#retrieves-item-by-id)
* [Retrieve language strings data.](#retrieve-language-strings-data)
* [Retrieve supported languages data.](#retrieve-supported-languages-data)
* [Retrieve map data.](#retrieve-map-data)
* [Retrieves mastery list.](#retrieves-mastery-list)
* [Retrieves mastery item by ID.](#retrieves-mastery-item-by-id)
* [Retrieve profile icons.](#retrieve-profile-icons)
* [Retrieve realm data.](#retrieve-realm-data)
* [Retrieves rune list.](#retrieves-rune-list)
* [Retrieves rune by ID.](#retrieves-rune-by-id)
* [Retrieves summoner spell list.](#retrieves-summoner-spell-list)
* [Retrieves summoner spell by ID.](#retrieves-summoner-spell-by-id)
* [Retrieve version data.](#retrieve-version-data)

# Retrieves champion list.
**/lol/static-data/v3/champions**

### Standard Params
* getStaticChampionList([options], [region], [cb])
* Namespaced Functions: *Static.Champion.list*

```javascript
k.Static.Champion.list({ tags: 'all' }, KindredAPI.print)
k.Static.Champion.list(KindredAPI.print)
k.Static.Champion.list(REGIONS.KOREA, KindredAPI.print)
k.Static.Champion.list({ tags: 'all' }, REGIONS.KOREA, KindredAPI.print)
```

### Object Param + Callback
* getChampionList({ region, options (object) }, cb)
* Namespaced Functions: *Static.getChampions, Static.champions*

```javascript
k.Static.champions(KindredAPI.print)

const koreaChampListConfig = {
  options: {
    tags: 'all'
  },
  region: REGIONS.KOREA
}

k.Static.champions(koreaChampListConfig)
        .then(data => console.log(data))
        .catch(error => console.error(error))

k.Static.Champion.list(function (err, data) {
  if (err) {
    console.error(err);
  }

  if (data) {
    console.log(data);
  }
})
```

# Retrieves champion by ID.
**/lol/static-data/v3/champions/{id}**

### Standard Params
* staticGetChampionById(id, [options], [region], [cb])
* Namespaced Functions: *Static.Champion.by.id*

```javascript
k.Static.Champion.by.id(497, REGIONS.KOREA, KindredAPI.print)
k.Static.Champion.by.id(497, { tags: 'all' }, KindredAPI.print)
```

### Object Param + Callback
* getChampion({ region, id/championId (int), options (object) }, cb)
* Namespaced Functions: *Static.getChampion, Static.champion*

```javascript
k.Static.champion({ id: 131 }, KindredAPI.print)

const config = {
    id: 131,
    options: {
        tags: 'enemytips',
        version: '7.7.1'
    },
    region: REGIONS.KOREA
}

k.Static.champion(config, KindredAPI.print)

const rakanConfig = {
  id: 497,
  options: {
    tags: 'all'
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

k.Static.Item.list({ tags: 'all' }, KindredAPI.print)
```

### Object Param + Callback
* getItems({ region, options (object) }, cb)
* Namespaced Functions: *Static.getItems, Static.items*

```javascript
const config = {
    options: {
        tags: 'gold'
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
        tags: ['image', 'gold']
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

k.Static.Mastery.list({ tags: 'image' })
                .then(data => console.log(data))
                .catch(error => console.error(error))

k.Static.Mastery.list({ tags: 'image' }, KindredAPI.print)
k.Static.Mastery.list({ tags: 'image' }, REGIONS.KOREA, KindredAPI.print)
```

### Object Param + Callback
* getMasteryList({ region, options (object) }, cb)
* Namespaced Functions: *Static.getMasteries, Static.masteries*

```javascript
k.Static.masteries(KindredAPI.print)

const config = {
    region: REGIONS.BRAZIL,
    options: {
        tags: 'image'
    }
}

k.Static.masteries(config, KindredAPI.print)
```

# Retrieves mastery item by ID.
**/lol/static-data/v3/masteries/{id}**

### Standard Params
* getStaticMasteryById(id, [options], [region], [cb])
* Namespaced Functions: *Static.Mastery.by.id*

```javascript
const id = 6323

k.Static.Mastery.by.id(id, { tags: 'image' }, KindredAPI.print)

k.Static.Mastery.by.id(id)
 .then(data => console.log(data))
 .catch(error => console.error(error))
 
const options = {
    tags: ['image', 'sanitizedDescription']
}

k.Static.Mastery.by.id(id, options, KindredAPI.print)
```

### Object Param + Callback
* getMastery({ region, id/masteryId (int), options (object) }, cb)
* Namespaced Functions: *Static.getMastery, Static.mastery*

```javascript
k.Static.mastery({ id: 6323 }, KindredAPI.print)

const config = {
    id: 6323,
    region: REGIONS.NORTH_AMERICA,
    options: {
        tags: ['image', 'sanitizedDescription']
    }
}

k.Static.mastery(config, KindredAPI.print)
```

# Retrieve profile icons.
**/lol/static-data/v3/profile-icons**

### Standard Params
* getStaticProfileIconList([options], [region], [cb])
* Namespaced Functions: *Static.ProfileIcon.list*

```javascript
k.Static.ProfileIcon.list(KindredAPI.print)
```

### Object Param + Callback
* getProfileIcons({ region, options (object) }, cb)
* Namespaced Functions:  *Static.getProfileIcons, Static.profileIcons*

```javascript
k.Static.profileIcons(KindredAPI.print)

const config = {
  options: {
    version: '7.9.1',
    locale: 'ko_KR'
  }
}

k.Static.profileIcons(config, KindredAPI.print)
```

# Retrieve realm data.
**/lol/static-data/v3/profile-icons**

### Standard Params
* getStaticRealmList([region], [cb])
* Namespaced Functions: *Static.Realm.list*

```javascript
k.Static.Realm.list(KindredAPI.print)
k.Static.Realm.list(REGIONS.KOREA, KindredAPI.print)
```

### Object Param + Callback
* getRealmData({ region }, cb)
* Namespaced Functions: *Static.getRealmData, Static.realmData, Static.realm, Static.realms*

```javascript
k.Static.realmData().then(data => console.log(data))
```

# Retrieves rune list.
**/lol/static-data/v3/runes**

### Standard Params
* getStaticRuneList([region], [options], [cb])
* Namespaced Functions: *Static.Rune.list*

```javascript
k.Static.Rune.list({ tags: 'image' }, KindredAPI.print)
```

### Object Param + Callback
* getRuneList({ region, options (object) }, cb)
* Namespaced Functions: *Static.getRunes, Static.runes*

```javascript
k.Static.runes().then(data => console.log(data))

const config = {
    options: {
        tags: ['basic', 'sanitizedDescription']
    },
    region: REGIONS.KOREA
}

k.Static.runes(config, KindredAPI.print)
```

# Retrieves rune by ID.
**/lol/static-data/v3/runes/{id}**

### Standard Params
* getStaticRuneById(id, [region], [options], [cb])
* Namespaced Functions: *Static.Rune.by.id*

```javascript
const rune = 10002

k.Static.Rune.by.id(rune, { tags: 'image' }, KindredAPI.print)
k.Static.Rune.by.id(rune)
 .then(data => console.log(data))
 .catch(error => console.error(error))
```

### Object Param + Callback
* getRune({ region, id/runeId (int), options (object) }, cb)
* Namespaced Functions: *Static.getRune, Static.rune*

```javascript
k.Static.rune({ id: 10002 }, KindredAPI.print)

const config = {
    id: 10001,
    options: {
        tags: 'image',
        version: '7.9.1'
    },
    region: REGIONS.KOREA
}

k.Static.rune(config, KindredAPI.print)
```

# Retrieves summoner spell list.
**/lol/static-data/v3/summoner-spells**

### Standard Params
* getStaticSummonerSpellList([options], [region], [cb])
* Namespaced Functions: *Static.SummonerSpell.list*

```javascript
k.Static.SummonerSpell.list(KindredAPI.print)
k.Static.SummonerSpell.list({ dataById: true }, KindredAPI.print)
k.Static.SummonerSpell.list(REGIONS.KOREA, KindredAPI.print)
k.Static.SummonerSpell.list({ dataById: true }, REGIONS.KOREA, KindredAPI.print)
```

### Object Param + Callback
* getSummonerSpells({ region, options (object) }, cb)
* Namespaced Functions: *Static.getSummonerSpells, Static.summonerSpells, Static.spells*

```javascript
k.Static.spells(KindredAPI.print)

const options = {
    tags: 'cost',
    dataById: true
}

k.Static.spells({ options }, KindredAPI.print)
```

# Retrieves summoner spell by ID.
**/lol/static-data/v3/summoner-spells/{id}**

### Standard Params
* getStaticSummonerSpellById(id, [options], [region], [cb])
* Namespaced Functions: *Static.SummonerSpell.by.id*

```javascript
const spell = 3
k.Static.SummonerSpell.by.id(spell, { tags: 'cooldown' }, KindredAPI.print)
k.Static.SummonerSpell.by.id(spell, KindredAPI.print)
k.Static.SummonerSpell.by.id(spell, REGIONS.KOREA, KindredAPI.print)
```

### Object Param + Callback
* getSummonerSpell({ region, id/spellId/summonerSpellId (int), options (object) }, cb)
* Namespaced Functions: *Static.getSummonerSpell, Static.summonerSpell, Static.spell*

```javascript
k.Static.spell({ id: 31 }, KindredAPI.print)

const region = REGIONS.BRAZIL

const config = {
    id: 31,
    region: REGIONS.BRAZIL,
    options: {
        tags: 'cooldown'
    }
}

k.Static.spell(config, KindredAPI.print)
```

# Retrieve version data.
**/lol/static-data/v3/versions**

### Standard Params
* getStaticVersionList([region], [cb])
* Namespaced Functions: *Static.Version.list*

```javascript
k.Static.Version.list(KindredAPI.print)
k.Static.Version.list(REGIONS.KOREA, KindredAPI.print)
```

### Object Param + Callback
* getVersionData({ region }, cb)
* Namespaced Functions: *Static.getVersionData, Static.versionData, Static.version, Static.versions*

```javascript
k.Static.versions(KindredAPI.print)
```