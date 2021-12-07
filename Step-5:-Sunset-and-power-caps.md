Despite Bungie sunsetting sunset, we still have a number of weapons that have a power cap. Once again, we're back to the manifest to obtain the `DestinyPowerCapDefinition` JSON data. But the data is... pretty strange.

```ps1
$powercapUrl = $manifest.jsonWorldComponentContentPaths.en.DestinyPowerCapDefinition
$response = Invoke-WebRequest ('https://www.bungie.net' + $powercapUrl) `
    -Headers @{ 'Accept-Encoding' = 'gzip' }

$powercap = ($response.Content | ConvertFrom-Json -AsHashtable)
$powercap.Values | ForEach-Object { $_.powerCap } | Sort-Object
```

<details>
<summary>Show command output</summary>

```
1010
1060
1060
1260
1310
1360
1410
1610
1660
1710
999940
999950
999960
999970
999980
999990
```

---
</details>

I'd like to believe that they just mashed out a huge number over 900,000 as an "infinite" power cap, and the rest are the old sunset limits. Although it is weird to see that they had other values ready at hand, like `1710`.

Back to the weapons, we can find the power cap neatly nested in a series of keys.

```ps1
($weapons | Where-Object { $_.displayProperties.name -match 'mountaintop' }).quality `
    | ConvertTo-Json -Depth 100
```

<details>
<summary>Show command output</summary>

```
{
  "itemLevels": [],
  "currentVersion": 0,
  "infusionCategoryHash": 2601628231,
  "infusionCategoryHashes": [
    2601628231
  ],
  "qualityLevel": 0,
  "displayVersionWatermarkIcons": [
    "/common/destiny2_content/icons/c23c9ec8709fecad87c26b64f5b2b9f5.png"
  ],
  "versions": [
    {
      "powerCapHash": 1862490583
    }
  ],
  "progressionLevelRequirementHash": 3157915980,
  "infusionCategoryName": "2601628231"
}
```

---
</details>

`versions` appear to be an array (which I find kinda hard to read in PowerShell), so I converted it to JSON for extra visibility. The hash of the power cap is stored instead, so we will have to remap the values against `$powercap`.

```ps1
$sunset_powercap = @{}
foreach ($cap in $powercap.Values | Where-Object { $_.powerCap -lt 900000 }) {
    $sunset_powercap[($cap.hash)] = $cap.powerCap;
}

$weapons | Where-Object { $_.displayProperties.name -match 'mountaintop' -or $_.displayProperties.name -match 'ignition code' } `
    | ForEach-Object {
        [ordered]@{
            'name' = $_.displayProperties.name;
            'powercap' = $sunset_powercap[($_.quality.versions[0].powerCapHash)];
        }
    }
```

<details>
<summary>Show command output</summary>

```
Name                           Value
----                           -----
name                           The Mountaintop
powercap                       1060
name                           Ignition Code
powercap
```

---
</details>

So old weapons like Mountaintop had a powercap, while the newer weapons we will just set `null`.