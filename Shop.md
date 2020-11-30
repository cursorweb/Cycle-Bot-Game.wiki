# Shop
The shop is used to buy all sorts of upgrades and things to help you become the richest!

## Currency
The currency exchange allows you to convert between currencies -- with some tax, of course.
|Currency|Percent Tax|Worth (in Dollars)|
|:--|:--:|--:|
|Money|20%|1|
|Cycles|5%|0.1|
|Ego-Coins|200%|100|

When converting to a currency, the currency that is being converted will be applied the tax as shown in the table.

```html
&convert <type> <target> <amount>?
```

The `<type>` is the type of currency you have, and the `<target>` is the type of currency you want to *convert* to. The `<amount>` is how much of the currency you want to convert. It is optional and defaults to 1.

Also read: `&shop currency`.
Displays the currencies you can convert to.

## Upgrades
An upgrade will boost your code-generation and popularity generation (Cycles per Post).
Here are all the shop items:
- TBD (To Be Determined)

```html
&shop upgrades
```

## Items
These exotic items are sometimes the only way to get specific upgrades (like ego-coins per post). Go to the [items](Items) page to see all the items.
```html
&shop items
```

## Idle
These Idle Machines allow you to gain some cycles per minute. They must be bought with money!
Here are all the shop items:
- TBD
```html
&shop idle
```