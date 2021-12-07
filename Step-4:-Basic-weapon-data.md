In case it was not clear, the interface for `DestinyInventoryItemDefinition` (in https://bungie-net.github.io/multi/schema_Destiny-Definitions-DestinyInventoryItemDefinition.html) is pretty horrible. But I'm pretty sure Bungie devs are doing their best here with whatever they have. Somewhat confident with the large projects I've seen.

Right off the bat, there are a couple of data that we could easily pull.

```ps1
($weapons | ForEach-Object { `
    [ordered]@{
        id = $_.hash;
        name = $_.displayProperties.name;
        icon = $_.displayProperties.icon;
        watermark = $_.quality.displayVersionWatermarkIcons[0];
        screenshot = $_.screenshot;
        flavor_text = $_.flavorText;
        weapon_tier = $_.inventory.tierTypeName.ToLower();
    } `
})[0]
```

<details>
<summary>Show command output</summary>

```
Name                           Value
----                           -----
id                             310708513
name                           Survivor's Epitaph
icon                           /common/destiny2_content/icons/6fe41d7ffd7761674202f2f5e914b151.jpg
watermark                      /common/destiny2_content/icons/b07d89064a1fc9a8e061f59b7c747fa5.png
screenshot                     /common/destiny2_content/screenshots/310708513.jpg
flavor_text                    "A weapon hides nothing. It is what it is. Whether it wants to be or not." —Saint-14 to…
weapon_tier                    legendary
```

---
</details>

Once we start to look into more complex data, it becomes more difficult. As an example, is it a kinetic, or energy weapon? Or the stats?

For starters, let's figure out the information on the ammo type and energy type. The interface itself does not really tell much, so I've resorted to look into existing applications, like the source code for https://destinysets.com/, which can be found in https://github.com/joshhunt/destinySets.

A search for keywords like `solar`, or `void` will point us to the [`ItemAttributes` React component](https://github.com/joshhunt/destinySets/blob/2197d6b/src/components/ItemAttributes/index.js), that does some deducing to figure out stuff. Here's a small modified snippet.

```jsx
const ELEMENTAL_DAMAGE_CLASS = {
  // 0: None,
  1: s.kineticDamage,
  2: s.arcDamage,
  3: s.solarDamage,
  4: s.voidDamage,
  // 5: Raid,
  6: s.stasisDamage
};

const AMMO_TYPE = {
  0: <span>None</span>,
  1: <span>Primary</span>,
  2: <span>Special</span>,
  3: <span>Heavy</span>,
  4: <span>Unknown</span>
};

const ammoType = item.equippingBlock && item.equippingBlock.ammoType;
const elementalDamageClass =
  item && item.damageTypes && item.damageTypes.length > 0
    ? ELEMENTAL_DAMAGE_CLASS[item.damageTypes[0]]
    : null;
```

Hence:

- `ammoType` is deduced from `item.equippingBlock.ammoType`
- `elementalDamageClass` is deduced from `item.damageTypes[0]`

Which we could easily translate to PowerShell:

```ps1
$ammo_type = @{
    'key1' = 'primary';
    'key2' = 'special';
    'key3' = 'heavy';
};

$element_class = @{
    'key1' = 'kinetic';
    'key2' = 'arc';
    'key3' = 'solar';
    'key4' = 'void';
    'key6' = 'stasis';
};

($weapons | ForEach-Object { `
    [ordered]@{
        id = $_.hash;
        name = $_.displayProperties.name;
        icon = $_.displayProperties.icon;
        watermark = $_.quality.displayVersionWatermarkIcons[0];
        screenshot = $_.screenshot;
        flavor_text = $_.flavorText;
        weapon_tier = $_.inventory.tierTypeName.ToLower();
        ammo_type = $ammo_type['key' + $_.equippingBlock.ammoType];
        element_class = $element_class['key' + ($_.damageTypes[0])];
    } `
})[0]
```

<details>
<summary>Show command output</summary>

```
Name                           Value
----                           -----
id                             310708513
name                           Survivor's Epitaph
icon                           /common/destiny2_content/icons/6fe41d7ffd7761674202f2f5e914b151.jpg
watermark                      /common/destiny2_content/icons/b07d89064a1fc9a8e061f59b7c747fa5.png
screenshot                     /common/destiny2_content/screenshots/310708513.jpg
flavor_text                    "A weapon hides nothing. It is what it is. Whether it wants to be or not." —Saint-14 to…
weapon_tier                    legendary
ammo_type                      primary
element_class                  kinetic
```

---
</details>

Brilliant. Lastly, let's try to deduce the weapon type, like how Survivor's Epitaph is a handcannon. Fortunately, this is stated in `traitIds`, as a plain string. As example, Survivor's Epitaph had `weapon_type.hand_cannon` and `item_type.weapon`.

So we just pluck out the `weapon_type.*`, and replace out `weapon_type.`.

```ps1
($weapons | ForEach-Object { `
    [ordered]@{
        id = $_.hash;
        name = $_.displayProperties.name;
        icon = $_.displayProperties.icon;
        watermark = $_.quality.displayVersionWatermarkIcons[0];
        screenshot = $_.screenshot;
        flavor_text = $_.flavorText;
        weapon_tier = $_.inventory.tierTypeName.ToLower();
        ammo_type = $ammo_type['key' + $_.equippingBlock.ammoType];
        element_class = $element_class['key' + ($_.damageTypes[0])];
        weapon_type = ($_.traitIds | Where-Object { $_ -match 'weapon_type\.' }).replace('weapon_type.', '');
    } `
})[0]

```

<details>
<summary>Show command output</summary>

```
Name                           Value
----                           -----
id                             310708513
name                           Survivor's Epitaph
icon                           /common/destiny2_content/icons/6fe41d7ffd7761674202f2f5e914b151.jpg
watermark                      /common/destiny2_content/icons/b07d89064a1fc9a8e061f59b7c747fa5.png
screenshot                     /common/destiny2_content/screenshots/310708513.jpg
flavor_text                    "A weapon hides nothing. It is what it is. Whether it wants to be or not." —Saint-14 to…
weapon_tier                    legendary
ammo_type                      primary
element_class                  kinetic
weapon_type                    hand_cannon
```

---
</details>

Seems good enough. We have a lot of basic information on the weapon now. And now onwards to... more complicated data.