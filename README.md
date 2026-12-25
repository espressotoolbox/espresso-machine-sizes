# Espresso machine basket and tamper sizes

Basket size, portafilter lugs and matching tamper for 96 espresso machines from 27 brands, with the source of every number.

The data is in [`espresso-machine-sizes.csv`](espresso-machine-sizes.csv). Last checked in December 2026.

## The short version

| Basket | Typical machines | Tamper to look for |
|---|---|---|
| 51 mm | De'Longhi Dedica, Stilosa and La Specialista, Casabrews 5418 | 51 mm |
| 54 mm | Breville/Sage Bambino, Barista Express, Pro and Touch | 53.3 mm, often sold as 53 or 54 mm |
| 57 mm | Lelit Anna, Anita and Grace | 57 to 57.5 mm |
| 58 mm | Gaggia Classic, Rancilio Silvia, Breville Dual Boiler, most E61 machines | 58 mm, or 58.5 mm for straight walled precision baskets |

Two mistakes that cost people money:

- **Same diameter, different portafilter.** A De'Longhi Dedica and a La Specialista both take 51 mm baskets, but their portafilters do not swap. Tampers and dosing funnels do.
- **54 mm is not always 54 mm.** The Ninja Luxe Café is sold as 54 mm, yet Breville 54 mm portafilters and baskets do not fit it.

## Columns

| Column | What it holds |
|---|---|
| `brand`, `model` | Maker and model, with the model number when we have it |
| `basket_mm` | Basket size as sold, in millimeters. Empty when the machine has no portafilter you can use tools with |
| `portafilter_lugs` | Number of lugs. Empty when not checked, `none` when it does not apply |
| `tamper_mm` | Tamper size to look for. Empty when the sources disagree: measure first |
| `confidence` | `high`: the maker says so, or specialist sources agree. `medium`: one source, or a detail to confirm. `low`: sources disagree or are weak |
| `note` | What to watch for |
| `source_url` | Main source for the row |
| `checked` | Month of the last check |

## What this is not

We have not measured these machines ourselves. The sizes come from makers, spare part pages, specialist shops and reviews. Nine machines are marked `low`: for those, trust your calipers and not the table.

## Measure your own basket

1. Take the basket out of the portafilter and dry it.
2. Measure the inside from wall to wall, first at the top, then about 10 mm lower, where the tamped coffee sits. Leave out the folded rim.
3. Keep the lower number. Buy a tamper 0.1 to 0.5 mm smaller.

## Corrections are welcome

If your machine is missing or a number is wrong, open an issue with the model number and a caliper reading of the basket. We correct the table and say where the number came from.

## Use the data

License: [CC BY 4.0](LICENSE). Use it in an app, an article or a chart, also commercially. Please credit it like this:

> Basket and tamper sizes: [Espresso Toolbox](https://espressotoolbox.com/pages/compatibility), CC BY 4.0

## Who keeps it

Espresso Toolbox, a small online shop for home espresso accessories. The same data runs the [size finder on our site](https://espressotoolbox.com/pages/compatibility), where you pick your machine and see its size.

The table was compiled with the help of an AI assistant. Each row keeps its source, so you can check it.
