Having saved the inventory item definition JSON file from before, we can quickly load it up, and do queries.

```ps1
$content = Get-Content .\d2.json | ConvertFrom-Json -AsHashtable
```

Let's try to get the weapons. First, we will have to check the interface definition for inventory item in https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyInventoryItemDefinition.html.

> So much of what you see in Destiny is actually an Item used in a new and creative way. This is the definition for Items in Destiny, which started off as just entities that could exist in your Inventory but ended up being the backing data for so much more: quests, reward previews, slots, and subclasses.

There are two properties that provides hints that we can filter for weapons.

> **itemSubType**
> 
> A value indicating the "sub-type" of the item. For instance, where an item might have an itemType value "Weapon", this will be something more specific like "Auto Rifle".
> 
> itemCategoryHashes are the preferred way of identifying types, we have retained this enum for its convenience. 

> **itemCategoryHashes**
> 
> BNet attempts to make a more formal definition of item "Categories", as defined by DestinyItemCategoryDefinition. This is a list of all Categories that we were able to algorithmically determine that this item is a member of. (for instance, that it's a "Weapon", that it's an "Auto Rifle", etc...)
> 
> The algorithm for these is, unfortunately, volatile. If you believe you see a miscategorized item, please let us know on the Bungie API forums. 

`itemCategoryHashes` is mentioned to be the preferred way to identify types, hence we'll use that. For reference, let's try to pull out one weapon. The name Ignition Code feels unique enough, so let's use that as a filter.

```ps1
$content.Values | Where-Object { $_.displayProperties.name -eq 'Ignition Code' }
```

<details>
<summary>Show command output</summary>

```
Name                           Value
----                           -----
action                         {rewardSiteHash, requiredItems, requiredCooldownHash, isPositive…}
iconWatermark                  /common/destiny2_content/icons/b07d89064a1fc9a8e061f59b7c747fa5.png
summaryItemHash                3520001075
hash                           304659313
loreHash                       304659313
talentGrid                     {itemDetailString, talentGridHash, hudDamageType}
equippable                     True
index                          14111
flavorText                     "I can decode anything with a grenade launcher." —Saint-14
displaySource                  Random Perks: This item cannot be reacquired from Collections.
itemTypeDisplayName            Grenade Launcher
tooltipNotifications           {}
allowActions                   True
blacklisted                    False
itemTypeAndTierDisplayName     Legendary Grenade Launcher
stats                          {statGroupHash, hasDisplayableStats, disablePrimaryStatDisplay, primaryBaseStatHash…}
equippingBlock                 {equippingSoundHash, displayStrings, attributes, ammoType…}
investmentStats                {System.Collections.Hashtable, System.Collections.Hashtable, System.Collections.Hashtabl…
defaultDamageTypeHash          3373582085
translationBlock               {lockedDyes, defaultDyes, customDyes, arrangements…}
doesPostmasterPullHaveSideEff… False
redacted                       False
classType                      3
itemCategoryHashes             {2, 1, 153950757}
acquireRewardSiteHash          0
preview                        {previewVendorHash, previewActionString, screenStyle}
specialItemType                0
uiItemDisplayStyle             
sockets                        {socketEntries, socketCategories, detail, intrinsicSockets}
inventory                      {nonTransferrableOriginal, isInstanceItem, expiredInOrbitMessage, tierType…}
collectibleHash                3978733247
itemSubType                    23
displayProperties              {icon, hasIcon, name, description}
itemType                       3
backgroundColor                {green, alpha, colorHash, red…}
breakerType                    0
damageTypeHashes               {3373582085}
perks                          {}
traitHashes                    {4021177463, 512274955}
iconWatermarkShelved           /common/destiny2_content/icons/a9faab035e2f59f802e99641a3aaab9e.png
traitIds                       {item_type.weapon, weapon_type.grenade_launcher}
defaultDamageType              1
quality                        {itemLevels, currentVersion, infusionCategoryHash, infusionCategoryHashes…}
nonTransferrable               False
isWrapper                      False
acquireUnlockHash              0
damageTypes                    {1}
screenshot                     /common/destiny2_content/screenshots/304659313.jpg
```

---
</details>

So we see `itemCategoryHashes` is an array with values of `{2, 1, 153950757}`. But what do these values mean? The interface is provided in https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyItemCategoryDefinition.html, but there are no values in the documentation page.

Going back to the manifest files in Step 1, we can find that there is a JSON file for item category.

```ps1
$manifest.Response.jsonWorldComponentContentPaths.en `
    | Get-Member -MemberType NoteProperty `
    | Where-Object { $_.Name -match 'category' }
```

<details>
<summary>Show command output</summary>

```
Name                                            MemberType   Definition
----                                            ----------   ----------
DestinyCharacterCustomizationCategoryDefinition NoteProperty string DestinyCharacterCustomizationCategoryDefinition=/c…
DestinyItemCategoryDefinition                   NoteProperty string DestinyItemCategoryDefinition=/common/destiny2_con…
DestinyReportReasonCategoryDefinition           NoteProperty string DestinyReportReasonCategoryDefinition=/common/dest…
DestinySocketCategoryDefinition                 NoteProperty string DestinySocketCategoryDefinition=/common/destiny2_c…
DestinyTraitCategoryDefinition                  NoteProperty string DestinyTraitCategoryDefinition=/common/destiny2_co…

```

---
</details>

And with that, we can access the JSON file, and figure out the hashes for item categories. For what it's worth, Bungie should not be changing the hashes for item category too often, since they define how the items are.

I won't divulge on how to go through the item categories JSON file, since it is relatively simple. It is essentially a dictionary with the item category hash as the key, and the item category details as the value.

We can quickly see that hash `1` is for weapons, and hence we can start querying.

```ps1
$content.Values | Where-Object { $_.itemCategoryHashes -contains 1 } `
    | Measure-Object
```

<details>
<summary>Show command output</summary>

```
Count             : 955
Average           :
Sum               :
Maximum           :
Minimum           :
StandardDeviation :
Property          :
```

---
</details>

At the time of post, there are 955 weapons in the JSON file, but how can we be sure? By checking a more reliable API explorer, https://data.destinysets.com/.

With a filter to show weapons only, the website shows 150 weapons, and a button that states "805 more results hidden for performance", which sums up nicely to 955.

With that confirmation, we can safely do a filter to get weapons, and perhaps save the results again, to another file.

```ps1
$content.Values | Where-Object { $_.itemCategoryHashes -contains 1 } `
    | ConvertTo-Json -depth 100 `
    | Out-File 'weapons.json'
```