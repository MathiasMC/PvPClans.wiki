 * [Damage](#Damage)
 * [Xp Bonus](#Xp-Bonus)
 * [Coins Bonus](#Coins-Bonus)
 * [Explosive Arrow](#Explosive-Arrow)

## Usage

`/pvpclans perk add player <perk> <number-1> <number-2>`

`<number-1>, <number-2>` is both numbers and is different for every perks.

## Damage

`File: perks/damage.yml`

`/pvpclans perk add <player> damage <0-100> 0`

`<0-100>` is chance to not deal damage to clan members

## Xp Bonus

`File: perks/xp-bonus.yml`

`/pvpclans perk add <player> xp-bonus <percent> 0`

`<percent>` is % more xp with the `/pvpclans xp <player> +10`

## Coins Bonus

`File: perks/coins-bonus.yml`

`/pvpclans perk add <player> coins-bonus <percent> 0`

`<percent>` is % more coins with the `/pvpclans coins <player> +10`

## Explosive Arrow

`File: perks/explosive-arrow.yml`

`/pvpclans perk add <player> explosive-arrow <value> <section>`

`<value>` is the chance to explode on hit (1 out of value)
`<section>` is the number in perks/explosive-arrow.yml

```yaml
'1':
  radius: 0.4
  damage:
    radius: 1.0
    min: 1.5
    max: 3.0
  fire: false
  break: false
```