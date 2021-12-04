Manifest is available in the link https://www.bungie.net/Platform/Destiny2/Manifest/. Currently this URL requires the `X-API-Key` header, but has no validation. So a simple request with an empty key would do.

```ps1
$manifest = Invoke-RestMethod 'https://www.bungie.net/Platform/Destiny2/Manifest/' `
    -Headers @{ 'X-API-Key' = '' }
```

From there onwards, we have access to the definitions available in game. Bungie provides the data in SQLite or JSON. For better query performance, the SQLite database would be better, I presume. For ease of exploring, I am going with the JSON data.

```ps1
$manifest.Response | Get-Member -MemberType NoteProperty | Select-Object 'Name'
```

<details>
<summary>Show command output</summary>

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

---
</details>

Accessing `jsonWorldComponentContentPaths` seems to give us a more detailed list of data that we can access. There's about 73 information available at the moment.

```ps1
$manifest.Response.jsonWorldComponentContentPaths.en | Get-Member -MemberType NoteProperty | Select-Object 'Name'
```

<details>
<summary>Show command output</summary>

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
DestinyBondDefinition
DestinyBreakerTypeDefinition
DestinyCharacterCustomizationCategoryDefinition
DestinyCharacterCustomizationOptionDefinition
DestinyChecklistDefinition
DestinyClassDefinition
DestinyCollectibleDefinition
DestinyDamageTypeDefinition
DestinyDestinationDefinition
DestinyEnergyTypeDefinition
DestinyEntitlementOfferDefinition
DestinyEquipmentSlotDefinition
DestinyFactionDefinition
DestinyGenderDefinition
DestinyInventoryBucketDefinition
DestinyInventoryItemDefinition
DestinyInventoryItemLiteDefinition
DestinyItemCategoryDefinition
DestinyItemTierTypeDefinition
DestinyLocationDefinition
DestinyLoreDefinition
DestinyMaterialRequirementSetDefinition
DestinyMedalTierDefinition
DestinyMetricDefinition
DestinyMilestoneDefinition
DestinyNodeStepSummaryDefinition
DestinyObjectiveDefinition
DestinyPlaceDefinition
DestinyPlatformBucketMappingDefinition
DestinyPlugSetDefinition
DestinyPowerCapDefinition
DestinyPresentationNodeDefinition
DestinyProgressionDefinition
DestinyProgressionLevelRequirementDefinition
DestinyProgressionMappingDefinition
DestinyRaceDefinition
DestinyRecordDefinition
DestinyReportReasonCategoryDefinition
DestinyRewardAdjusterPointerDefinition
DestinyRewardAdjusterProgressionMapDefinition
DestinyRewardItemListDefinition
DestinyRewardMappingDefinition
DestinyRewardSheetDefinition
DestinyRewardSourceDefinition
DestinySackRewardItemListDefinition
DestinySandboxPatternDefinition
DestinySandboxPerkDefinition
DestinySeasonDefinition
DestinySeasonPassDefinition
DestinySocketCategoryDefinition
DestinySocketTypeDefinition
DestinyStatDefinition
DestinyStatGroupDefinition
DestinyTalentGridDefinition
DestinyTraitCategoryDefinition
DestinyTraitDefinition
DestinyUnlockCountMappingDefinition
DestinyUnlockDefinition
DestinyUnlockEventDefinition
DestinyUnlockExpressionMappingDefinition
DestinyUnlockValueDefinition
DestinyVendorDefinition
DestinyVendorGroupDefinition
```

---
</details>

For starters, the `DestinyInventoryItemDefinition` is particularly interesting, since the weapons are in there. So we can download the JSON file first, and dissect them later.

```ps1
$inventoryUrl = $manifest.Response.jsonWorldComponentContentPaths.en.DestinyInventoryItemDefinition

Invoke-WebRequest ('https://www.bungie.net' + $inventoryUrl) `
    -OutFile 'd2.json' `
    -Headers @{ 'Accept-Encoding' = 'gzip' }
```

`gzip` header is optional to save some bandwidth, but the JSON file will be super huge regardless, sitting at about 74.2 MB.

That's just a quick example for the inventory item definition JSON file, feel free to grab any other JSON file that's interesting.