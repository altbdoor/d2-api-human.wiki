As usual, let's load up the weapons JSON file we had.

```ps1
$weapons = Get-Content .\weapons.json | ConvertFrom-Json
```

While trying to figure out the bare minimum data that I can extract, I noticed that there are... two Premonitions, and six Jade Rabbits. Something's probably wrong, or is it?

```ps1
$weapons | Where-Object { $_.displayProperties.name -match 'jade rabbit' } `
    | Measure-Object
```

```
Count             : 6
Average           :
Sum               :
Maximum           :
Minimum           :
StandardDeviation :
Property          :
```

Odd. Why are there six different Jade Rabbits? And this was confirmed in the https://data.destinysets.com/ too. As far as weapons are concerned, there are indeed six Jade Rabbits.

Fortunately, `itemCategoryHashes` seems to give us an idea of what is going on.

```ps1
$weapons | Where-Object { $_.displayProperties.name -match 'jade rabbit' } `
    | ForEach-Object { @{ 'hash' = $_.hash; 'categories' = $_.itemCategoryHashes; } }
```

<details>
<summary>Show command output</summary>

```
Name                           Value
----                           -----
hash                           2978016230
categories                     {2, 1, 8, 3109687656}
hash                           3229272315
categories                     {2, 1, 8, 3109687656}
hash                           2896466320
categories                     {2, 1, 8, 3109687656}
hash                           460724140
categories                     {2, 1, 8, 3109687656}
hash                           3844694310
categories                     {2, 1, 8}
hash                           546372301
categories                     {2, 1, 8, 3109687656}
```

---
</details>

Of the six, five had the `3109687656` category. Once again, its time to refer to the item category definition JSON file, which tells us...

```json
{
  "displayProperties": {
    "description": "These items are not actually ones you can obtain in the game, but rather are used to display information.",
    "name": "Dummies",
    "hasIcon": false
  },
  "hash": 3109687656
}
```

Interesting... and there are a couple of weapons that fall under the same category.

```ps1
$weapons | Where-Object { $_.itemCategoryHashes -contains 3109687656 } `
    | ForEach-Object { $_.displayProperties.name } `
    | Sort-Object `
    | Get-Unique
```

<details>
<summary>Show command output</summary>

```
A Fine Memorial
Arc Logic
Arctic Haze
Bequest
Biting Winds
Bonechiller
Commemoration
Coriolis Force
Corrective Measure
Corrective Measure (Timelost)
Dream Breaker
Duality
Eriana's Vow
Every Waking Moment
Fatebringer
Fatebringer (Timelost)
Found Verdict
Found Verdict (Timelost)
Hailing Confusion
Heritage
Hezen Vengeance
Hezen Vengeance (Timelost)
High Albedo
Long Shadow
Loud Lullaby
Love and Death
Night Terror
One Small Step
Posterity
Praedyth's Revenge
Praedyth's Revenge (Timelost)
Premonition
Prometheus Lens
Qingming Offering
Subzero Salvo
Succession
Symmetry
The Jade Rabbit
Thermal Erosion
Ticuu's Divination
Tommy's Matchbook
Tranquility
Trust
Trustee
Vision of Confluence
Vision of Confluence (Timelost)
Witherhoard
```

---
</details>

Hmm, so I'm not too sure at this point, and I might come back at some point to edit this document, but for what its worth, I believe weapons that have `3109687656` are not weapons, and should be safe to be excluded.

```ps1
$weapons | Where-Object { $_.itemCategoryHashes -notcontains 3109687656 } `
    | Measure-Object
```

<details>
<summary>Show command output</summary>

```
Count             : 893
Average           :
Sum               :
Maximum           :
Minimum           :
StandardDeviation :
Property          :
```

---
</details>

And that brings us to 893 weapons, which we will further boil down to something more understandable.

Bonus round!

Are these 893 weapons unique? Answer is... no?

```ps1
$weapons | Where-Object { $_.itemCategoryHashes -notcontains 3109687656 } `
    | ForEach-Object { $_.displayProperties.name } `
    | Sort-Object `
    | Get-Unique `
    | Measure-Object
```

<details>
<summary>Show command output</summary>

```
Count             : 759
Average           :
Sum               :
Maximum           :
Minimum           :
StandardDeviation :
Property          :
```

---
</details>

Seems like there are duplicates after Bungie sunsetted sunset, and re-released some weapons. Which kinda makes sense, like Main Ingredient for example:

- (Non-sunset) https://data.destinysets.com/i/InventoryItem:253196586
- (Sunset) https://data.destinysets.com/i/InventoryItem:3445437901
