Manifest is available in https://www.bungie.net/Platform/Destiny2/Manifest/. Currently this URL requires the `X-API-Key` header, but does no validation. So a simple request with empty key would do.

```ps1
$manifest = Invoke-RestMethod 'https://www.bungie.net/Platform/Destiny2/Manifest/' `
    -Headers @{ 'X-API-Key' = '' }
```

From there onwards, we have access to the definitions available in game. There is SQLite or JSON data. For better query performance, the SQLite database would be better, I presume. For ease of reading, I am going with the JSON data.

```ps1
$manifest.Response | Get-Member -MemberType NoteProperty | Select-Object 'Name'
```

```
Name
----
iconImagePyramidInfo
jsonWorldComponentContentPaths
jsonWorldContentPaths
mobileAssetContentPath
mobileClanBannerDatabasePath
mobileGearAssetDataBases
mobileGearCDN
mobileWorldContentPaths
version
```

Accessing `jsonWorldComponentContentPaths` seems to give us a more detailed list of data that we can access. There's about 73 information available at the moment.

```ps1
$manifest.Response.jsonWorldComponentContentPaths.en | Get-Member -MemberType NoteProperty | Select-Object 'Name'
```

```
Name
----
DestinyAchievementDefinition
DestinyActivityDefinition
DestinyActivityGraphDefinition
DestinyActivityInteractableDefinition
DestinyActivityModeDefinition
DestinyActivityModifierDefinition
DestinyActivityTypeDefinition
DestinyArtDyeChannelDefinition
DestinyArtDyeReferenceDefinition
DestinyArtifactDefinition
...
```

For starters, the `DestinyInventoryItemDefinition` is particularly interesting, since the weapons are in there. So we can download the JSON file, and dissect them later.

```ps1
$inventoryUrl = $manifest.Response.jsonWorldComponentContentPaths.en.DestinyInventoryItemDefinition

Invoke-WebRequest ('https://www.bungie.net' + $inventoryUrl) `
    -OutFile 'd2.json' `
    -Headers @{ 'Accept-Encoding' = 'gzip' }
```

`gzip` header is optional to save some bandwidth, but the JSON file will be super huge regardless, sitting at about 74.2 MB.

That's just a quick example for the inventory item definition, feel free to grab any other JSON file.