We can really see how things get more complicated as we dive in deeper... and especially when we dip into the weapon stats.

Let's see what stats we have for a Fatebringer.

```ps1
($weapons | Where-Object { $_.displayProperties.name -eq 'Fatebringer' }).stats `
    | ConvertTo-Json
```

<details>
<summary>Show command output</summary>

```json
{
  "primaryBaseStatHash": 1480404414,
  "disablePrimaryStatDisplay": false,
  "hasDisplayableStats": true,
  "statGroupHash": 1099468801,
  "stats": {
    "1935470627": {
      "statHash": 1935470627,
      "value": 0,
      "minimum": 0,
      "displayMaximum": 100,
      "maximum": 0
    },
    "4188031367": {
      "statHash": 4188031367,
      "value": 51,
      "minimum": 0,
      "displayMaximum": 100,
      "maximum": 0
    },
    "1885944937": {
      "statHash": 1885944937,
      "value": 0,
      "minimum": 0,
      "displayMaximum": 100,
      "maximum": 0
    },
    "3555269338": {
      "statHash": 3555269338,
      "value": 14,
      "minimum": 0,
      "displayMaximum": 100,
      "maximum": 0
    },
    "2715839340": {
      "statHash": 2715839340,
      "value": 98,
      "minimum": 0,
      "displayMaximum": 100,
      "maximum": 0
    },
    "1345609583": {
      "statHash": 1345609583,
      "value": 84,
      "minimum": 0,
      "displayMaximum": 100,
      "maximum": 0
    },
    "4043523819": {
      "statHash": 4043523819,
      "value": 84,
      "minimum": 0,
      "displayMaximum": 100,
      "maximum": 0
    },
    "1480404414": {
      "statHash": 1480404414,
      "value": 0,
      "minimum": 0,
      "displayMaximum": 100,
      "maximum": 0
    },
    "943549884": {
      "statHash": 943549884,
      "value": 60,
      "minimum": 0,
      "displayMaximum": 100,
      "maximum": 0
    },
    "4284893193": {
      "statHash": 4284893193,
      "value": 140,
      "minimum": 0,
      "displayMaximum": 100,
      "maximum": 0
    },
    "1931675084": {
      "statHash": 1931675084,
      "value": 53,
      "minimum": 0,
      "displayMaximum": 100,
      "maximum": 0
    },
    "3871231066": {
      "statHash": 3871231066,
      "value": 10,
      "minimum": 0,
      "displayMaximum": 100,
      "maximum": 0
    },
    "1240592695": {
      "statHash": 1240592695,
      "value": 51,
      "minimum": 0,
      "displayMaximum": 100,
      "maximum": 0
    },
    "155624089": {
      "statHash": 155624089,
      "value": 61,
      "minimum": 0,
      "displayMaximum": 100,
      "maximum": 0
    }
  }
}
```

---
</details>

Uhh... we see the `value`, but where's reload, stability, handling, and others? They are mapped across a different JSON file!

We've gone back to the manifest a number of times, so to cut to the chase, we will need:

- `$manifest.jsonWorldComponentContentPaths.en.DestinyStatDefinition`
- `$manifest.jsonWorldComponentContentPaths.en.DestinyStatGroupDefinition`

The `DestinyStatDefinition` is for the English text (e.g., Reload, Aim assistance, and such), and `DestinyStatGroupDefinition` is for the visible weapon stats.

The visible weapon stats are the usual stats that we see in the game UI (e.g., Reload, or Handling). The invisible ones are the stats we can only find via [light.gg](https://www.light.gg) or [Destiny Item Manager](https://destinyitemmanager.com/) (e.g., Aim assistance, or Zoom).

As a reminder, the visible weapon stats are different for some weapon types. As example, bows have draw time, fusion rifles have charge time, and grenade launchers have blast radius.

Once again, let's query against Fatebringer's `statGroupHash`, to find the visible weapon stats.

```ps1
$statGroupDataFromManifest.($fatebringer.stats.statGroupHash).scaledStats `
    | ForEach-Object { $_.statHash }
```

<details>
<summary>Show command output</summary>

```
4284893193
4043523819
1240592695
155624089
943549884
4188031367
3871231066
```

---
</details>

Again, these hashes are the "visible" ones, which we can find back in `$fatebringer.stats.stats`.

To decipher them, we'll need to map these against the `DestinyStatDefinition`. For example, let's take `4284893193`.

```ps1
$statsDataFromManifest.'4284893193' | ConvertTo-Json
```

<details>
<summary>Show command output</summary>

```json
{
  "blacklisted": false,
  "statCategory": 1,
  "displayProperties": {
    "name": "Rounds Per Minute",
    "description": "The number of shots per minute this weapon can fire.",
    "hasIcon": false
  },
  "aggregationType": 2,
  "hash": 4284893193,
  "index": 14,
  "redacted": false,
  "interpolate": false,
  "hasComputedBlock": false
}
```

---
</details>

Yeah, so we can see how this is getting complicated.

1. We have the stat information in `$fatebringer.stats.stats`.
1. To know the visible stats, we need to use `$fatebringer.stats.statGroupHash`, and get the relevant stat hashes from `DestinyStatGroupDefinition`
1. To make sense of the stats, we need to go to `DestinyStatDefinition`

For the hidden stats, so far I've only identified four important ones.

```json
{
  "Aim Assistance": 1345609583,
  "Inventory Size": 1931675084,
  "Zoom": 3555269338,
  "Recoil Direction": 2715839340
}
```

With that in mind, let's try to make sense of Fatebringer's stats.

```ps1
$visibleStatHashes = $statGroupDataFromManifest.($fatebringer.stats.statGroupHash).scaledStats | ForEach-Object { $_.statHash }
$invisibleStatHashes = @(1345609583, 1931675084, 3555269338, 2715839340)

$hashes = $visibleStatHashes + $invisibleStatHashes 
$hashes | Foreach-Object {
    $statName = $statsDataFromManifest.($_).displayProperties.name
    @{
        name = $statName;
        value = $fatebringer.stats.stats.($_).value;
    }
}
```

<details>
<summary>Show command output</summary>

```
Name                           Value
----                           -----
value                          140
name                           Rounds Per Minute
value                          84
name                           Impact
value                          51
name                           Range
value                          61
name                           Stability
value                          60
name                           Handling
value                          51
name                           Reload Speed
value                          10
name                           Magazine
value                          84
name                           Aim Assistance
value                          53
name                           Inventory Size
value                          14
name                           Zoom
value                          98
name                           Recoil Direction
```

---
</details>

And there's that. To "slugify" the names, a simple `.ToLower().Replace(' ', '_')` would be enough. Then its just code to iterate this across all the weapons we have.
