Manifest is available in the link https://www.bungie.net/Platform/Destiny2/Manifest/. Currently this URL requires the `X-API-Key` header, but has no validation. So a simple request with an empty key would do.

```ps1
$response = Invoke-WebRequest 'https://www.bungie.net/Platform/Destiny2/Manifest/' `
    -Headers @{ 'X-API-Key' = '' }

$manifest = ($response.Content | ConvertFrom-Json -AsHashtable).Response
```

From there onwards, we have access to the definitions available in game. Bungie provides the data in SQLite or JSON. For better query performance, the SQLite database would be better, I presume. For ease of exploring, I am going with the JSON data.

```ps1
$manifest.Keys
```

<details>
<summary>Show command output</summary>

```
mobileGearAssetDataBases
mobileAssetContentPath
iconImagePyramidInfo
jsonWorldComponentContentPaths
mobileWorldContentPaths
version
mobileGearCDN
jsonWorldContentPaths
mobileClanBannerDatabasePath
```

---
</details>

Accessing `jsonWorldComponentContentPaths` seems to give us a more detailed list of data that we can access. There's about 73 information available at the moment.

```ps1
$manifest.jsonWorldComponentContentPaths.en.Keys
```

<details>
<summary>Show command output</summary>

```
DestinyRecordDefinition
DestinyEquipmentSlotDefinition
DestinyBreakerTypeDefinition
DestinySandboxPerkDefinition
DestinyChecklistDefinition
DestinyRewardItemListDefinition
DestinyPlugSetDefinition
DestinyLoreDefinition
DestinyStatGroupDefinition
DestinyTraitCategoryDefinition
DestinyLocationDefinition
DestinyObjectiveDefinition
DestinyStatDefinition
DestinyArtDyeReferenceDefinition
DestinySocketCategoryDefinition
DestinyProgressionMappingDefinition
DestinyItemTierTypeDefinition
DestinyUnlockValueDefinition
DestinyActivityTypeDefinition
DestinyMaterialRequirementSetDefinition
DestinyClassDefinition
DestinyActivityModifierDefinition
DestinyActivityDefinition
DestinyActivityGraphDefinition
DestinySocketTypeDefinition
DestinyItemCategoryDefinition
DestinyPowerCapDefinition
DestinyArtifactDefinition
DestinyActivityInteractableDefinition
DestinyDestinationDefinition
DestinyInventoryItemLiteDefinition
DestinyDamageTypeDefinition
DestinyRewardSourceDefinition
DestinyRaceDefinition
DestinyRewardMappingDefinition
DestinyPlatformBucketMappingDefinition
DestinyMedalTierDefinition
DestinyCollectibleDefinition
DestinyEntitlementOfferDefinition
DestinyUnlockExpressionMappingDefinition
DestinyUnlockEventDefinition
DestinyEnergyTypeDefinition
DestinySandboxPatternDefinition
DestinyBondDefinition
DestinyPlaceDefinition
DestinyRewardSheetDefinition
DestinyVendorDefinition
DestinyArtDyeChannelDefinition
DestinyPresentationNodeDefinition
DestinyCharacterCustomizationCategoryDefinition
DestinySeasonPassDefinition
DestinyProgressionDefinition
DestinyActivityModeDefinition
DestinyTraitDefinition
DestinyMilestoneDefinition
DestinyProgressionLevelRequirementDefinition
DestinyFactionDefinition
DestinyGenderDefinition
DestinyInventoryItemDefinition
DestinyNodeStepSummaryDefinition
DestinyAchievementDefinition
DestinyReportReasonCategoryDefinition
DestinySackRewardItemListDefinition
DestinyRewardAdjusterPointerDefinition
DestinySeasonDefinition
DestinyUnlockDefinition
DestinyRewardAdjusterProgressionMapDefinition
DestinyVendorGroupDefinition
DestinyInventoryBucketDefinition
DestinyMetricDefinition
DestinyTalentGridDefinition
DestinyCharacterCustomizationOptionDefinition
DestinyUnlockCountMappingDefinition
```

---
</details>

For starters, the `DestinyInventoryItemDefinition` is particularly interesting, since the weapons are in there. So we can download the JSON file first, and dissect them later.

```ps1
$inventoryUrl = $manifest.jsonWorldComponentContentPaths.en.DestinyInventoryItemDefinition

Invoke-WebRequest ('https://www.bungie.net' + $inventoryUrl) `
    -OutFile 'd2.json' `
    -Headers @{ 'Accept-Encoding' = 'gzip' }
```

`gzip` header is optional to save some bandwidth, but the JSON file will be super huge regardless, sitting at about 74.2 MB.

That's just a quick example for the inventory item definition JSON file, feel free to grab any other JSON file that's interesting.